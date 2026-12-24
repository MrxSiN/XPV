# Native WinUI 3 viewer

The [viewer graph](../graph/photo-viewer-checks.xax) combines the decode worker client, queue, EXIF display transforms and WinUI presentation functions. The [app host graph](../graph/photo-viewer-host.xax) adds a generation-checked memory response opener. The [WinUI shell](../app/ViewerWindow.cs) supplies the live XAML control, picker and dispatcher events. [WinUI Image](https://learn.microsoft.com/en-us/windows/windows-app-sdk/api/winrt/microsoft.ui.xaml.controls.image)

## Queue and job ownership

The queue uses the initialized, exclusively borrowed 4096-byte launch page from the [background decoder](background-decoding.md). The host serializes calls on its UI thread and keeps only the latest selection data until launch. Create a private result directory for a job when starting it. Bind the directory and prepared paths to that generation until it is retired and cleaned up.

| Queue page offset | Meaning |
| --- | --- |
| 24 | Latest generation, zero before the first selection |
| 32 | One replaceable pending generation |
| 40 | One active worker generation |
| 48 | Completed successful generation ready for presentation |
| 56 | Retired generation awaiting cleanup acknowledgement |
| 208 | Worker exit status or launch HRESULT for the retired generation |

Offsets 24 through 56 hold `bits64` values. Offset 208 holds `bits32`. Zero means the corresponding slot is empty. The active, ready and retired slots hold at most one job in total. A pending selection can coexist with that job. Generations increase without wrapping, and `viewer_select` returns an arithmetic-overflow HRESULT when the counter is exhausted.

1. Call `viewer_select(1, queue)` for each new photo selection. This replaces the pending generation and retires any unread ready result. `viewer_select(0, queue)` invalidates the old selection and leaves the pending slot empty. The app requests termination if a worker is still active for an obsolete generation.
2. Prepare the command line for the pending generation, then call `viewer_start_pending(generation, queue)`. It starts only the current generation and only when the active, ready and retirement slots are clear. A failed launch retires that generation so the host can remove any directory it created for the attempt.
3. Call `viewer_tick(queue)` from the host's poll cadence. It uses the launcher's zero-timeout wait. `S_FALSE` means there was no completion to record. A successful completion enters the ready slot only if it still matches the latest selection. Stale completions and worker failures go straight to retirement.
4. Clean up a retired generation's associated objects and directory, then call `viewer_ack_retired(generation, queue)` with that exact ID. Acknowledging a different generation leaves the job slot occupied. `viewer_retire_ready` explicitly discards a ready result. Process termination is asynchronous. The dispatcher polls the owned process handle before cleanup on replacement or shutdown. [TerminateProcess](https://learn.microsoft.com/en-us/windows/desktop/api/processthreadsapi/nf-processthreadsapi-terminateprocess)

## Native presentation

Use a separate page to own the WinUI `IImage`. `viewer_create_image` calls `RoActivateInstance` for `Microsoft.UI.Xaml.Controls.Image`, queries its default interface and sets uniform stretch. The owned interface is at offset 0. `viewer_mount_image(window, imagePage)` queries `IUIElement` and calls `IWindow::put_Content`. Use it with a dedicated viewer window. A shell that already provides an image can pass a borrowed `IImage` directly to the presentation function. `viewer_release_image` releases an owned control descriptor.

Use a third page for the response and bitmap. For functions borrowing two pages, pass the queue page before the response page. Each borrowed page contributes its pointer, view and memory effect. Pass distinct pages and use all returned views. Keep WinUI objects and the descriptor calls on the XAML thread. Schedule small upload steps and avoid reentering either descriptor while a COM call is in progress.

1. The file-backed entry `viewer_open_ready(generation, budget, queue, frame)` takes the generation's result path at frame offset 256. The app instead calls `viewer_open_memory(generation, budget, stream, queue, frame)` with a borrowed, seekable in-memory `IStream`. Both entries validate the response and record its generation. The frame takes its own stream reference on success.
2. Call `viewer_begin_frame(generation, frame)` to activate the genuine WinUI `WriteableBitmap` factory, allocate the bitmap in its display dimensions and acquire `IBufferByteAccess`. EXIF orientations 5–8 swap the width and height. The graph checks the returned length and capacity against the validated payload, and retains the bitmap, buffer and byte-access interfaces until frame close.
3. Call `viewer_upload_ready(generation, queue, frame)` in bounded steps while the generation stays ready. Each step reads at most 3968 bytes, converts straight RGBA8 to premultiplied BGRA8 and applies the EXIF pixel mapping. Orientation 1 uses a contiguous copy. `S_FALSE` covers an exhausted response or a stale generation. [WriteableBitmap pixel buffer](https://learn.microsoft.com/en-us/windows/windows-app-sdk/api/winrt/microsoft.ui.xaml.media.imaging.writeablebitmap.pixelbuffer?view=windows-app-sdk-1.8)
4. Call `viewer_present_ready(image, queue, frame)`. It checks payload completion and the current ready generation before querying the genuine `IImageSource`, invalidating the bitmap, and assigning `IImage::put_Source`. It retires the generation only after successful assignment. A stale or incomplete frame returns `S_FALSE` and leaves the control untouched. [WriteableBitmap.Invalidate](https://learn.microsoft.com/en-us/windows/windows-app-sdk/api/winrt/microsoft.ui.xaml.media.imaging.writeablebitmap.invalidate?view=windows-app-sdk-1.8)
5. Call `viewer_close_frame(frame)` to release the staged interfaces and response stream, then remove the job's private directory and acknowledge retirement.

## WinUI host

The unpackaged x64 project targets .NET 10 and Windows App SDK 1.8.11. The SDK supplies the WinUI application entry point, window events and dispatcher. The host accepts one command-line path or a file selected through the window-owned picker. A window timer polls the child with zero timeout and limits each upload turn to 512 slices or approximately 4 ms. The host uses `IImage` from the projected control and calls the ten exports in the [ABI manifest](../viewer-exports.json). [Windows App SDK 1.8 release notes](https://learn.microsoft.com/en-us/windows/apps/windows-app-sdk/release-notes/windows-app-sdk-1-8) · [WinUI file picker](https://learn.microsoft.com/en-us/windows/apps/develop/files/using-file-folder-pickers)

The host creates the private job directory and reads up to 64 MiB of pixel data plus the 48-byte header on background threads. The dispatcher rechecks the selection generation before starting a worker. It creates the COM memory stream on the XAML thread from the completed allocation and releases its reference after native adoption. Job-directory cleanup runs in the background and retries a failed deletion after one second. The dispatcher waits for cleanup before acknowledging retirement and launching a pending native job. [CreateStreamOnHGlobal](https://learn.microsoft.com/en-us/windows/win32/api/combaseapi/nf-combaseapi-createstreamonhglobal)

From the repository root, the following commands verify and prepare the DLL build input without generating machine code. The packaging script uses Python 3.11 or later and the pinned XAX checkout.

```powershell
pwsh -File ./verify.ps1
$native = (New-Item -ItemType Directory -Force ./out/photosx-native).FullName
python ./new-viewer-request.py --graph ./graph/photo-viewer-host.xax --output "$native/PhotosXViewer.xax"
```

Use the pinned seed with the DLL snapshot and the shipped worker snapshot. Build the unpackaged SDK host with both artifacts in the output. The native host ABI is Windows x64.

```powershell
$seed = '../XAX/compiler/bootstrap/windows/xaxc-windows-x86_64.exe'
& $seed build "$native/PhotosXViewer.xax" "$native/PhotosXViewer.dll" "$native/viewer.provenance"
& $seed build ./graph/photo-decode-worker.xax "$native/PhotosXWorker.exe" "$native/worker.provenance"
dotnet build ./app/PhotosX.csproj -c Debug -p:PhotosXNativeDir="$native" --nologo
```

The x64 Windows App Runtime 1.8 must be installed to launch the framework-dependent host. The three fixtures passed live visual checks through both the picker and command line. The orientation-6 TIFF presents in three columns and two rows. The first row uses the raw source coordinates (0,2), (0,1), (0,0), and the second uses (1,2), (1,1), (1,0). [Fixtures](../tests/fixtures) · [Runtime results](handoff.md#windows-x64-build-and-smoke-run)

## Folder navigation and zoom

The Windows App SDK title bar and Mica backdrop follow the system theme. File commands and photo status sit above the viewing surface. Previous, Next and zoom controls sit below it. The folder gallery docks beside the photo in a wide window and moves below it in a compact window. [WinUI title bar](https://learn.microsoft.com/windows/apps/design/controls/title-bar)

**Open folder** displays top-level photos and their thumbnails in a virtualized list sorted by filename. After opening one photo from the picker or command line, the host scans its containing folder in the background. **Left** and **Right** or the **Previous photo** and **Next photo** buttons open adjacent files and stop at folder boundaries. The gallery highlights the selected thumbnail and scrolls it into view. **Refresh** rebuilds the visible list after files change. [Windows App SDK folder picker](https://learn.microsoft.com/en-us/windows/apps/develop/files/using-file-folder-pickers)

The gallery loads previews as rows are realized, with at most three concurrent thumbnail requests. It uses Windows thumbnail providers and scaled Windows Imaging Component decoding for TIFF orientation or when a provider has no image preview. Recycling a row, refreshing, changing folders or closing cancels the old requests. A file remains selectable if its preview is unavailable. [Windows thumbnail modes](https://learn.microsoft.com/en-us/uwp/api/windows.storage.fileproperties.thumbnailmode) · [WinUI list virtualization](https://learn.microsoft.com/en-us/windows/apps/develop/performance/optimize-gridview-and-listview)

Use **+**, **−**, Ctrl+mouse wheel or a pinch gesture to zoom the displayed preview. **Fit** and opening another photo return the view to fit-to-window. The WinUI scroll viewer pans the zoomed preview and supports up to 8× the fitted size. [WinUI scroll and zoom controls](https://learn.microsoft.com/en-us/windows/apps/develop/ui/controls/scroll-controls)

## Photo context menu

Right-click the displayed photo to open the WinUI command flyout. **Copy**, **Edit**, **Share**, and **Delete** occupy the top row in that order. The remaining commands appear below. **Copy** puts the image and the original file on the clipboard. **Copy as path** copies its full path. **Save as** makes a byte-for-byte copy in the original format. Use **Ctrl+S** for Save as and **Ctrl+Shift+C** for Copy as path. [WinUI command bar flyout](https://learn.microsoft.com/en-us/windows/apps/develop/ui/controls/command-bar-flyout)

**Edit** previews rotation and horizontal flips. **Resize image** takes pixel dimensions and keeps the aspect ratio. Both export a new, orientation-correct PNG using the first frame. The original remains available. Editing is limited to 16,777,216 output pixels and resize can read sources up to 64 megapixels. [Windows bitmap transforms](https://learn.microsoft.com/en-us/uwp/api/windows.graphics.imaging.bitmaptransform)

**Open with** opens the Windows app chooser, **Share** opens the Windows share sheet, and **Set as** offers desktop background and lock screen. Windows selects available apps and enforces personalization settings and format support. **Delete** asks for confirmation before handing the file to the Windows Recycle Bin operation. Windows can warn separately if recycling is unavailable. [Windows Share sheet](https://learn.microsoft.com/en-us/windows/apps/develop/windows-integration/integrate-sharesheet-send) · [Windows recycle operation](https://learn.microsoft.com/en-us/windows/win32/api/shobjidl_core/nf-shobjidl_core-ifileoperation-setoperationflags)

## JPEG preview

JPEG selections use a background scaled decode with a 2048-pixel maximum edge and a 256-megapixel source limit. JPEG inputs outside the preview decoder's coverage can use the native worker and its 64 MiB decoded-pixel limit. The dispatcher discards results after replacement or shutdown. At most one JPEG decode runs in the app at a time. The Windows thumbnail and the in-memory bitmap cache can display a preview without waiting for a decode. [Implementation](../app/JpegPreview.cs) · [Runtime results](handoff.md#large-jpeg-opening-and-latency)

## ABI evidence

The interface definitions came from the installed x64 Windows App Runtime 1.8 package `8000.994.2142.0`. The local `Microsoft.UI.Xaml.winmd` SHA-256 is `b981f088601c83b8df33702a6f564f21f7bdf2c1296d5ebb4c89cec648185738`. Inspection confirmed the default interfaces for `Image`, `ImageSource`, `UIElement` and `WriteableBitmap`.

| Interface | IID | Slots used |
| --- | --- | --- |
| `IImage` | `220d3d8d-66de-53a1-a215-ba9c165565ab` | `put_Source` 7, `put_Stretch` 9 |
| `IImageSource` | `6c2038f6-d6d5-55e9-9b9e-082f12dbff60` | Queried for `put_Source` |
| `IUIElement` | `c3c01020-320c-5cf6-9d24-d396bbfa4d8b` | Queried for `put_Content` |
| `IWindow` | `61f0ec79-5d52-56b5-86fb-40fa4af288b0` | `put_Content` 9 |
| `IWriteableBitmapFactory` | `26e861d9-b080-512b-96c4-80050e7e08d1` | `CreateInstanceWithDimensions` 6 |
| `IWriteableBitmap` | `78c824a9-0e43-5f1e-93bc-d046cca82b7e` | `get_PixelBuffer` 6, `Invalidate` 7 |
| `IBuffer` | Windows SDK `windows.storage.streams.h` | `get_Capacity` 6, `get_Length` 7 |
| `IBufferByteAccess` | `905a0fef-bc53-11df-8c49-001e4fc686da` | `Buffer` 3, from Windows SDK `robuffer.h` |

The memory transfer uses the Windows-owned buffer returned by `IBufferByteAccess` while its owning references are live. Each copy checks the written range against the validated pixel length. The XAX verifier checked the graph and the x64 runtime check sampled exact bytes in both the bitmap and a WinUI render of the visual tree. [Runtime checks](verification.md#viewer-runtime-checks) · [Windows Runtime data buffer access](https://learn.microsoft.com/en-us/cpp/cppcx/obtaining-pointers-to-data-buffers-c-cx)
