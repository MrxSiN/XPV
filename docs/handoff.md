# XAX Photos handoff

## State

The active XAX checkout is the sibling `XAX` directory. The pin is `8c1773c3a58044fc9983ddf8b97d9d372159f319`, seed release 0061. [Toolchain pin](../xax-toolchain.json) · [Move to 0061](#move-to-xax-release-0061-2026-12-25)

The application is the WinUI 3 viewer `graph/XPV.xax`, described in [xpv.md](xpv.md). The rest of this section and the sections up to "Native WinUI startup" record the earlier PhotosX build.

| Checkpoint | Canonical root CID |
| --- | --- |
| Core checks | `9756b561954bd44024ba613deb2e941888d12da2f8ecb46fc5adbd435359f034` |
| Original WIC checks | `1cc573f8fb8a4fba3f4405189440e96f5cfae9ee47d835356c59afdb1b42ec93` |
| File acquisition and metadata transaction | `7332aa1450a2034224eaccc786ab8a2addfa5f100f4dcb0e01e9f6c4b9ded046` |
| Launcher and shared branch point | `1963154b7bc743577ccb005a9af929c4b73f7ec900911abcd1f9385e95d17cd5` |
| File tests and worker result reader | `ea5c5a46712b40a1d9e935344286bcf54956121f2aa2f4bab99f77eb85e41245` |
| Viewer queue | `05738519b01ec853e821a2d6dc8d37e8b1b39d8d8b782f7eba60c3b5075fe7bb` |
| WinUI bitmap staging | `7cec0b80811128a83c4c23eb8d4642b32394b8193ce25d99d83feaed6edde1eb` |
| Worker and WinUI control binding | `8138e2c71f04948d41c20203f3d26723c391b181068634d1feb10013747cb5ae` |
| Viewer checks before EXIF display | `bab25d48f831e874a89f9d0c4cefc146bf460eac8522e04f73f96d9f75890679` |
| EXIF display transforms and geometry checks | `9259b90cea1e0462ff6524f08b8a2bfd3133a9055da2bb8909b0554d4d76d508` |
| Viewer host with memory response | `b69f6ebd8dcd51c23e9d686106d40a04fc41d4aba3d81f29917137663e4a49d8` |
| Background process entry | `06893be8a67a33bf96fbcd107c4ff407609b2075f64344202f1a1501f4a244b5` |

`verify.ps1` replayed sixteen transactions and reproduced all six canonical stores on Windows 11 x64 build 26300. The worker entry branches from the launcher checkpoint. The viewer host extends the oriented viewer checks with a generation-checked, in-memory response opener. The x64 app, viewer DLL and worker built and passed the photo-opening smoke run below. [Viewer host graph](../graph/photo-viewer-host.xax) · [Worker graph](../graph/photo-decode-worker.xax)

The pinned seed verified two independent materializations of the DLL build snapshot. Both produced root `805f7b1eb6b27a8c07acf3cd14a65ee141ea326c7fc81a87192e93d5dbdb3227` and SHA-256 `38541099869eb0d70738723f53df503272d7f640ba6b43cf31e23040e770305f`. The ten managed imports matched their manifest signatures. NuGet restore succeeded and the C# and XML parsed without errors. DLL snapshot tooling (`new-viewer-request.py`, not in this repository)

## Continue here, 2026-12-26

The current graph has root `492cf691ee4f225e39d538704506578f275423203e800c3668a77ca87c6ac0a7`, 58 transactions, built with [XAX release 0061](#move-to-xax-release-0061-2026-12-25). The work is on branch `settings-color-speed`; the owner reviews and merges.

| Document | Holds |
| --- | --- |
| [README](../README.md) | The overview for users, and the build commands |
| [Guide](guide.md) | Every feature and shortcut |
| [Formats](formats.md) | What opens, how fast, and the limits |
| [Benchmarks](benchmarks.md) | The comparison with Microsoft Photos and its method |
| [Internals](xpv.md) | Behaviour, limits, checks and evidence |

Work after [Browsing, dock and commands](#browsing-dock-and-commands-2026-12-25) is recorded only in the evidence sections of `docs/xpv.md`, newest first.

Owner decisions that still apply:

- WinUI 3 is the only UI, from the first paint on. No Win32 window.
- A photo should be on screen within 100 ms. 150 ms is accepted when no spare is waiting.
- The spare is on by default and can be turned off. There is no autostart.
- The change to the sharp picture must be almost impossible to notice.
- XPV may keep small pictures on disk. A switch in the settings turns that off and deletes them.
- Photos from the owner's folders are only read. They are not copied into the repository or named in it.

Possible next steps, each needing the owner's go-ahead:

1. The items still marked `NOT RUN`, which need other hardware or a change of the owner's settings: a second monitor, a real touch screen or pen, a real scaling or theme change, sleep and sign-out, Narrator.
2. Formats that still miss the time target: JPEG XL, JPEG 2000 and lossless WebP, PNG and QOI by 2 ms, and in Windows' codecs AVIF and some raw files. HDR output is not built.
3. The remaining directive: editing. The gallery is built.
4. An installer or a release. Today a user copies the bootstrap DLL by hand.

XAX issues [519](https://github.com/MrxSiN/XAX/issues/519) and [520](https://github.com/MrxSiN/XAX/issues/520) are open and still occur with release 0061. Until 520 is fixed, keep functions that run often to four machine parameters. XAX has no SIMD; issue [551](https://github.com/MrxSiN/XAX/issues/551) asks for it and blocks nothing.

## Photo-opening milestone

The unpackaged x64 WinUI shell implements **Open photo** and accepts one photo path on the command line. The Windows App SDK projection owns startup, the picker, and the window and dispatcher events. The host queries the displayed control for its SDK-defined `IImage` interface. The pinned native XAX DLL owns the selection queue, worker monitoring, response validation, bitmap upload and final `Image.Source` assignment.

The dispatcher polls the worker without waiting. A background task copies the response into bounded memory, then the XAML thread adopts an in-memory `IStream` and uploads bounded batches. Only the current generation can publish. The host retires stale output, closes the staged frame, waits for cleanup and acknowledges the exact retired generation. During window close it invalidates selection, terminates an active worker via its owned handle and polls until retirement.

The XAX upload applies all eight source EXIF orientations while converting straight RGBA to premultiplied BGRA. Orientations 5–8 exchange the width and height. The orientation transaction includes 48 expected destination offsets for a non-square 3×2 frame. The worker protocol still carries raw pixel order and orientation metadata. [WinUI host and build boundary](viewer.md#winui-host)

## Windows x64 build and smoke run

Built the native viewer DLL and worker with XAX seed 0059. Built the SDK host with `dotnet build ./app/PhotosX.csproj -c Debug --nologo` using .NET SDK 10.0.402 and Windows App Runtime 1.8 x64 package `8000.994.2142.0`. Fixed compiler warning CS9191 by passing the `IImage` IID with `in` to `Marshal.QueryInterface`. The final build reported zero warnings and zero errors. [Build commands](viewer.md#winui-host)

| Artifact | SHA-256 |
| --- | --- |
| `PhotosX.exe` app host | `540aa2873647a600702528249081091a7993416a2e11ceeced448cb017139c8a` |
| `PhotosX.dll` managed app | `49e8849e595b217da84c1ba81c96406bc57af11e3e9786112c60addebe4f3c9a` |
| `PhotosXViewer.dll` | `10dd67571f5ab368f57d8f5275015ab437cef4910d2267f934f1821984516b6b` |
| `PhotosXWorker.exe` | `6075d778bff174aca46cee3c12aac0df4495bee902b6d3894f295484b03dbb70` |
| `PhotosXViewerChecks.exe` | `e90f38ec0625b22a43fecff9926c901e214cf2550a012337ac3af6954e775d95` |

The runnable app and its dependencies are in `app/bin/Debug/net10.0-windows10.0.26100.0/win-x64`. The native build artifacts and provenance are in `out/photosx-native`.

| Fixture | Live WinUI result |
| --- | --- |
| `rgba-2x2.png` | The command line and picker both displayed the square image with its expected alpha compositing. |
| `orientation-6.tiff` | The command line and picker both displayed the expected 3×2 landscape orientation from the 2×3 source. The brightest corner was at bottom left and the darkest at top right, consistent with a clockwise quarter turn. |
| `wide-1021x2.bmp` | The command line and picker both displayed the repeating ramp in a narrow strip at its 1021:2 aspect ratio. |

Selected TIFF, BMP and PNG successively in the same window and observed each replacement. Picker cancellation preserved the previous image. Closed two idle test windows normally and observed no running worker or remaining `frame.pxr8` file after the runs.

The viewer check executable exited 0 from the project root. The worker harness passed its exact TIFF and BMP payload comparisons, Unicode paths, malformed input and protection of an existing output. Live rendering was visually inspected. Worker harness (`tests/worker-runtime.ps1`, not in this repository) · [Acceptance matrix](verification.md)

## JPEG and worker lifetime

The picker accepts `.jpg`, `.jpeg`, `.jpe` and `.jfif`. The 32×48 JPEG fixture has EXIF orientation 6. The worker harness verified the JPEG container, raw dimensions, sample colors and alpha. Both opening paths displayed the expected six swatches in a 48×32 image. [JPEG fixture](../tests/fixtures/orientation-6.jpg)

The dispatcher now clears the displayed bitmap when it accepts a replacement selection and cancels an obsolete active worker. It waits for the process handle to signal and for private directory cleanup before acknowledging retirement. A retired response read checks cancellation between 256 KiB reads. Presentation checks for a newly requested path or shutdown before setting the source.

The opt-in lifecycle checks passed three runs on Windows 11 x64. A 4096×4096 progressive JPEG took about 1.9 seconds in an uninterrupted worker probe. The checks replaced it during active decode and during staged bitmap upload, then sent the system Close command while a real worker was active. Only the intended frames reached `Image.Source`. Canceled workers exited with 1223, and their private directories were deleted before retirement or window teardown. No worker process or `frame.pxr8` file remained. `verify.ps1`, the viewer check executable and the extended worker harness passed again. [Lifecycle test and reproduction](verification.md#viewer-lifecycle-regression)

The app embeds a seven-size ICO and sets it on the WinUI window. The final Debug app built with zero warnings and zero errors. Icon preview (`app/Assets/PhotosX.png`, not in this repository) · ICO (`app/Assets/PhotosX.ico`, not in this repository)

| JPEG lifecycle milestone artifact | SHA-256 |
| --- | --- |
| `PhotosX.exe` | `c4e4f8506b9551b07a273be31831ad956e5fd2b02cfc0c47d4db01a2b2aa6cb6` |
| `PhotosX.dll` | `29660366946e90fc07029b23b9bbe049e5798b2dd0c5a2129e006abfe03a682d` |
| `PhotosX.ico` | `e28d40c19f279bddee88e66627d6fa60713b69a3bd16e30f58d8c927032feb5e` |

## Large JPEG opening and latency

The 11,820×16,716 user JPEG is progressive. Its full RGBA payload would require 754 MiB, so the original 64 MiB XAX worker returned `0x88982F51`. JPEG display now decodes and scales off the XAML thread through PhotoSauce's libjpeg-turbo plugin, pinned at `3.2.0-preview1`. The bitmap is capped at 2048 pixels on its longest side and EXIF orientation is applied before display. For large JPEG files the app can show a Windows-cached or embedded thumbnail while the scaled bitmap is being decoded. The four most recent JPEG bitmaps are cached in memory by path, file length and last-write time. Unhandled JPEG inputs fall back to the XAX worker. [JPEG plugin](https://www.nuget.org/packages/PhotoSauce.NativeCodecs.Libjpeg/3.2.0-preview1) · [Windows thumbnail options](https://learn.microsoft.com/en-us/uwp/api/windows.storage.fileproperties.thumbnailoptions)

Three x64 Release WinUI runs on the supplied JPEG assigned the first image source in 106–179 ms with a Windows thumbnail available, assigned the 1448×2048 scaled source in 1.24–1.52 seconds, and reopened it from the app cache in 2–3 ms. These durations start at the open request and end at image-source assignment. A large first open without a thumbnail waits for the scaled decode. The normal Release app opened the supplied JPEG. The EXIF JPEG fixture, worker harness, viewer checks, graph replay, and live replacement and shutdown checks passed. [JPEG test and reproduction](verification.md#jpeg-opening-latency)

## Runtime acceptance and viewer controls

Terra built and ran the two x64 WIC checks and verified seven injected COM failures using the pinned viewer DLL and instrumented interfaces. Luna added exact BGRA8 comparisons for the PNG's native bitmap and WinUI composite over black and white and for the orientation-6 TIFF. Both harnesses passed on Windows 11 Pro x64 build 26300. [Viewer runtime evidence](verification.md#viewer-runtime-checks)

Job-directory creation now runs off the dispatcher. A stale preparation is removed before another native worker starts. Tests passed for selection during delayed creation, failure to create a directory, and a real sharing violation that deferred retirement until cleanup could retry. The lifecycle, worker and graph checks also passed. [I/O log](../out/photosx-tests/continuation-io.log) · [Lifecycle log](../out/photosx-tests/continuation-lifecycle.log)

The SDK shell now offers a top-level folder list and uses the selected photo's directory for filename-ordered navigation. Left and Right and the Previous and Next buttons share the existing open pipeline and stop at folder boundaries. The viewport supports zoom in, zoom out and Fit. The harness verified list refresh, empty-folder state, both navigation paths, and fit on photo changes. [Controls](viewer.md#folder-navigation-and-zoom) · [Runtime log](../out/photosx-tests/continuation-viewer-controls.log)

The portable x64 Release build opened the TIFF from the command line, enabled Next and exited cleanly. The 48×32 orientation-6 JPEG test logged source-assignment and cache-reopen timings separately. Full performance benchmarks and signed installation remain pending. Portable build (`out/photosx-portable`, not in this repository) · [Portable smoke log](../out/photosx-tests/portable-smoke.log) · [JPEG timings](../out/photosx-tests/continuation-jpeg.log)

## Folder thumbnails

The folder list now loads previews for realized rows with three concurrent requests. Terra verified Windows thumbnail-provider behavior and identified that the TIFF fixture needs EXIF-aware decoding for its 3×2 thumbnail. Luna extended the live controls check to verify that the highlighted decoded thumbnail follows Left and Right. The x64 run also verified that the gallery scrolls an offscreen selection into view without reusing another photo's preview. The portable Release build passed its TIFF launch and clean-exit smoke test. Implementation (`app/ViewerWindow.Thumbnails.cs`, not in this repository) · [Gallery log](../out/photosx-tests/thumbnail-check/gallery.log) · [Portable smoke log](../out/photosx-tests/thumbnail-check/portable-smoke.log)

## Photo context menu

The displayed photo now has a WinUI context menu with clipboard, copy, edit, resize, delete and Windows integration commands. Terra implemented original-format copy, rotate, flip and aspect-locked PNG resizing. Luna implemented the system app chooser, share sheet, desktop background and lock screen. [Photo commands](viewer.md#photo-context-menu)

The runtime check exercised the attached WinUI menu, verified clipboard data without modifying the user clipboard, canceled Delete, and confirmed that commands target the currently displayed photo. A disposable PNG was recycled and restored through the Windows shell. The export checks compared the original-format copy byte for byte, validated rotated and flipped TIFF pixels in the PNG outputs, and checked resized dimensions. The portable Release build opened and canceled Edit, Resize image and Save as from the menu. [Commands log](../out/photosx-tests/photo-commands-check/photo-commands.log) · [Recycle Bin log](../out/photosx-tests/photo-commands-check/recycle.log) · [Portable smoke log](../out/photosx-tests/photo-commands-check/portable-smoke.log)

## WinUI 3 layout

The WinUI 3 refresh uses the native TitleBar, Mica, themed surface and thumbnail cards, a viewer footer, and themed Edit and Resize dialogs. The gallery docks below the viewer at compact widths and retains its selected thumbnail. Terra verified the expanded native flyout with Copy, Edit, Share and Delete on the top row. Luna refreshed the gallery, including its loading and empty states. The portable x64 Release check confirmed the row placement and clean exit. [Viewer layout](viewer.md#folder-navigation-and-zoom) · [Controls log](../out/photosx-tests/fluent-check/viewer-controls.log) · [Menu log](../out/photosx-tests/fluent-check/photo-commands.log) · [Portable smoke log](../out/photosx-tests/fluent-check/portable-smoke.log)

## Decisions and contracts

- Use a seekable `IStream` as the core WIC input. A file adapter opens a bounded UTF-16 path read-only with write sharing denied. It releases the stream after decode. A direct stream caller owns COM initialization and its input reference.
- Use SDK-derived Win64 imports and COM slots with an initialized borrowed 4096-byte view. Check the caller budget and WIC's 32-bit transfer limit before eager pixel materialization. Expose an owned RGBA8 `IWICBitmap` through the descriptor and use a separate scratch page for bounded tile copies.
- Keep COM interface references as checked-at-use foreign handles. The result descriptor and explicit `wic_close_rgba8` carry the application-level ownership rule. The XAX verifier tracks the borrowed memory and effects. Windows COM reference-count behavior must be validated at runtime.
- Keep raw decoded pixel order and straight-alpha SDR. Read the frame count and container ID from the decoder. Read JPEG/TIFF EXIF orientation from the frame's query reader, validate `VT_UI2` and range, and clear each result variant. ICC profiles, other EXIF fields, animation timing and encoder integration are separate work.
- Use a transient native child process for background decoding. Release 0059 documents `win64-c-effect` callbacks with leading non-memory effects only. A verified callback-local memory-authority and shared job-data path remains outstanding. The process has its own COM apartment and XAX-owned view. The viewer queue polls with zero timeout and rejects stale generations. The host owns private directory creation and cleanup, scheduling, and dispatcher integration. [Background contracts](background-decoding.md) · [XAX thread model issue](https://github.com/MrxSiN/XAX/issues/350)
- The worker currently reads frame zero with a 64 MiB decoded RGBA ceiling. It writes straight RGBA8 and metadata without sharing COM interfaces across processes. Paths, headers and I/O lengths are bounded. The output is created exclusively, and the worker marks a failed partial result for deletion where supported.
- Use deterministic PNG, orientation-6 TIFF and JPEG, and wide BMP fixtures. The TIFF and JPEG tests cover raw pixel mapping through orientation metadata. The BMP exercises the worker's boundaries between multiple horizontal chunks. The viewer executable and worker harness passed on native Windows x64. Worker harness (`tests/worker-runtime.ps1`, not in this repository)
- Keep one replaceable pending selection and at most one active, ready or retired job. Create job directories only when starting a selection. Use exact-generation acknowledgement after cleanup before reusing the job slot. Closing the selection invalidates active output and drops pending work. Draining an active process is the host's shutdown responsibility.
- The SDK shell owns the `Image`. It lends a queried `IImage` reference and distinct initialized queue and frame pages to the viewer exports. The XAML dispatcher serializes page access. The legacy file-backed graph opener and the app's memory opener share validation logic in the host graph. App upload slices read from memory on the dispatcher. [Viewer contracts](viewer.md)

## WinUI 3 metadata

Read-only metadata inspection used `Microsoft.UI.Xaml.winmd` from the installed x64 Windows App Runtime 1.8 package `8000.994.2142.0` and the Windows SDK `IBuffer` and `IBufferByteAccess` headers. The restored Windows App SDK 1.8.11 package contains a byte-identical `Microsoft.UI.Xaml.winmd`. The [viewer ABI table](viewer.md#abi-evidence) records the metadata hash, default interfaces, IIDs and method slots.

## Large-photo and GPU roadmap

The goal is a fast first preview and responsive Left and Right navigation in folders with thousands of high-resolution photos. The current viewer already has scaled JPEG decoding, a small decoded JPEG cache, and a virtualized gallery that loads thumbnails for realized rows. The native path uses a transient WIC process and staged `WriteableBitmap` upload. Use the current x64 Release for comparison. Windows **Open with** resolves this executable and opened a TIFF through the registration. Release executable (`out/photosx-release/PhotosX.exe`, not in this repository) · [Shell verification](../out/photosx-openwith-backup/shell-verification.log) · [JPEG baseline](#large-jpeg-opening-and-latency)

1. **Measure cold opening and navigation separately.** Time first visible preview, screen-sized frame, and arrow key to the next visible photo. Record file read, codec decode, bitmap upload, and presentation separately so `Image.Source` assignment and visible presentation can be compared. Use cold and warm caches, a folder of at least 1,000 photos, and a mix of large baseline and progressive JPEGs and native-worker formats. Report median and p95 alongside peak CPU memory, GPU memory, and any input stalls. [Current timing harness](verification.md#jpeg-opening-latency) · [Benchmark methodology](verification.md#performance-methodology)
2. **Make previews and adjacent photos fast first.** Show a cached, embedded, or quick preview while a display-sized decode runs. Keep the displayed image visible until a preview for the latest selection is ready. Prefetch the next and previous previews with a bounded background queue, prioritize the direction of travel, and cancel obsolete work on rapid navigation, folder changes, or close. Give interactive opens priority over prefetch and gallery work. Key cache entries by path, source revision, and preview size. Bound decoded cache bytes and concurrent reads and decodes. Start with the existing JPEG path, then measure and extend the native worker path where it helps. JPEG host (`app/ViewerWindow.Jpeg.cs`, not in this repository) · [Viewer queue and presentation](viewer.md#queue-and-job-ownership)
3. **Prototype GPU presentation when measurements show a benefit.** Use Direct2D or Direct3D through a WinUI 3 `SwapChainPanel` for pixel conversion, scaling, zoom, pan, and transitions. Use display-sized textures at Fit and load only the high-resolution tiles needed for the current viewport at higher zoom, within a GPU memory budget. The 11,820×16,716 fixture needs about 754 MiB for a single full-resolution RGBA copy. Keep the existing presentation path available for unsupported adapters or graphics-device loss. Treat GPU-assisted codec decode as a separate experiment because it depends on the format and hardware. [WinUI DirectX interop](https://learn.microsoft.com/en-us/windows/windows-app-sdk/api/winrt/microsoft.ui.xaml.controls.swapchainpanel?view=windows-app-sdk-1.8) · [Direct2D GPU effects](https://learn.microsoft.com/en-us/windows/win32/direct2d/effects-overview)

The first implementation increment is the timing baseline plus bounded adjacent JPEG preview prefetch. Check that rapid Left and Right navigation publishes only the latest selection, the selected thumbnail stays synchronized, changed files invalidate cached previews, and prefetch stays within the memory budget. Compare the measured transition latency before deciding whether to replace the rendering path. Viewer controls check (`tests/viewer-controls.cs`, not in this repository) · [Lifecycle regression](verification.md#viewer-lifecycle-regression)

## Continuation of the PhotosX build

1. Start with the timing baseline and adjacent JPEG preview prefetch. [Large-photo and GPU roadmap](#large-photo-and-gpu-roadmap)
2. Extend x64 acceptance to WIC and WinUI factory fault injection, interrupted response reads, display scaling and accessibility. Complete release performance benchmarking and signed installation evidence. [Acceptance matrix](verification.md)
3. Extend the folder gallery into an indexed library. Continue edit history and export, settings, and Windows integration against the [architecture](architecture.md). Keep toolchain and platform updates at reviewed exact pins.

## Native WinUI startup, 2026-12-24

Up to [Move to XAX release 0060](#move-to-xax-release-0060-2026-12-25), the sections below were built with a development commit of 0060, and the WinUI graph and program were named `XPV-winui`.

| Item | Value |
| --- | --- |
| XAX commit | `ae718dfca849accbf2e62542b9291b3319ca27fb` |
| `compiler/bootstrap/windows/xaxc-windows-x86_64.exe` (0059 seed) | SHA-256 `6c569cfc3aa8cfa9f31e59c4d0a91325ac6ee3d3552d22b188552792f4221742` |
| `winui-start.xax` | SHA-256 `6e7f5519ae65fc447da776abea65bdfca7a71e545404777369aa4627fa202555` |
| `winui-start.exe` | 8,192 bytes, SHA-256 `d28115c16f4d0c67410f69010e2c10e90a3d5cc0ed22888bfbf2e5b64d8f000f`, equal to the upstream record |
| `Microsoft.WindowsAppRuntime.Bootstrap.dll` 2.7.2 | SHA-256 `795aad638b5ec9b1c77f18b65d6e0fa2c9952c7d7f33a8c7fd6545bcea849ad2`, valid Microsoft signature |
| `Microsoft.UI.Xaml.winmd` 2.7.2 | SHA-256 `3f7dfa198dca0f7c94a826e4f73b228f9b2e500ad460df7c8e67bd6c0638d466` |

| Status | Result |
| --- | --- |
| `EXECUTED` | `verify`, `resolve` and `build` of the unchanged `winui-start.xax` succeeded on Windows 11 build 26300. |
| `EXECUTED`, not passed | The first launch did not exit within 15 seconds and was ended by the harness. Its state was not captured and the cause is unknown. |
| `EXECUTED` | The next 44 launches of the same file exited 74. Five copies with different file hashes also exited 74, so a first-launch scan of an unknown file did not reproduce the stall. |
| `NOT RUN` | Performance measurements. Another session was running the XAX test suite on this PC. |
| Decision | The owner accepted the unexplained stall, asked to proceed, and chose WinUI 3 only: no Win32 window before WinUI loads. The launch-to-photo target stays 100 ms, with about 0.3 s as an interim target for this first build. |

### Native WinUI 3 viewer, first build

`transactions/xpv-winui.batch` on `graph/XPV.xax` gives `graph/XPV-winui.xax`. The Win32 graph and `build/XPV.exe` are unchanged and stay the working app until the WinUI build matches them. [State, exit codes and limits](xpv.md#winui-3-window)

| Item | Value |
| --- | --- |
| Root CID | `e5974a9e20d06649bc9aad494bbe7720d7172413bbb8b4e306b4424dab1e0d15` |
| `graph/XPV-winui.xax` | SHA-256 `3480c3668ec847374c54a43700ff328f33bad87d859ee60304f6a042091e3c55` |
| `build/XPV-winui.exe` (not committed) | 60,416 bytes, SHA-256 `429c4ffc2bf3c9042aa7ab49fc6511f06eaecf5cf063a5b1b4673c04aebd56b0` |

| Status | Result |
| --- | --- |
| `EXECUTED` | An independent replay of the transaction, `verify`, `resolve` and `build` gave the same graph and executable. |
| `EXECUTED` | Empty window with `Loaded`, then the title, then the photo, each tested on its own: 10, 10 and 12 normal closes, all exit 0. |
| `EXECUTED` | The fixtures and JPEGs up to 259 megapixels display upright. A 476-megapixel JPEG is rejected with `0x88982F51`. |
| `EXECUTED` | 70 closes from 0 to 552 ms after the window appeared all exited 0, with no process left. |
| `EXECUTED` | Corrupt, missing, non-image and network inputs give the Win32 build's exit codes. |
| `EXECUTED` | Forced failures: missing bootstrap DLL (loader error `0xC0000135`), an unavailable runtime version (exit 2), activation (15), `IImage` query (53) and pixel buffer (56). |
| `NOT RUN` | The other failure codes, a leak test over time, COM reference counts of XAML objects (only the two delegates are counted) and performance. |

A completion message handled while the window was closing first made two of about 40 closes exit 55. The handler now checks that the window still exists. About 150 later closes and the 70 above did not repeat it, which is not proof.

Correction: this build exits 9 when it is closed before `Loaded` fires (40 of 40 closes on first sight). The 70 closes above started too late to show it. The next transaction fixes it.

### Controls, window size and photo before window

`transactions/xpv-winui-controls.batch` follows `xpv-winui.batch` and gives the current `graph/XPV-winui.xax`.

| Item | Value |
| --- | --- |
| Root CID | `f0cde1acb747ec3eb0574cad4baf00e30f25a8ee90a93817fcc289813065e83b` |
| `graph/XPV-winui.xax` | SHA-256 `486c1cc953d5c1e9c187d48ad9844d7d1402027afa51e817f4bb68a26484fa8c` |
| `build/XPV-winui.exe` (not committed) | SHA-256 `75e6c4eb4a036e9c855f6f83b6b9bedc26a6e1019a3b57a332415818f9179ce7` |

| Status | Result |
| --- | --- |
| `EXECUTED` | An independent replay of both transactions and a build gave the same graph and executable. |
| `EXECUTED` | 40 closes on first sight and 25 closes over the first 600 ms exited 0. The four fixtures exited 0. |
| `EXECUTED` | The photo is set before `Activate` when its decode has finished, and after it otherwise. Scratch variants proved both paths. |
| `EXECUTED` | Photos up to the work area show at exactly their pixel size at 96 DPI. A scratch build forced to 144 DPI kept one bitmap pixel to one physical pixel. |
| `EXECUTED` | F11, Alt+Enter and Esc with real key input. 50 fullscreen toggles moved handles from 628 to 631 and GDI objects from 15 to 15. |
| `NOT RUN` | A real 150% display, a second monitor, forced exits 59, 61 and 62, and focus after a launch from Explorer. |

Known gaps: no zoom, leaving fullscreen that began during "Opening" restores the 800x600 window, and holding F11 repeats the toggle.

### Zoom, pan, full detail and the higher source limit

`transactions/xpv-winui-zoom.batch`, then `transactions/xpv-winui-limit.batch`, follow `xpv-winui-controls.batch` and give the current `graph/XPV-winui.xax`. This replaces the "no zoom" gap above.

| Item | Value |
| --- | --- |
| Root CID | `77b89b6c39cf3f3f610361f78647acc514c65c75d56b139c4837eb383cecdea5` |
| `graph/XPV-winui.xax` | SHA-256 `8f82be3aaa482d37eb04414c4422c7c7bd38a6197107d8887ca030abf8c4da61` |
| `build/XPV-winui.exe` (not committed) | SHA-256 `0b6d1dc8d886f09f62d8b0dfc1559caf2ee4efbb641806bf3983e692ca9ed36b` |

| Status | Result |
| --- | --- |
| `EXECUTED` | An independent replay of all four transactions and a build gave the same graph and executable. |
| `EXECUTED` | `tests/xpv-winui-zoom-checks.batch` exits 0. A mutant with orientation 6 broken exits 1. |
| `EXECUTED` | Independent check at 100%: all 2,300,311 captured pixels of a 4096x3000 BMP matched their source position. |
| `EXECUTED` | At 100%, TIFF in all 8 orientations, PNG and BMP matched the source exactly, also after panning. |
| `EXECUTED` | 40 closes on first sight exited 0. So did closes during a detail decode. |
| `EXECUTED` | Both 476-megapixel progressive JPEGs open. A crafted 23170x23170 JPEG opens and 23171x23171 is rejected with `0x88982F51`. |
| `EXECUTED` | 200 zoom and pan cycles moved handles from 644 to 635, with GDI and USER objects unchanged. |
| `NOT RUN` | Performance, scaling other than 100%, a second monitor, touch and pen. |

Known limit: the Windows codec decodes all coefficients of a progressive JPEG again for every detail decode. On a 476-megapixel photo each pan step peaks at about 1.4 GB and then returns to about 70 MB. A crafted file at the limit reaches about 3.1 GB.

### Initial performance baseline, 2026-12-24

`MEASURED` on a busy PC with the owner's approval, for comparison after the XAX 0060 release. Another session's tests kept the CPU 44% to 79% busy, viewer included, so repeat this on an idle PC before drawing conclusions.

- XPV: commit `c67985b`, `build/XPV-winui.exe` SHA-256 `0b6d1dc8d886f09f62d8b0dfc1559caf2ee4efbb641806bf3983e692ca9ed36b`, XAX `ae718dfca849accbf2e62542b9291b3319ca27fb`.
- Microsoft Photos 2608.1401.21.0 and ImageGlass 10.0.906.0. AMD Ryzen 9 5900HS, 2560x1440 at 165 Hz, balanced power plan, mains power, Windows 10.0.26300.
- Method: 5 rounds in rotating order, new process each time, files already in the disk cache. Each photo is a progressive JPEG with a magenta block in the middle. "Photo" is the time from launch until the window's centre pixel is magenta. It does not show whether a viewer drew a preview first. CPU time and private memory are read 1.5 s later. XPV starts directly and the others through their registered file type, which adds some shell time to theirs.

| Photo | Viewer | Window, ms | Photo, ms (min to max) | CPU, ms | Private memory, MB | Peak, MB |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| 3508x2480, 8.7 MP | XPV | 99 | 246 (229 to 358) | 422 | 63 | 78 |
| | Photos | 490 | 925 (799 to 1647) | 2250 | 144 | 166 |
| | ImageGlass | 354 | 744 (630 to 906) | 1031 | 275 | 287 |
| 10000x4948, 49.5 MP | XPV | 97 | 1228 (1158 to 1418) | 1453 | 66 | 196 |
| | Photos | 406 | 892 (836 to 3236) | 2969 | 276 | 278 |
| | ImageGlass | 334 | 663 (642 to 702) | 1953 | 735 | 798 |
| 12288x8192, 100.7 MP | XPV | 100 | 1451 (1421 to 1805) | 1703 | 64 | 342 |
| | Photos | 397 | 981 (906 to 3810) | 3078 | 405 | 405 |
| | ImageGlass | 345 | 679 (653 to 790) | 2438 | 1298 | 1302 |

Values are medians. Installed size: XPV 0.5 MB with the bootstrap DLL, Photos 527 MB, ImageGlass 106 MB. XPV and Photos also use the shared Windows App Runtime, about 120 MB.

XPV uses the least CPU time, memory and storage in all three cases. It is the fastest only on the small photo, and it misses the 100 ms target in every case. On the larger photos the decode dominates.

### Fewer decodes while panning

`transactions/xpv-winui-pan.batch` follows `xpv-winui-limit.batch` and gives the current `graph/XPV-winui.xax`. The baseline above was measured before it.

| Item | Value |
| --- | --- |
| Root CID | `a0569837e577c40056518eba7f4ed6b52aac7c5a993217f81022e9410c4f6900` |
| `graph/XPV-winui.xax` | SHA-256 `245a0fcf580f08395d25afdca5ce92b6451821cce1654b996b59a526f05c5ed4` |
| `build/XPV-winui.exe` (not committed) | SHA-256 `ba03f8b3caf426e05b3d64eaf061c9c926e1df3648e3c463aecb359da504cb3b` |

| Status | Result |
| --- | --- |
| `EXECUTED` | An independent replay and build gave the same graph and executable. The zoom check program exits 0, and a mutant without the bottom-edge test fails. |
| `EXECUTED` | Independent check: after pans of 40, 500 and 300 pixels at 100%, all 2,300,311 captured pixels matched, and the source offset moved by exactly the drag distance. |
| `EXECUTED` | 40 closes on first sight exited 0. |
| `EXECUTED` | On a 476-megapixel progressive JPEG, 40-pixel pans started no decode. A pan beyond the margin started one, with a peak of about 1.4 GB. |
| `NOT RUN` | Performance of this build. |

### First-pass preview of progressive JPEGs

`transactions/xpv-winui-preview.batch` follows `xpv-winui-pan.batch` and gives the current `graph/XPV-winui.xax`. An XAX decoder reads only the DC scans, which hold the photo at 1/8 size, and shows them until the Windows codec has the final picture. Any other or inconsistent file gets no preview.

| Item | Value |
| --- | --- |
| Root CID | `c2e6619543286323c76304a0215a02b0aec39d5164a7ac5daea91a8f62138af3` |
| `graph/XPV-winui.xax` | SHA-256 `48ff50853a9c7e5e53cd51376c917e0334ca510626ec6618f4080b4c4f47a626` |
| `build/XPV-winui.exe` (not committed) | SHA-256 `1e18b8147aa60581f19f7806e56a25fdc62a963889c08df1dd24d19f4dd32a9b` |

`MEASURED` 2026-12-25 on a busy PC (CPU 40% to 47%, viewer included), medians of 5 rounds (7 for the small photo), alternating the two builds. "Final" is the last change seen at eight points in the picture.

| Photo | Build | First picture, ms | Final picture, ms | CPU, ms | Peak private memory, MB |
| --- | --- | ---: | ---: | ---: | ---: |
| 8.7 MP | `f7ea93b` | 240 | 406 | 438 | 78 |
| | preview | 204 | 385 | 469 | 79 |
| 49.5 MP | `f7ea93b` | 1060 | 1060 | 1266 | 196 |
| | preview | 235 | 1221 | 1359 | 202 |
| 100.7 MP | `f7ea93b` | 1263 | 1263 | 1453 | 342 |
| | preview | 360 | 1648 | 1750 | 354 |

The final picture comes later on large photos because the preview and the full decode run one after the other. These three files were re-saved by Pillow with one interleaved DC scan. The owner's own photos store one DC scan per component, so more of the file is read, and they have not been timed.

| Status | Result |
| --- | --- |
| `EXECUTED` | An independent replay and build gave the same graph and executable. `tests/xpv-jpeg-dc-checks.batch` (79 cases with 40,000 mutations) and the zoom checks exit 0, and mutants of the decoder make the checks fail. |
| `EXECUTED` | 40 closes on first sight, 30 closes from 0 to 1160 ms during preview and full decode, and a 476-megapixel photo all exited 0. |
| `EXECUTED` | In 360 photos, all 261 progressive JPEGs get a preview and the 92 baseline JPEGs and 7 PNGs do not. |
| `EXECUTED` | Files damaged after the DC scans end with the same exit code as before. |
| `NOT RUN` | A second monitor, other display scaling, touch and pen. |

### Preview and full decode in parallel

`transactions/xpv-winui-parallel.batch` follows `xpv-winui-preview.batch` and gives the current `graph/XPV-winui.xax`. [Who frees what in each completion order](xpv.md#winui-3-window)

| Item | Value |
| --- | --- |
| Root CID | `584f6a9f2880af803562927f60f0c639169eb0da66e04147c00d7bb177085103` |
| `graph/XPV-winui.xax` | SHA-256 `a6eb80e6859e127d89ed3e997856d0b51291e07b8a2cea1f78a5720bcffb7528` |
| `build/XPV-winui.exe` (not committed) | SHA-256 `50abb359241ebf4218b74196c08c58c2b099d706ab98693a3f3afa7c76852d53` |

`MEASURED` 2026-12-25 on a busy PC, medians of 4 alternating rounds. Times come from screenshots compared with the settled picture, so they are accurate to about 60 ms and the capturing itself slows both builds a little. Do not compare them with the tables above. The two original photos store one DC scan per component.

| Photo | Build | First picture, ms | Final picture, ms | CPU, ms | Peak private memory, MB |
| --- | --- | ---: | ---: | ---: | ---: |
| 100.7 MP, re-saved | `2d8a6fb` | 415 | 1513 | 1766 | 354 |
| | parallel | 433 | 1213 | 1742 | 355 |
| 50.3 MP, original | `2d8a6fb` | 316 | 668 | 820 | 203 |
| | parallel | 273 | 465 | 899 | 204 |
| 476.1 MP, original | `2d8a6fb` | 1745 | 5752 | 5938 | 1470 |
| | parallel | 1801 | 4102 | 6055 | 1468 |

Known problem: the XAX decoder needs about 1.6 s of CPU for the DC scans of the 476-megapixel photo and about 0.3 s for the 100.7-megapixel one, over 100 ns per block. That delays the first picture of very large photos.

| Status | Result |
| --- | --- |
| `EXECUTED` | An independent replay and build gave the same graph and executable. Both check programs exit 0, and mutants of the new code fail them. |
| `EXECUTED` | 40 closes on first sight and 30 closes from 0 to 1160 ms exited 0. |
| `EXECUTED` | Each completion order, produced by scratch builds that delay one thread. The preview never replaces the final picture. |
| `EXECUTED` | 100 opens left the handle count unchanged. Baseline JPEG and PNG start no preview thread. |
| `NOT RUN` | A second monitor, other display scaling, touch and pen. |

### Faster preview decoder

`transactions/xpv-winui-preview-fast.batch` follows `xpv-winui-parallel.batch` and gives the current `graph/XPV-winui.xax`. It fixes the slow decoder noted above.

| Item | Value |
| --- | --- |
| Root CID | `7ef13f85a22c88518e0e68875ca32f3c7d148c96b74ea958d2acc1e9fd98cc4e` |
| `graph/XPV-winui.xax` | SHA-256 `865061a5895cf9c6b1af26ebf6e51ccd88a26acd82d257b2f5ecf96d8ac3c273` |
| `build/XPV-winui.exe` (not committed) | SHA-256 `43a8da9e12a0b6bb5196d4099f4a3ff3d917108185a24f87a87bdda39bca445f` |

Cause: XAX `ae718dfc` allocates registers only for functions with at most 4 machine parameters and 1 machine result, whose calls pass at most 4 values. The hot functions had 5 parameters, so every value went through the stack. They now fit the limit, and an 11-bit table decodes most codes in one step.

`MEASURED` 2026-12-25 on a busy PC, medians of 4 alternating rounds, same method as the table above.

| Photo | Build | First picture, ms | Final picture, ms | CPU, ms | Peak private memory, MB |
| --- | --- | ---: | ---: | ---: | ---: |
| 50.3 MP, original | `1e94d4d` | 283 | 478 | 907 | 203 |
| | fast preview | 232 | 469 | 664 | 203 |
| 100.7 MP, re-saved | `1e94d4d` | 435 | 1355 | 1868 | 355 |
| | fast preview | 271 | 1262 | 1469 | 354 |
| 476.1 MP, original | `1e94d4d` | 1885 | 4472 | 6445 | 1468 |
| | fast preview | 263 | 4509 | 4805 | 1428 |

The first picture now takes about 230 to 270 ms whatever the size, so startup is the limit.

| Status | Result |
| --- | --- |
| `EXECUTED` | An independent replay and build gave the same graph and executable. Both check programs exit 0. |
| `EXECUTED` | Old and new decoder agree on 134,376 valid, damaged and truncated streams. On 360 photos they accept the same 261. 257 previews are identical and 4 very large ones are thinned on purpose. |
| `EXECUTED` | 40 closes on first sight and 30 closes from 0 to 1160 ms exited 0. |
| `NOT RUN` | The delayed-thread builds were not repeated, because the threading did not change. A second monitor, other display scaling, touch and pen. |

### No opening animation, and a second comparison

`transactions/xpv-winui-startup.batch` follows `xpv-winui-preview-fast.batch` and gives the current `graph/XPV-winui.xax`. It turns the window transitions off before `Activate` and on again at `Loaded`. [Startup timeline and rejected options](xpv.md#winui-3-window)

| Item | Value |
| --- | --- |
| Root CID | `dca91c10b0ffe25943172d534044abcfde2bbe921b2a7b1e93cd27be5351bd86` |
| `graph/XPV-winui.xax` | SHA-256 `969aec3fa2e2a5440b679d1b78962fbc7c60353b36d68352588f97d04f196134` |
| `build/XPV-winui.exe` (not committed) | SHA-256 `f6423bfd4db9bd1cb6867d4363f0b173ca0153f3d2a2ef5c7bd1e0156fc778df` |

`MEASURED` 2026-12-25 on a quieter PC (CPU 5% to 33%, viewer included; mains power). Same method and photos as the initial baseline: medians of 6 rounds for XPV and 5 for the others. Photos and ImageGlass had each photo alone in its folder, because ImageGlass's memory and CPU time were much higher with other large photos beside it. The baseline's folder held all three photos, so its ImageGlass figures are probably too high.

| Photo | Viewer | Window, ms | Photo, ms (min to max) | CPU, ms | Private memory, MB | Peak, MB |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| 8.7 MP | XPV | 76 | 150 (139 to 164) | 336 | 63 | 79 |
| | Photos | 266 | 565 (544 to 727) | 1594 | 145 | 167 |
| | ImageGlass | 220 | 376 (363 to 564) | 547 | 251 | 264 |
| 49.5 MP | XPV | 77 | 149 (141 to 159) | 1016 | 68 | 202 |
| | Photos | 263 | 587 (553 to 1270) | 2516 | 309 | 311 |
| | ImageGlass | 215 | 372 (365 to 1516) | 1203 | 678 | 741 |
| 100.7 MP | XPV | 77 | 146 (136 to 163) | 1148 | 70 | 354 |
| | Photos | 282 | 621 (599 to 1565) | 2516 | 448 | 448 |
| | ImageGlass | 221 | 410 (377 to 2105) | 2078 | 1385 | 1396 |

"Photo" is the first picture. For XPV that is the 1/8-size preview, and the full picture follows after about 1.0 s at 100.7 MP. The other viewers may also show a preview first. Their slowest run was in each case the first one after the photo was copied to a new folder, which suggests a cache. That is one sample per photo.

XPV previous build against this one, screenshot method, medians of 4 rounds:

| Photo | First picture, ms | Final picture, ms |
| --- | ---: | ---: |
| 50.3 MP, original | 203 to 169 | 359 to 354 |
| 100.7 MP, re-saved | 262 to 149 | 1005 to 1005 |
| 476.1 MP, original | 255 to 142 | 3430 to 3434 |

| Status | Result |
| --- | --- |
| `EXECUTED` | An independent replay and build gave the same graph and executable. Both check programs exit 0. |
| `EXECUTED` | 40 closes on first sight and 30 closes from 0 to 1160 ms exited 0. |
| `EXECUTED` | Minimise, restore and close still animate. |
| `NOT RUN` | A cold start after a reboot, a second monitor, other display scaling, touch and pen. |

An empty WinUI 3 window from XAX showed its content at about 150 ms on a busy PC, so the 100 ms target looks out of reach for a cold start. The owner accepts 150 ms unless a resident process, now being prototyped outside the repository, proves worthwhile.

### Window icon and title bar theme

`transactions/xpv-winui-icon.batch` follows `xpv-winui-startup.batch` and gives the current `graph/XPV-winui.xax`. The window now shows XPV's icon instead of the generic one, and its title bar follows the Windows app theme.

| Item | Value |
| --- | --- |
| `graph/XPV-winui.xax` | SHA-256 `d2393f85ef653da23e744173885f493534a6f4d56585274134faef6170a284e6` |
| `build/XPV-winui.exe` (not committed) | SHA-256 `f0c4f036930499ec7864f5d7bc8b48ac4b8eb437bb8cae3a3193859a3d5694b2` |

| Status | Result |
| --- | --- |
| `EXECUTED` | An independent replay and build gave the same graph and executable. Both check programs exit 0. The icon and dark title bar were checked in a screenshot. |
| `EXECUTED` | F11 and Esc, 40 closes on first sight and 30 closes from 0 to 1160 ms exited 0. |
| `MEASURED` | First picture before and after, medians of 10 alternating runs at about 65% CPU load: 218 and 215 ms at 8.7 MP, 213 and 208 ms at 49.5 MP. Startup is not slower. |
| `NOT RUN` | A real theme or scale change, a second monitor, and a visual check of the taskbar and Alt+Tab icons. |

### Owner decisions, 2026-12-25

- A spare process that waits with a hidden window becomes part of the WinUI build. It is on by default if no UI bug is found, with an option to turn it off. There is no autostart.
- The change from preview to sharp picture must be almost impossible to notice.

### Ready spare, on by default

`transactions/xpv-winui-spare.batch` follows `xpv-winui-icon.batch` and gives the current `graph/XPV-winui.xax`. Behaviour, option, switches and cost are in `docs/xpv.md`, "Ready spare". No UI bug was found, so it is on by default, as the owner decided.

| Item | Value |
| --- | --- |
| `graph/XPV-winui.xax` | SHA-256 `a70e6944ff1d7939005431e386bcb3f272ffa4417310dee737531b8e69e6f23d` |
| `build/XPV-winui.exe` (not committed) | SHA-256 `62ef044398c95096a39293f57bfefe7cca01ff0c60b3d94a1446a483dc0913b5` |

Independent review:

| Status | Result |
| --- | --- |
| `EXECUTED` | A replay and build gave the same graph and executable. Both check programs exit 0. |
| `EXECUTED` | Cold and spare windows had the same state and pixels when opened, maximised, in fullscreen, after Esc, resized and with the menu open (one 49.5 MP photo). |
| `EXECUTED` | Unchecking the option ended the waiting spare and none followed the next close; checking it brought the spare back. `/?endspare` left no process. The registry writes of this review went to the session's private view of `HKCU`. |
| `EXECUTED` | 50 cycles, 30 of them closed at first sight: all served by the spare, all exit 0, one process afterwards, 38.8 to 39.4 MB private bytes and 621 handles. Three launches at once gave three windows and one spare after closing. A killed spare gave a cold start. A corrupt file showed the error dialog. |
| `MEASURED` | Picture on screen, cold and with the spare, medians of 7 runs at 29% CPU load: 147 and 50 ms at 8.7 MP, 152 and 73 ms at 49.5 MP, 153 and 96 ms at 100.7 MP. The slowest run with the spare took 109 ms. |
| `NOT RUN` | A real theme, scale or display change, sleep, sign-out or shutdown, a second monitor, pictures of Alt+Tab and Task View, an elevated process, a second user session and a screen reader. |

XAX observation: a function that takes the entry's heap-view pointer without its region makes `verify` and `resolve` exit 2 without a record. `edit` exits 0, which is by design. The graph here does not contain that form. [Reported as XAX issue 519](https://github.com/MrxSiN/XAX/issues/519)

## Move to XAX release 0060, 2026-12-25

XAX release 0060 is merged to `main`. The pin moved from `e1920f9b5898ff4da6e574c735a54e2585ae8ee9` (seed 0059) to that merge.

| Item | Value |
| --- | --- |
| XAX commit | `8960ccc8f9a7adab113817bbdb0a40e1407d5611`, equal to the remote `main` when checked |
| Release record | `compiler/bootstrap/RELEASES` lists 0060 and then 0060-2 as `validated`. The checked-in compiler is 0060-2. |
| `compiler/bootstrap/windows/xaxc-windows-x86_64.exe` | SHA-256 `e782bfcdf5ea6b1f7f0f63e993a25a103c1af69b77deae18c7f2c15cd8bd711a`, equal to the 0060-2 record |
| `graph/XPV.xax` (before: `graph/XPV-winui.xax`) | SHA-256 `a70e6944ff1d7939005431e386bcb3f272ffa4417310dee737531b8e69e6f23d`, unchanged |
| `build/XPV.exe` (before: `build/XPV-winui.exe`) | SHA-256 `62ef044398c95096a39293f57bfefe7cca01ff0c60b3d94a1446a483dc0913b5`, unchanged |

WinUI 3 is now the only UI, as the owner decided. The Win32 program and its graph are removed from the tree. The graph is still the second step of the build, because the WinUI transactions start from it, and `tests/xpv-checks.batch` uses it.

| Status | Result |
| --- | --- |
| `EXECUTED` | All 13 transactions replayed from the XAX base graph; each `edit` and `verify` exited 0. Every graph and both programs are byte-identical to the earlier ones. |
| `EXECUTED` | The decoder checks alone and with the four fixtures, the zoom checks and the preview decoder checks exit 0. |
| `EXECUTED` | The six `photo-*` graphs verify and build. The viewer checks and the worker are byte-identical to the recorded ones. The core, WIC, WIC file and viewer checks exit 0. |
| `EXECUTED` | `winui-start.xax` builds to the recorded `d28115c1…` and exits 74 in 15 of 15 launches. The stall seen once on 2026-12-24 did not return. |
| `EXECUTED` | XPV cold against the spare: same window state and pixels in six states. The option, `/?endspare`, 50 cycles with 30 closes on first sight, three launches at once, a killed spare and a corrupt file behave as before. |
| `MEASURED` | Picture on screen, cold and with the spare, medians of 7 runs at 22% CPU load: 142 and 46 ms at 8.7 MP, 142 and 70 ms at 49.5 MP, 141 and 84 ms at 100.7 MP. Slowest run with the spare: 88 ms. The earlier run of the same file at 29% load gave 147 and 50, 152 and 73, 153 and 96 ms, so the difference is the load on the PC. |
| `NOT RUN` | A replay of the PhotosX transactions, whose replay script is no longer in the repository. A new comparison with Photos and ImageGlass, because the program is the same file. |

Two XAX problems still occur with 0060-2 and were reproduced and reported. Neither blocks XPV, whose code avoids both.

- [Issue 519](https://github.com/MrxSiN/XAX/issues/519): the missing diagnostic described under "Ready spare".
- [Issue 520](https://github.com/MrxSiN/XAX/issues/520): functions with more than four machine parameters, or calls passing more than four values, run 1.7 to 3 times slower because everything stays on the stack.

## Cross-fade to the sharp picture, 2026-12-25

`transactions/xpv-winui-fade.batch` follows `xpv-winui-spare.batch` and gives the current `graph/XPV.xax`. The preview fades out over the sharp picture in 150 ms, and new detail after zooming fades in the same way. The preview now lines up with the sharp picture. [Behaviour and limits](xpv.md#cross-fade)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | SHA-256 `b848a3fb6cb0d807119cc0ea6fe6d1849661a651c037c78c2d54e36964e9c34f` |
| `build/XPV.exe` | 175,616 bytes, SHA-256 `ac5a07745bc20583474d4db8c116111f6c3c99cb8a41bdbae59f451fee893f8f` |

Independent review with the pinned compiler:

| Status | Result |
| --- | --- |
| `EXECUTED` | A replay and build gave the same graph, executable and provenance. The zoom and preview decoder checks exit 0. |
| `EXECUTED` | Largest change between two captured frames (300x300 area, mean per channel, 0 to 255), previous build and this one: 1.63 and 0.35 for the 100.7 MP photo, 0.66 and 0.16 for a 50.3 MP original. The fade took 12 to 17 visible steps over about 100 ms. Mean brightness before and after differs by at most 0.14. |
| `EXECUTED` | Cold and spare windows matched in six states, and the option and `/?endspare` work as before. 50 cycles with 30 closes on first sight, three launches at once, a killed spare and a corrupt file behave as before. |
| `EXECUTED` | 30 closes from 0 to 1305 ms on the 100.7 MP photo, cold and with the spare, all exit 0. |
| `MEASURED` | First picture, cold and with the spare, medians of 7 runs at 32% CPU load: 153 and 49 ms at 8.7 MP, 146 and 71 ms at 49.5 MP, 147 and 90 ms at 100.7 MP. Startup is not measurably slower. |
| `NOT RUN` | Windows' animation effects really turned off (a test build forced it), a second monitor, other display scaling, touch and pen. |

## Very large progressive JPEGs, 2026-12-25

`transactions/xpv-winui-eighth.batch` follows `xpv-winui-fade.batch` and gave the `graph/XPV.xax` below. When a progressive 4:2:0 JPEG is shown at 1/8 of its size or less, XPV makes the complete picture itself instead of waiting for the Windows codec. The pixels are the same. Every other file, and every file with an error in the data it reads, takes the Windows path as before. [Behaviour and limits](xpv.md#large-progressive-jpegs)

| Item | Value |
| --- | --- |
| XAX commit | `8960ccc8f9a7adab113817bbdb0a40e1407d5611`, equal to the remote `main` when checked |
| `graph/XPV.xax` | SHA-256 `5d38c477dcd3f5b5ff733401651410ee1f42ce2b81f0b4bcade04ace126d228b` |
| `build/XPV.exe` | 223,744 bytes, SHA-256 `e05b5297d1191a86a8a2723ef5d9b497e36f464e5add05f989c7c24c5fcb203e` |

| Status | Result |
| --- | --- |
| `EXECUTED` | A replay of all 15 transactions with the pinned compiler gave the same graph, executable and provenance. The decoder checks alone and with the four fixtures, the zoom checks, the preview decoder checks and the new `tests/xpv-jpeg-eighth-checks.batch` exit 0. |
| `EXECUTED` | All 27 qualifying photos of 452 show the same pixels as the previous build. So do 21 made-up edge cases. |
| `MEASURED` | 476 MP: sharp picture after 0.67 to 0.74 s instead of 3.97 to 4.28 s, peak commit 302 MB instead of 1,429 MB. The first picture is not measurably slower. |
| `EXECUTED` | Cold and spare windows matched in six states, and the option and `/?endspare` work as before. 50 cycles with 30 closes on first sight, three launches at once, a killed spare and a corrupt file behave as before. The fade at 476 MP has the same small steps as before. |
| `NOT RUN` | A second monitor, other display scaling, touch and pen, an uncached file. |

Photos shown between 1/8 and 1/4 of their size follow in the next section.

## Progressive JPEGs at 1/4, 2026-12-25

`transactions/xpv-winui-quarter.batch` follows `xpv-winui-eighth.batch` and gives the current `graph/XPV.xax`. The same decoder now also makes the 1/4 picture, for progressive 4:2:0 JPEGs shown between 1/8 and 1/4 of their size. The pixels are the same as Windows'. [Behaviour and limits](xpv.md#large-progressive-jpegs), [evidence](xpv.md#evidence-2026-12-25-progressive-jpegs-at-14)

| Item | Value |
| --- | --- |
| XAX commit | `8960ccc8f9a7adab113817bbdb0a40e1407d5611`, equal to the remote `main` when checked |
| `graph/XPV.xax` | SHA-256 `6c05cd713ec979434f0253aa551cce8509d515bb9db461e0260092c7fafb18f1` |
| `build/XPV.exe` | 246,272 bytes, SHA-256 `1fe0e2cd6b45bb22a80786b8079b755e70f10a95641f1a2235967a2e97bb16b9` |

| Status | Result |
| --- | --- |
| `EXECUTED` | A replay of all 16 transactions with the pinned compiler gave this graph and executable. All four check programs exit 0. |
| `EXECUTED` | All 184 qualifying photos of 452 (22 to 226 MP) were compared on screen with the previous build. 182 matched in every pixel the first time. Two differed in about 7,000 colour values once and then matched in four of four repeats each. The captures read the screen, so another window on top is the likely cause, but no image of the difference was kept. |
| `MEASURED` | 184 photos of 22 to 226 MP: the sharp picture is complete 32% sooner, with 27% less CPU time and 31% less memory (medians). The first picture is not measurably slower. |
| `MEASURED` | A qualifying photo that is damaged can take up to 0.67 s longer than before. |
| `NOT RUN` | A second monitor, other display scaling, touch and pen, an uncached file. |

Not covered: photos shown at more than 1/4 of their size still wait for the Windows codec. At 1/2 an earlier test showed no gain. Decoding luma and chroma on two threads could save more time at 1/4, by estimate 0.06 s at 50 MP and 0.17 s at 100 MP, for the same CPU time.

A check program with much data in one function makes the compiler's `edit` very slow (over 100 s at 3.5 MB). The checks therefore keep each image once and build the cases from pieces.

## Move to XAX release 0061, 2026-12-25

The pin moved from `8960ccc8f9a7adab113817bbdb0a40e1407d5611` (seed 0060-2). The graph is unchanged; only the executable and its provenance differ. The one compiler change that reaches XPV starts short innermost loops at a fixed place in a cache line (ADR-527), which adds padding.

| Item | Value |
| --- | --- |
| XAX commit | `8c1773c3a58044fc9983ddf8b97d9d372159f319`, equal to the remote `main` when checked |
| `compiler/bootstrap/windows/xaxc-windows-x86_64.exe` | SHA-256 `8490916f28f526d188f2522910b7e530b615cb48d11d51384fe5c3534f70baed`, equal to the 0061 record in `compiler/bootstrap/RELEASES` |
| `graph/XPV.xax` | SHA-256 `6c05cd713ec979434f0253aa551cce8509d515bb9db461e0260092c7fafb18f1`, as before |
| `build/XPV.exe` | 250,368 bytes, SHA-256 `882d24e1ceeeae181ee29301aa643252a28043fe8251a190b99f1d7bd69c52ed`; before 246,272 bytes |
| `build/XPV.provenance` | SHA-256 `d427f390d1fdf38caab21131ece1973580c1f513e4b8d5e0736b5f747a4cc3c1` |

| Status | Result |
| --- | --- |
| `EXECUTED` | All 16 transactions give byte-identical graphs. Two builds in different folders gave the same executable. All four check programs exit 0. |
| `EXECUTED` | 77 photos on screen against the previous build: 76 match in every pixel. One differed by 1 of 255 in 12,135 colour values once and then matched in six of six repeats; the cause was not found. |
| `EXECUTED` | A window from the spare matches a cold one in all six states tested. 50 cycles, three photos at once, a killed spare, 60 closes at 0 to 1305 ms and the corrupt-file dialog behave as before. |
| `EXECUTED` | Fit, fullscreen, resize and zoom match. For one large photo up to 139 values differ by 1 after resizing and zooming; two runs of the previous build differ in the same way. |
| `MEASURED` | Speed, CPU time and memory are the same. First picture, medians of 8 for a small, medium and large photo: 137, 145 and 145 ms without the spare (before 134, 144, 145), 49, 68 and 86 ms with it (before 50, 68, 86). Whichever build ran second was about 10% faster to the last change, in both orders. |
| `MEASURED` | The largest step of the fade is 0.16 with both builds. In two of four cold starts the sharp picture came in one step, also with both. |
| `EXECUTED` | Issues 519 and 520 still occur. A function with five machine parameters took 1.8 times as long as one with four. |
| `NOT RUN` | A second monitor, other display scaling, touch and pen, an uncached file. |

## More image formats, 2026-12-25

`transactions/xpv-winui-formats.batch` decodes QOI in XAX and chooses the largest image of an icon or cursor file. [Design](xpv.md#formats), [evidence](xpv.md#evidence-2026-12-25-formats), [which formats open and meet the time target](formats.md#support-and-speed). Built with [XAX release 0061](#move-to-xax-release-0061-2026-12-25), which was still the remote `main` when checked.

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 738,063 bytes, root `3d553ae40b5fa5c65666e2302359ce6fbf2ab890d47a59e7a3c06647ff5d7f3d`, SHA-256 `c19958186e432cfd13fa519d87f42a13cd283387fb4349b88487404ef415d15a` |
| `build/XPV.exe` | 259,072 bytes, SHA-256 `9f5fd37eb60b4eb59d1000515d70c55aa21ec49b588a43ac182c6a0bf4b21b82`; before 250,368 bytes |
| `build/XPV.provenance` | SHA-256 `26ba6c8f3e46ea43ce7a66d430dc3c0d5028d28db479b3475b5bebae63dd0c9f` |

The other check programs changed only in their root and in the number of the function they replace.

## Fullscreen fixes, 2026-12-25

`transactions/xpv-winui-fullscreen.batch` moves the window placement into its own function, which leaving fullscreen also calls, and makes `F11`, `Alt+Enter` and `Esc` ignore key repeats. [Evidence](xpv.md#evidence-2026-12-25-fullscreen)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 739,516 bytes, root `16215684c99cce4382d4531b2e009c2fd0502365e073eae71291d9a909f4221f`, SHA-256 `fa127556993f8efd66bf2283f9b6a4dbc68da17a8a32354a7e3f38d809431246` |
| `build/XPV.exe` | 259,584 bytes, SHA-256 `8f379e284fd5b10a9de5e86705a533bc3f1d5de366a20143f864b48e62c550ad` |
| `build/XPV.provenance` | SHA-256 `f749e204e83ef3e79ec8250fac374dac9f5c9b1dacaab502c2004f2077e0484c` |

## TGA, PCX, PNM, DDS, Apple icons and camera raw, 2026-12-25

`transactions/xpv-winui-more-formats.batch` replaces `native_stream` with one that also decodes these formats, or picks the PNG or JPEG inside the file. [Design](xpv.md#formats), [evidence](xpv.md#evidence-2026-12-25-more-formats), [table](formats.md#support-and-speed)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 969,779 bytes, root `999a9fe704079dd578df6bf9057bc85dc4d9d5940695ebc5b1d7fa8e683f7de5`, SHA-256 `1d798b4d249f10936ad63a814a261c74c6c10feaf44483ecec2838b271bc8e0a` |
| `build/XPV.exe` | 357,376 bytes, SHA-256 `128f67c570b37961a8c9bd7f34f36f01a7953bc74575df5eb578c090df41f130` |
| `build/XPV.provenance` | SHA-256 `24ef7ac1ca36434d661af9752bada497698b1f60c0e62181096546c340e721b5` |

## JPEG 2000 and threads, 2026-12-25

`transactions/xpv-winui-jpeg2000.batch` replaces `native_stream` with one that also decodes JPEG 2000 and spreads the decoders over threads. [Design](xpv.md#formats), [evidence](xpv.md#evidence-2026-12-25-jpeg-2000-and-threads), [table](formats.md#support-and-speed)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 1,253,567 bytes, root `0869ab2c1d4d9bdbfeace008288c8e54a6255385638445617bc9b5fa28142964`, SHA-256 `2a823c02cb481db90db53d91816c72bdc9019b838ba9fd11f5d2f6a3f366df9d` |
| `build/XPV.exe` | 435,200 bytes, SHA-256 `e962105dbdcf68772da586b9fe8ac2d45614a54ce9941e2d150f8c5a32e60373` |
| `build/XPV.provenance` | SHA-256 `1aa2986be23beb807433c8142ea0b6c3501abe6a8978ad7bc5cc74cd06850ed9` |

## Touch, pen and screen readers, 2026-12-25

`transactions/xpv-winui-touch.batch` adds dragging and pinching with a finger or pen and names the photo for screen readers. [Design](xpv.md#zoom-and-pan), [evidence](xpv.md#evidence-2026-12-25-touch-pen-screen-readers-and-items-not-run-before)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 1,270,883 bytes, root `a3176e69b16a5a0333b7d0318ab51ee90d0adbe7913ea6a2871496a6bbc99abe`, SHA-256 `a04c31f629f615d32bab3b5563b080c25ffd1fe0858dd4719692ccc386650025` |
| `build/XPV.exe` | 438,784 bytes, SHA-256 `36fb6238fb0950055378059ccb61b5d3a9f93cd5d8678c45665dbdf8bc83c517` |
| `build/XPV.provenance` | SHA-256 `7b1aecfaedac30657f5d9cda1cba4686e6939948f174a271676a0eac030241ef` |

`transactions/xpv-winui-tiff-gif.batch` adds XPV's own decoders for common TIFF files and GIF. [Design](xpv.md#formats), [evidence](xpv.md#evidence-2026-12-25-tiff-and-gif)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 1,403,677 bytes, root `7a396934a593cb285b943809fe5b2ffd9875774114d2346d5ba61ec9965768a9`, SHA-256 `a9531b7604a35529a56a40b906d38e3bd72c0d6b5c5570168886149971e473c9` |
| `build/XPV.exe` | 578,048 bytes, SHA-256 `80efd97605331115da17c33d1ff3c5d8f420474894733468dec32c89ee84833c` |
| `build/XPV.provenance` | SHA-256 `bc526b549c05884419e976bef24714ac2e332a386ae5428ef75a96a56ee257bf` |

`transactions/xpv-winui-png.batch` adds XPV's own decoder for large PNG files. [Design](xpv.md#formats), [evidence](xpv.md#evidence-2026-12-25-png)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 1,518,429 bytes, root `95b33e87b52b8764f9166d22bc671dcc5330ee526e822d50fa68e39fc963d362`, SHA-256 `7bb161d7d47665dde7cf73ce1ec9e829f044662f117f2f89a98249a4adc26887` |
| `build/XPV.exe` | 657,408 bytes, SHA-256 `a2bd83829f88a89143f867cd210dd2ac7e4a0e0c069646c48f6ed33230f626f2` |
| `build/XPV.provenance` | SHA-256 `f13dcb11478574e3a3719ba0862524a4fdc13a52ae7064b46ad6782142e632f1` |

`transactions/xpv-winui-jpeg-threads.batch` spreads the decoder for large progressive JPEGs over three threads. [Design](xpv.md#large-progressive-jpegs), [evidence](xpv.md#evidence-2026-12-25-large-progressive-jpegs-on-three-threads)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 1,537,830 bytes, root `5387d75608b9f1ac211ff4a4aa64c13d29239d5d3fc89c236a12793090dc3d78`, SHA-256 `0ad194b3e41474add541aa377d5946ecd138d29bb1364abab803a5629690be9d` |
| `build/XPV.exe` | 662,016 bytes, SHA-256 `22888464646d9015982d119b6ecd790e85be0f3882b8ea62cdf24ff6157ee7bc` |
| `build/XPV.provenance` | SHA-256 `72199542f202e20912d56df2952be7cd213375ef733228aae546ae6b548be986` |

## Browsing, dock and commands, 2026-12-25

`transactions/xpv-winui-browse.batch` lists the folder and shows the next and previous photo. [Design](xpv.md#browsing-the-folder), [evidence](xpv.md#evidence-2026-12-25-browsing-dock-and-commands)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 1,592,479 bytes, root `d871f238c8111341b98a6fef21f63b8b77238bbde8db84e3a8b36305de261bd9`, SHA-256 `51c5ae262a82afc42518b46d3ed692a5d840006ffd0ae5cbba4a2c3a36fcea77` |
| `build/XPV.exe` | 676,352 bytes, SHA-256 `53a966362eac85560bf20bd0d99bb9fed9e10b49a416a4e60b4e4fecfa612bdb` |
| `build/XPV.provenance` | SHA-256 `0a47a0a18ae9adf4a5d9aaa34beb3a96e94856ae4bdcb49aa20a1351ac91d7df` |

`transactions/xpv-winui-dock.batch` adds the dock at the bottom of the photo. [Design](xpv.md#dock-menu-and-commands), [evidence](xpv.md#evidence-2026-12-25-browsing-dock-and-commands)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 1,716,570 bytes, root `98e4b1f1ab3a2f8e041f783255c91b51f42f82b060e12ca574b75ac22891feb6`, SHA-256 `174fed673915a4533a88d2ea3bd4ee4e8c5da2c48090ecfe6037d7ff8557e9ba` |
| `build/XPV.exe` | 694,784 bytes, SHA-256 `c20f5f3310a8b39a25efd9e54848262bdbdfac224be2c565d0bbff539deb3fa6` |
| `build/XPV.provenance` | SHA-256 `0d78069e861a509174abc82e3f6842cec5ce57545c6a3dc2258b0dbfd7f8bdb9` |

`transactions/xpv-winui-commands.batch` adds the menu, delete with undo, slideshow and the other commands. [Design](xpv.md#dock-menu-and-commands), [evidence](xpv.md#evidence-2026-12-25-browsing-dock-and-commands)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 1,813,826 bytes, root `36600bf56f482c7f6cc29e060489cd7e685273e95caa9a7aca4262af8ea14c80`, SHA-256 `9d5f0066e79723be786e5005dc77d0ed86afe0e818914c7a66929427935460ff` |
| `build/XPV.exe` | 710,144 bytes, SHA-256 `27bcfba2f32c8fb6f3da96c34487118090c02e101a5e6d75a6d548c01da9e825` |
| `build/XPV.provenance` | SHA-256 `66b866e3c98b7a3a95ad06e6028947f71223ff7a9ec0a47bb98adb63d3d238d0` |

`transactions/xpv-winui-rotate.batch` turns the photo on screen, saves a copy, and fixes a crash when closing while the dock is made. [Design](xpv.md#dock-menu-and-commands), [evidence](xpv.md#evidence-2026-12-25-rotation-and-saving-a-copy)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 1,836,148 bytes, root `cd4edac5695089c99e1380673edc868ea270bba620b6a3da6415cd8483728b64`, SHA-256 `78125d1de328d3c42bcdd32aca69183a7ff702b3ad454fa78d95c5b29439eb92` |
| `build/XPV.exe` | 714,752 bytes, SHA-256 `acecf731bd6b30a7fdf5efcd2c750fc714f0ec1b8be2573d862fe3970db6f586` |
| `build/XPV.provenance` | SHA-256 `453e42884f4063221783b7ad65616d6381257d04d4044f31a19e11b525695878` |

`transactions/xpv-winui-filmstrip.batch` adds the filmstrip and `transactions/xpv-winui-details.batch` the details card, rename, copying the picture and the lock screen. [Filmstrip](xpv.md#filmstrip), [commands](xpv.md#dock-menu-and-commands), [evidence](xpv.md#evidence-2026-12-25-filmstrip-details-rename-copy-and-lock-screen)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 1,990,078 bytes, root `e9b0186c6605fbed7dfb841dc807d9b06d2e8efb3f64966d90abf9bc3f6863a6`, SHA-256 `d5e7faa844369d0b067345db93c8b70c6cdf121c134e2c086d0160d6f7dcaed2` |
| `build/XPV.exe` | 756,224 bytes, SHA-256 `56bbe5bbfb221fc5d88941e6396ca1e432d9354d488bb5f4abcec2bc81fc147e` |
| `build/XPV.provenance` | SHA-256 `0e52fd2862531b6ede23598e4b640f8d5e3c57dd978fbea2bddd9624ebc519c9` |

`transactions/xpv-winui-share.batch` adds sharing and keeps a waiting spare from taking the keyboard focus. [Design](xpv.md#dock-menu-and-commands), [evidence](xpv.md#evidence-2026-12-25-sharing-and-keyboard-focus)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 2,020,217 bytes, root `b1ce32382e55c61a14eb7875fa279cf2b1a6dc2871210a3dbc6a84f2b76061f1`, SHA-256 `81ae52aa79d3e7205419c38ed1b08f7bc52762ac71da4ed5c43a39c7050a2591` |
| `build/XPV.exe` | 761,856 bytes, SHA-256 `176ec198da5b50d47f9b6ba7bb5e23e31d1e26ac8302c0fd4fa68f9bfd52f991` |
| `build/XPV.provenance` | SHA-256 `15af729546b5600c8bda81f0899dd3b121411f57026d17663fcd625e5ae10e6c` |

`transactions/xpv-winui-raster.batch` adds PSD, Radiance HDR, PFM, SGI, Sun raster, Amiga IFF, WBMP and XBM. [Design](xpv.md#formats), [evidence](xpv.md#evidence-2026-12-25-eight-more-formats)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 2,142,765 bytes, root `68c18c26d711f49d5fadc3e72eb633cc6c8efca3eeb7557afd56a5f1ab8c6e93`, SHA-256 `e8d304341056286d5c3449847ae410474d6eb8b3931627cb7bc6c8bb69c918b8` |
| `build/XPV.exe` | 838,656 bytes, SHA-256 `3dd4de0496c02081509960f74bcc58b1c8cd643bdd1c183bfaccf6a6ea043ea3` |
| `build/XPV.provenance` | SHA-256 `0c521b753f960369b8ca51ab51b421f3675413f1632c0f8511562de124a2b55a` |

`transactions/xpv-winui-swift.batch` keeps up with a held arrow key, enlarges the photo shown in the filmstrip and adds motion. [Design](xpv.md#filmstrip), [evidence](xpv.md#evidence-2026-12-26-fast-browsing-filmstrip-and-motion)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 2,296,351 bytes, root `114aeb1ed885a96ac37f448e2de4ca1845a6bce25826d25545c3d28476484689`, SHA-256 `b2d2751d6c7b0b800a0462e2a4fe21f2ee5b3347a18706aa787405d1b7ac79cb` |
| `build/XPV.exe` | 905,728 bytes, SHA-256 `d1bff92e93c038be292c30b85cc2d4e7a5612129243b8faee903fe1d45659acb` |
| `build/XPV.provenance` | SHA-256 `2ab3a4a75572251c6f6f86a684a38949f79ad7359d77d314bd308977d97bd673` |

`transactions/xpv-winui-animation.batch` plays animated GIF, PNG and WebP files and fixes a crash when closing right after opening. [Design](xpv.md#animation), [evidence](xpv.md#evidence-2026-12-26-animation)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 2,373,467 bytes, root `1120f2a79654c1e5fa687145005a7e495ddba054ead7334e3fe290177d3e17e3`, SHA-256 `2bd2a88ff05c67d9f05fd91cb9838b5317b25bba61413bb37f3585e709d28082` |
| `build/XPV.exe` | 960,512 bytes, SHA-256 `58c8b57dcb97323e938d3ce0bdc31cc939f9889a256cffe2da77843b9ee4d782` |
| `build/XPV.provenance` | SHA-256 `8f440795176a85bc0128767bf07b5d9d86e1aa3e894c1da20f93f63a5a62abda` |

`transactions/xpv-winui-sharp.batch` shows photos at full screen resolution while an arrow key is held and makes the current thumbnail twice as large as the others. [Design](xpv.md#sharp-pictures-while-browsing), [evidence](xpv.md#evidence-2026-12-26-sharp-pictures-while-browsing)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 2,393,172 bytes, root `7dc056f0b4fa0f8d5654c2366027edf67331508b98b4e9f3aa1df7697e416826`, SHA-256 `6d7ac98ea659a9c1edeea18f4d442d342010660c2a121c43ffb2ef04008274c0` |
| `build/XPV.exe` | 967,168 bytes, SHA-256 `0100603d164a86c7f9a2fa75be999fc25b44077a9eaacc317f84ae84ab8d40e9` |
| `build/XPV.provenance` | SHA-256 `11d7372312a8b8926bd6a4221b1eea06582b7f47c581124d602bb574f26ee942` |

`transactions/xpv-winui-bigtiff.batch` opens BigTIFF files. [Design](xpv.md#formats), [evidence](xpv.md#evidence-2026-12-26-bigtiff)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 2,416,213 bytes, root `2ba1fbac1f6a4b97ce61189bc03e73dfe351ce421810776b740d2d396c8202c1`, SHA-256 `d562d2faf98f5ef4a816827057467d1fa12ab37b1d67efaa2113ce31c3831756` |
| `build/XPV.exe` | 1,004,032 bytes, SHA-256 `b0eaa412090cc14c13f77fad15536468963e1a65a87dc925317f2cbc20dd07fa` |
| `build/XPV.provenance` | SHA-256 `12b281f135d7f9a9e72c937edefba500a5eb120985e8254e538e691b7f35909d` |

`transactions/xpv-winui-hold.batch` takes the number of photos decoded ahead from the machine and keeps the filmstrip filled while an arrow key is held. [Design](xpv.md#sharp-pictures-while-browsing), [evidence](xpv.md#evidence-2026-12-26-holding-an-arrow-key)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 2,418,698 bytes, root `48bb4577eefb58a1eb40d4099a38294d5a530c4d116508b1a4bfd5a3f841d29d`, SHA-256 `09036b7d1e825898edc59dc712dc0ab6f490f6d2edf5e6fb3957d646064a573e` |
| `build/XPV.exe` | 1,005,568 bytes, SHA-256 `4784b1dc7462a683f1c1c80b2411cf4cf23892083ac120fc24c0b7edc20641e8` |
| `build/XPV.provenance` | SHA-256 `5890a3020301574fddfe297c095013b1efc036e55fbcd908ce2212386e33ed8f` |

`transactions/xpv-winui-half.batch` opens large progressive JPEGs that are shown at half size faster. [Design](xpv.md#large-progressive-jpegs), [evidence](xpv.md#evidence-2026-12-26-jpegs-at-half-size)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 2,489,799 bytes, root `5a2c64f41aa0ea4fb59cb1085c04e7a34aef042182ba758f7dbffbe3950f0bcb`, SHA-256 `cc94247ad85583564777ea6e631b2453f8a5801e15b395c74725091136e8c03f` |
| `build/XPV.exe` | 1,025,024 bytes, SHA-256 `2981f69ac4c08d70c0e6a81a88284b505cc9d783e0c542a5cf4fcd15749b22a6` |
| `build/XPV.provenance` | SHA-256 `919aa41fd770b3e442226ead33dda800f6faf6a5685cbeefc33615a72c043f61` |

`transactions/xpv-winui-exr.batch` opens OpenEXR files. [Design](xpv.md#formats), [evidence](xpv.md#evidence-2026-12-26-openexr)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 2,619,142 bytes, root `3e5c9a89464b51becd5da505058c52b94c99ed86f39fb6fe09ea06d92afd74ba`, SHA-256 `ab9617c132e00dd843c27eef73fda75f8e0456bcf134e3bb61c01dbb3559dcdf` |
| `build/XPV.exe` | 1,161,728 bytes, SHA-256 `adbb6dfe4b2af6a2de3732f9eb2c316e1919b4b6508d2e63d722d013c5ce32d0` |
| `build/XPV.provenance` | SHA-256 `e2100af115c8bfafbf41e5f7c63b1a73f0f87836bf973e21da7373a8d3e78bc3` |

`transactions/xpv-winui-heic.batch` opens HEIC photos with XPV's own decoder and makes the shown size of every format that XPV decodes itself. [Design](xpv.md#formats), [evidence](xpv.md#evidence-2026-12-26-heic)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 3,148,901 bytes, root `ddda75a8d950f7694e0b3e6e02df1142fd17cd7e136e522a9121cf386c36ac4d`, SHA-256 `866cf26c2049b5e85c544f9d097d5100101670ee695e7ff08186302907ca0568` |
| `build/XPV.exe` | 1,475,584 bytes, SHA-256 `38f82592a14ff1a1b04f8389be272baad2f5a6e1569665656a154e615850aa61` |
| `build/XPV.provenance` | SHA-256 `5734245657e9fba15516a290b16b758fd0bebd3b8edaf2c09f685b709243c94b` |

`transactions/xpv-winui-ready.batch` shows pictures about 20 ms sooner from the spare: its window has been drawn once, unseen, in the size of the last photo. [Design](xpv.md#ready-spare), [evidence](xpv.md#evidence-2026-12-26-spare-that-has-drawn-once)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 3,154,989 bytes, root `2e85c6878c8fd41a6e70ac247a20b04c8d31ceec632498bc2d373d40ba1cbbc9`, SHA-256 `1b9cfd5aa11dce8466d0ac68ce5f5e8a731ddf8f4207ca0ea9bf726752fad684` |
| `build/XPV.exe` | 1,477,120 bytes, SHA-256 `0369f5122aab6ca63785c99af936a79a01b9df0499e466ae4f0fb2097bf94f99` |
| `build/XPV.provenance` | SHA-256 `3dd501682d9d74f67e3d03675d4116691d0625da48ec0bf97587475a162a00c5` |

`transactions/xpv-winui-few.batch` makes PNG, TIFF and OpenEXR faster and lets the window start while a decoder works. [Design](xpv.md#formats), [evidence](xpv.md#evidence-2026-12-26-faster-png-tiff-and-openexr)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 3,180,785 bytes, root `5475d1f4fbbf0f58432af6f378adfab4c9937f4c6a1c615e75d1e36fc4becc28`, SHA-256 `550628bad75724c294327375703b01de4d1c3745f90e34b1c735b32a6928c0cb` |
| `build/XPV.exe` | 1,218,560 bytes, SHA-256 `178de45a5043e64a9a8ba091278e87ad0ca6e9e911ce75db717842cf81af6eee` |
| `build/XPV.provenance` | SHA-256 `f4fc36ffc8c7334d4952ffc9cb830b859a231cc0b48bcdeef2dc5b802d4eb340` |

`transactions/xpv-winui-webp.batch` adds a decoder for lossy WebP and makes JPEG 2000, PCX, HDR, IFF, WBMP and XBM faster. [Design](xpv.md#formats), [evidence](xpv.md#evidence-2026-12-26-webp-jpeg-2000-and-row-formats)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 3,508,304 bytes, root `5a6fee4adc81624c55c8684396ecfdeca8f8c79dace376e3b5174424815ea5ad`, SHA-256 `db659333c8980319c1d1b636b3b383370276422e21a3ab408e7ee27f4a8e0bd6` |
| `build/XPV.exe` | 1,329,152 bytes, SHA-256 `62ef73215ac479f9bce5bbe8d04c91099eb5130c14af7e662edb256c7720bec0` |
| `build/XPV.provenance` | SHA-256 `03946e7bd33db5aeda2880eed952040a417237efa38f929e278aea62f906ff4b` |

`transactions/xpv-winui-scroll.batch` keeps photos moving while an arrow key is held or tapped fast. [Design](xpv.md#sharp-pictures-while-browsing), [evidence](xpv.md#evidence-2026-12-26-settings-menu-photo-bar-and-fast-scrolling)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 3,513,891 bytes, root `0a4ecfa9b26cdd2e72d39cc796c19b41a82f58bb6e2db67340aa659c0bb64b8c`, SHA-256 `7928a4dd1c18672bfd3a5afa815e4d1489e43e68d6c2bd3da6f326734406e34c` |
| `build/XPV.exe` | 1,330,688 bytes, SHA-256 `00a1632ab830bea8d3431a2e8e8b987b19f2aa58c82362d83625aee53f410ed9` |
| `build/XPV.provenance` | SHA-256 `36dd9bec059815f9f7e283f85f43923b6086f329b042fb202e24208c24eb8fd8` |

`transactions/xpv-winui-settings.batch` adds the settings page, the new right-click menu, the zoom slider, the photo facts and the title bar icon. [Design](xpv.md#settings-page), [evidence](xpv.md#evidence-2026-12-26-settings-menu-photo-bar-and-fast-scrolling)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 3,914,738 bytes, root `5274c1091d8bb87286918e9a68f55f14b2eface2fecaafaa4ffbe87e0a27f1c5`, SHA-256 `422ddeb95b5dfd96cf767151458337a53659def7772a79747c62919a9e4f367b` |
| `build/XPV.exe` | 1,402,880 bytes, SHA-256 `e18b933b1c76bb732428b401388e916b8d8a20d7ab61bd0c9049cd9818502d4b` |
| `build/XPV.provenance` | SHA-256 `1da1914aa74addb11a819047f2ce568cf77fc919ce9a519b479edd230eb70834` |

`transactions/xpv-winui-lossless.batch` opens lossless and transparent WebP files with XPV's own decoder and makes PCX and QOI faster. [Design](xpv.md#formats), [evidence](xpv.md#evidence-2026-12-26-colour-lossless-webp-jpeg-xl-and-opening-times)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 4,109,553 bytes, root `bcacf4fc2df5c4dc9b057cb403a2afbf73ca5d668b06c46bf62c7d642cd5d967`, SHA-256 `c2b0d16a3631f0f3603eebd53f5e2d4bfd1aa6dc0a5cf9ede49629b87488b072` |
| `build/XPV.exe` | 1,469,952 bytes, SHA-256 `cb2bbbbb874a130ded592ddabb836be31b495427e624ae990aed8ff14bb39855` |
| `build/XPV.provenance` | SHA-256 `6267006702ab498d6974c4c7614e59fb9cec108a74acb1dd93d14270c436f7b5` |

`transactions/xpv-winui-colour.batch` converts photos to the colours of the screen, fits bright ones to it, and makes the dock, menu and settings follow the Windows theme and accent colour. The switch **Keep XPV ready** is now called **Preload XPV**. [Design](xpv.md#colour), [evidence](xpv.md#evidence-2026-12-26-colour-lossless-webp-jpeg-xl-and-opening-times)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 4,443,325 bytes, root `e69ed978d45641f24840da31862ac8335e69ffc523e172dd99ed7e9a601d6002`, SHA-256 `09c5a6f741115b2e8a6e21633af57b80853e9d75a870a69f45141ab9d31951a3` |
| `build/XPV.exe` | 1,625,600 bytes, SHA-256 `c249d0739a4156b48af6359cecba5036820c9a1919b218dd5e1ce755166f54e7` |
| `build/XPV.provenance` | SHA-256 `bc297142f460a7a4994be00596419e22c930080c851c1914c17bb519496b32f6` |

`transactions/xpv-winui-jxl.batch` opens JPEG XL files with XPV's own decoder. [Design](xpv.md#jpeg-xl), [evidence](xpv.md#evidence-2026-12-26-colour-lossless-webp-jpeg-xl-and-opening-times)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 6,010,360 bytes, root `a164a09f02d2a2fdc39078a44354dfaac306530c27a14da6a72e05ea487f3fd4`, SHA-256 `d3cec6cd1ece2c540806d7eb35a00672e10ad3e569aacbf841c2002aac660a9c` |
| `build/XPV.exe` | 1,954,304 bytes, SHA-256 `80ca1e676e0d36e34d95b864a16675f29de6599a921581dca99fced4339c8bf4` |
| `build/XPV.provenance` | SHA-256 `2ea58b241a87f285b7745817117fe7c1fad3ddec345833df0bac225338331034` |

`transactions/xpv-winui-gallery.batch` adds the gallery and makes small pictures without waiting for Windows. [Design](xpv.md#gallery), [evidence](xpv.md#evidence-2026-12-26-gallery-10-bit-heic-and-changes-of-theme)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 6,115,649 bytes, root `c5e924f2a97cc7a58574a9510aa72c37904d9ee6b638ad7a10a9e3606fbb32f7`, SHA-256 `ba7ec5f6b6a253746ee43f63857be119aada8ab36421b12512a70d8fef152417` |
| `build/XPV.exe` | 1,976,832 bytes, SHA-256 `9ae9c990fcaf934aedf32424d58c112b4fda350e28b603b2d9fe8697a967d4fd` |
| `build/XPV.provenance` | SHA-256 `b595744c9112f3ec8f1dad0ab94a245588d0b7a1402c2d9420d1236aa6b45f16` |

`transactions/xpv-winui-heif.batch` shows HEIC and AVIF files that Windows' codec opens in their right colours, among them 10-bit, PQ and HLG ones. [Design](xpv.md#colour), [evidence](xpv.md#evidence-2026-12-26-gallery-10-bit-heic-and-changes-of-theme)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 6,128,701 bytes, root `e90878092c31c2449efe8660ed3999d778e5a1800695a78557a6753d2e84ce60`, SHA-256 `42caa894007daa371582e0a7215544a2d76fbb1e466d0888c3876af7ac1bddd6` |
| `build/XPV.exe` | 1,983,488 bytes, SHA-256 `6c6ff87a64c25ba24f03edace909d1b6157ffb7d65a98a659b7f6df73f8add8c` |
| `build/XPV.provenance` | SHA-256 `130030f08cf8d2630d59236e1fd091194d74909558cdc3d04cbcbc34ba04ec0c` |

`transactions/xpv-winui-library.batch` keeps the gallery filled while it scrolls fast, and adds gallery folders, the order of the photo bar, editing and copying of photo details, and a map. [Design](xpv.md#details-and-places), [evidence](xpv.md#evidence-2026-12-26-smooth-gallery-gallery-folders-photo-bar-details-and-map)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 6,520,078 bytes, root `8d0b471f7a5cd11c8ef378cd9de4cab3169dbd9a0acd17d3ec2dca3f03147dd7`, SHA-256 `8688d69daa4cd176fd84c06d7c09e0dcdc945b4d69b64d8c696265053b78bea9` |
| `build/XPV.exe` | 2,084,864 bytes, SHA-256 `62d3ae246f49be19b6af0b314f9eaeee4a88e53afc35466e462651cffb39015e` |
| `build/XPV.provenance` | SHA-256 `6ddf842a196866f90e662ff7e131ddf7adc32bdf8e174210c4771731835967fd` |

`transactions/xpv-winui-place.batch` opens a photo's place on Google Maps and names XPV to OpenStreetMap. [Design](xpv.md#details-and-places), [evidence](xpv.md#evidence-2026-12-26-smooth-gallery-gallery-folders-photo-bar-details-and-map)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 6,518,141 bytes, root `1013124b3c52114f3b775c4a16a0f1996c91117931c224536fdb4434632696b8`, SHA-256 `aa778e244c337fb7bb87019dea6a696cba8f2834d765d23474fe52254159c146` |
| `build/XPV.exe` | 2,084,352 bytes, SHA-256 `4781ead4623aa203f3a0cdcd08467c80d79a735eb485805483f0b70121983b0a` |
| `build/XPV.provenance` | SHA-256 `54666b14509f70b8a6f896d66708d791b38ee486a4cc4450a78502b8d50a95e3` |

`transactions/xpv-winui-copy.batch` makes the small map follow the theme and lets each photo detail be copied alone. [Design](xpv.md#details-and-places), [evidence](xpv.md#evidence-2026-12-26-dark-map-and-copying-one-detail)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 6,566,224 bytes, root `9f3e2cb19a2602912807a7c6427093ca1144a897da5e1fac6f84c3cf352e8807`, SHA-256 `1afd9ce4b2ecacc6fd7435852bc9ae11cdc8123ec38159728d36e14638e6f77c` |
| `build/XPV.exe` | 2,105,856 bytes, SHA-256 `c7eb42f313b64fe5a17772dd69a94ca728588818e82231d70a28d51cda556853` |
| `build/XPV.provenance` | SHA-256 `1a88001d35591a8d0375616be8f4f00c7d37e7391f24bf7067aa7cac0115a4fe` |

`transactions/xpv-winui-sheet.batch` turns the details card into the photo info panel with a chart of light and the photo's colours. [Design](xpv.md#details-and-places), [evidence](xpv.md#evidence-2026-12-26-photo-info-panel)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 6,712,573 bytes, root `62f582d7f890455f33a85ff661ec267a1edcc965102eef7e0401af78106f2884`, SHA-256 `971f2208151cced46af302125566f250dd0d8a2aa82018d5ab7b2dc78c1caccb` |
| `build/XPV.exe` | 2,135,552 bytes, SHA-256 `4d7712f5562b03f0af9c7fe34c3b249520d5f33ff1015a50255e4ff69a41b7c7` |
| `build/XPV.provenance` | SHA-256 `1579d4fe5e293468e5e55a5e5eb34f832d53205c6d1253a5e13b00f4619efde8` |

`transactions/xpv-winui-panel.batch` edits photo details inside the photo info panel, fades pages in and out, and registers file types with an icon for each format. [Design](xpv.md#file-types), [evidence](xpv.md#evidence-2026-12-26-editors-shortcuts-file-types-and-motion)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 6,832,752 bytes, root `70ee0de5d6840d455dcb056f0ec472a93729e83809eb3fd7ebbc20c1637cab1f`, SHA-256 `95d9ca1a8bdfb40b8cbd4e439f8bd4208e930e72f9880cd541b28f94a5481f96` |
| `build/XPV.exe` | 2,161,664 bytes, SHA-256 `5d4555c1c1bd2e8d35d3982794d3cf9303211c6ad8a15e3387ae995ec54d1090` |
| `build/XPV.provenance` | SHA-256 `ff50295943a28ce32454eb37e06a3b5379eda7a6e15c6edf94caebd670627a11` |

`transactions/xpv-winui-keys.batch` lets both editors remove and add buttons, adds eighteen commands and a page to see and change the keyboard shortcuts, and shortens the settings texts. [Design](xpv.md#buttons-and-shortcuts), [evidence](xpv.md#evidence-2026-12-26-editors-shortcuts-file-types-and-motion)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 7,145,685 bytes, root `4aeafdce7c3da2be49924090a006b26cda6f40cde867edec62fad7b30417c736`, SHA-256 `6889cdecac09dc2d99f00db26732d85337f1b5106d2294310aa39b8c1c0a005b` |
| `build/XPV.exe` | 2,237,952 bytes, SHA-256 `6506f53bcacc210b8be45f3ab253cf09ad96254b408f3b06d1e21bfe50bc36c8` |
| `build/XPV.provenance` | SHA-256 `b0726d8d5642cabd8ea7b76d2cef5f0cf3c03fd89dcab40363f17ba12ad5d20e` |

`transactions/xpv-winui-home.batch` opens the gallery when XPV starts without a photo, shows whole photos in rows, adds a navigation pane, makes small pictures faster and moves the details form when it closes. [Design](xpv.md#gallery), [evidence](xpv.md#evidence-2026-12-26-gallery-home-whole-photos-and-navigation-pane)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 7,382,743 bytes, root `3621bc0d408e57134f89cbc29976ebcd66e32641fe03e7e05d8aed0ca9241ad8`, SHA-256 `59521a562ec766ddb6520e8958957299c4df64557c9781c82d3e4c74613e4a30` |
| `build/XPV.exe` | 2,306,560 bytes, SHA-256 `276040ac88476d015dda7072451a6b9a390c8b9900cddfb8a7605049dca40f2b` |
| `build/XPV.provenance` | SHA-256 `ba84b15b3d114a2c9e606bca6fd17395822a369ea0c16f1f556527ad7377cf41` |

`transactions/xpv-winui-small.batch` keeps finished small pictures on disk, so that a folder opened before fills faster, with a switch that deletes them. [Design](xpv.md#small-pictures-on-disk), [evidence](xpv.md#evidence-2026-12-26-small-pictures-on-disk)

| Item | Value |
| --- | --- |
| `graph/XPV.xax` | 7,435,703 bytes, root `492cf691ee4f225e39d538704506578f275423203e800c3668a77ca87c6ac0a7`, SHA-256 `e58bb3bd76e502c324689992e8391fb57c4093fc8d8b2402105e688b6582bf60` |
| `build/XPV.exe` | 2,322,432 bytes, SHA-256 `3d7cef1e598aab9ab00ee3e3efdb49a4d9e3375f6f60c0bd0c007d4ac282216e` |
| `build/XPV.provenance` | SHA-256 `d1eb47134e1d32481b7e24ff7d2301372027305172788d5a6af4f38cc335153e` |
