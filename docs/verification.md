# Verification and acceptance plan

This document defines the acceptance criteria for XAX Photos. The [development report](../README.md#development-report) records the executed graph checks.

## Evidence status

The x64 Debug viewer smoke run is `EXECUTED`. It covers the unpackaged SDK shell, the three photo fixtures, the viewer check executable and the worker harness. Full release acceptance, performance, accessibility and packaging remain pending. The XAX toolchain pin is `e1920f9b5898ff4da6e574c735a54e2585ae8ee9` (Windows seed release 0059). Native XAX WinRT delegate authoring and Windows ARM64 PE generation remain `BLOCKED`. [Build and runtime results](handoff.md#windows-x64-build-and-smoke-run)

The verified graph contains integer SDR pixel operations, decoded-size and crop bounds, EXIF coordinate transforms, and 45 embedded runtime cases. The [core contracts](core.md) define the case coverage and exit codes.

## Acceptance procedure

Before release, complete a static audit against the brief and the [implementation checklist](architecture.md#implementation-and-release-checklist). Record every required module, dependency, resource, user action, ownership rule, and unsupported upstream capability. Resolve or explicitly block each item and verify graph integrity and dependencies using the official XAX workspace interface.

For each build under test, record toolchain commit, host OS/build, target architecture, configuration, exact commands, artifact hashes, fixture identities, outcomes and logs. Run the matrix below on native Windows for each supported architecture. Mark emulator or compatibility-layer results distinctly. Name the missing capability or environment for each blocked test.

## Functional acceptance matrix

| Area | Procedure and acceptance condition | Evidence |
|---|---|---|
| Launch and shell | Launch installed and portable builds where supported. Confirm native WinUI 3 window, app identity, version/about, normal-user operation, and clean exit. | `EXECUTED` for x64 Debug and portable Release launch and close. Installed launch and release identity remain pending. |
| Open and decode | Open each supported format, including large and animated images. Compare decoded dimensions and pixels with independent known-good fixtures. Unsupported codecs produce an actionable error. | `EXECUTED` for fixture PNG, orientation-6 TIFF and JPEG, and wide BMP through picker and command line. Full format coverage remains pending. |
| Gallery | Exercise empty, single-item, large, nested-folder, removable-drive, and network-drive libraries. Verify ordering, thumbnails, selection, search, navigation, refresh, and missing-file behavior. | `EXECUTED` for top-level filename ordering, decoded thumbnails, EXIF orientation, synchronized Left and Right selection, offscreen selection and recycling in a 40-item folder, refresh after deletion, and an empty folder. Indexed libraries remain pending. |
| Editing | Exercise crop, rotate, flip, resize, brightness, contrast, saturation, and undo/redo on fixed pixel fixtures. Compare output pixels and dimensions to independent expectations within documented rounding rules. | `EXECUTED` for PNG rotate, flip and resize export from an orientation-6 TIFF. Other adjustments and edit history remain pending. |
| Metadata and export | Round-trip EXIF orientation, timestamps, GPS, and other supported metadata. Verify preservation policy, export format and quality, Save, and Save As. | `NOT RUN`. |
| File operations | Verify rename, copy, print, and delete-to-Recycle-Bin including confirmation, cancellation, read-only files, Unicode names, long paths, and filesystem failures. | `EXECUTED` for copy payloads, byte-exact Save as, Delete cancellation, and recycle and restore of a disposable PNG. Remaining cases are pending. |
| Shortcuts and modes | Exercise every shortcut in the brief, including fullscreen, fit/actual-size zoom, slideshow, animated playback, and Escape context behavior. Verify the Settings shortcut reference. | `EXECUTED` for Left and Right, zoom in and out, and Fit. Actual size, fullscreen, slideshow, playback and remaining shortcuts are pending. |
| Settings | Restart after changing each setting to confirm persistence. Corrupt settings and verify safe defaults. Test reset, theme, accessibility, cache limits, GPU toggle, privacy, and association instructions. | `NOT RUN`. |
| Windows integration | Open via file association and Explorer activation. Verify activation arguments, multiple launches, and app identity. | `NOT RUN`. Native WinUI activation is `BLOCKED`. |

## Correctness, resilience, and security

Use deterministic fixtures with expected dimensions, metadata, and pixel outputs. Cover JPEG, PNG, BMP, GIF, TIFF, WebP, AVIF, HEIF, ICO, JXL, and representative RAW formats. Test successful handling with the codec and explicit unsupported-format behavior when an optional codec is missing. Include malformed or truncated files, invalid metadata, dimensions above the allocation budget, arithmetic boundary dimensions, zero-sized images, unsupported color profiles, and codec failures. Verify bounds checks, allocation limits, cancellation, cleanup, and that the UI remains responsive during decode and indexing.

Exercise paths outside configured roots, symbolic links, files replaced during access, permission denial, read-only locations, and races between indexing and deletion. Confirm no unintended network traffic, uploads, telemetry, account requirement, embedded browser dependency, elevated privilege, or persistent background process. Inspect dependency inventory and package contents.

## WIC decoder acceptance

The verified decoder graph uses an initialized COM apartment, a borrowed `IStream`, a frame index, a byte budget, and a borrowed initialized 4096-byte result page. The acceptance contract requires an owned cached straight-alpha RGBA8 `IWICBitmap` and dimensions, pitch, and byte size on success. A failed decode into an empty descriptor must return an HRESULT and leave zero owned output. The two x64 WIC check executables exited 0. [Runtime log](../out/photosx-tests/native-com/runtime.log)

The tile-copy helper accepts a borrowed initialized 4096-byte page. Its caller-owned buffer contains a 16-byte rectangle header followed by at most 4080 bytes of RGBA output. The helper MUST validate rectangle coordinates and dimensions against the bitmap bounds, compute row and byte sizes with checked arithmetic, and reject requests that exceed output capacity before calling `CopyPixels`. The caller retains ownership of the scratch page and bitmap and is responsible for releasing owned COM objects.

| Case | Procedure and acceptance condition | Evidence |
|---|---|---|
| Valid frame | Decode deterministic 1x1, odd-width, multi-row, alpha, and orientation-bearing fixtures. Confirm dimensions, pitch, total size, straight RGBA8 channel order, and exact pixels against fixture expectations. | `EXECUTED` for 2×2 RGBA and the orientation-bearing TIFF. Remaining cases are pending. |
| Frame selection | Decode frame zero and each valid frame in multi-frame fixtures. Reject an out-of-range frame index with HRESULT failure and zero owned output. | `EXECUTED` for frame zero and an out-of-range TIFF frame. Multi-frame coverage is pending. |
| Byte budget | Test budget exactly sufficient, one byte short, zero, and dimensions whose checked products overflow. Reject before oversized allocation and return no owned output. | `EXECUTED` for the exact 16-byte budget and one byte short. |
| Stream and decoder failures | Exercise null/invalid stream, truncated data, corrupt headers, unsupported codec, unavailable decoder, invalid frame, and failures at factory, decoder, frame, format conversion, and bitmap creation stages. Preserve the failing HRESULT and return zero owned output. | `EXECUTED` for a null stream, malformed worker input and an invalid TIFF frame. WIC acquisition and transform fault injection remain pending. |
| Tile geometry | Copy the full frame and edge tiles. Reject empty rectangles, out-of-bounds origins, extents crossing image edges, insufficient capacity, and arithmetic overflow. Confirm exact copied pixels and no out-of-bounds writes. | `EXECUTED` for exact 2×2 tile bytes and an out-of-bounds tile in the WIC checks. The worker harness also compares the wide fixture across tile boundaries. |
| Repeated use | Decode and release repeatedly using the same caller-owned initialized scratch page. Verify each bitmap remains usable until its owner releases it. | `EXECUTED` for bitmap use after the caller released its input stream and for idempotent bitmap close. |
| COM ownership | For success and each injected failure point, track each created COM interface and require exactly one matching `Release` by its owner. Keep the caller's stream and scratch page live across the decoder call. Verify idempotent close on the result descriptor. | `NOT RUN`. |

Fixtures must record source hash, codec/container, frame count, expected dimensions and pitch, alpha convention, orientation metadata, and expected decoded pixels or a separately checked pixel hash. Failure fixtures must identify the intended HRESULT class when deterministic. Inject failures at each COM acquisition and transform step so cleanup paths are covered. Never label descriptor inspection, graph verification, or a planned HRESULT case as runtime evidence.

## File and worker checks

| Case | Post-gate procedure | Evidence |
| --- | --- | --- |
| File access and metadata | Run the [file checks graph](../graph/photo-wic-file-checks.xax) from the project root. It covers an empty path, a missing file, out-of-range TIFF frame, TIFF container and frame count, orientation 6 mapped to a raw pixel, and PNG orientation fallback. Exit bit 32 identifies the file and metadata group. | `EXECUTED`. The pinned x64 build exited 0. |
| Background worker response | Run the [worker harness](../tests/worker-runtime.ps1) with the built native worker. Check Unicode paths, TIFF raw RGBA, JPEG sample colors, orientation metadata, wide BMP row chunks, malformed input, and protection of an existing response. | `EXECUTED`. All worker harness cases passed on Windows x64. |
| Native launcher and reader | Submit a worker using the launch descriptor, observe `S_FALSE` while pending and confirm completion via exit code. Read the valid payload in odd-sized chunks to EOF. Exercise undersized budgets, bad headers, truncated and trailing payloads, active close, repeated close, and stale generations after a newer request. Confirm no shared COM pointers, leaked handle or published partial response. | `NOT RUN`. |

`orientation-6.tiff` is a 2×3 uncompressed RGB TIFF with orientation 6 and SHA-256 `b4ef635858aae0090663bfec5c84a9f5f6707384ac3f2c42585d6b085dd28196`. `wide-1021x2.bmp` is a 1021×2 RGB fixture with SHA-256 `61416995d6b62309e7c5f059de6f0d9f31d146affa2a4bddfa0b4b2071658a39`. The runtime harness checks the exact converted pixels for both.

## Viewer queue and presentation

The [viewer checks graph](../graph/photo-viewer-checks.xax) built with XAX seed 0059 and exited 0 from the project root. Exit bit `64` covers rapid selection coalescing, launch backpressure, stale success, worker failure, clearing selection, retirement acknowledgement, generation overflow and exact BGRA premultiplication. Exit bit `128` covers expected offsets for all eight orientations on a 3×2 image. The queue tests seed the completed-process boundary.

| Case | Post-gate procedure | Evidence |
| --- | --- | --- |
| Native control and bitmap | Open fixtures from the SDK-hosted WinUI window. Verify the genuine `Image.Source` displays exact pixels, including transparent and semi-transparent pixels and the 3×2 orientation-6 TIFF. Inspect channel order and premultiplication. | `EXECUTED`. Exact premultiplied BGRA8 in the pixel buffer and WinUI render readback passed for alpha PNG over black and white and for orientation-6 TIFF. |
| Latest-only display | Launch A and select B then C before A completes. Verify B never launches and A never replaces `Image.Source`. Repeat during staged upload. | `EXECUTED`. Three x64 lifecycle runs passed both replacement cases. |
| Owned resources | Confirm stale-frame release, worker exit and directory cleanup on replacement and shutdown. Inject presentation failure to check recovery. | `EXECUTED` for replacement, shutdown during decode and seven failures at the viewer's stream and presentation ABI. Factory and `IBuffer` fault injection remain pending. |
| Input latency | Measure zero-timeout polling, each bounded upload step, local file read latency and arrival-to-present time. Exercise slow and interrupted I/O and verify responsiveness. | `EXECUTED` for input during delayed creation and failed cleanup. Per-step latency and interrupted-response measurements remain pending. |

### Viewer runtime checks

The continuation runs used Windows 11 Pro x64 build 26300, .NET SDK 10.0.402, Windows App Runtime 1.8 `8000.994.2142.0`, and seed 0059 at the pinned XAX commit. The worker and viewer DLL hashes match the native artifacts in the handoff. [Toolchain pin](../xax-toolchain.json) · [Native hashes](handoff.md#windows-x64-build-and-smoke-run)

The native COM harness runs the actual viewer DLL against instrumented interface stand-ins. It verifies the original HRESULT, suppression of later COM calls, exact reference counts, idempotent close, recovery on a subsequent valid call, and exact-generation acknowledgement. It injects failures at both seeks, header and payload reads, `IImageSource` query, bitmap invalidation and `IImage::put_Source`. It seeds worker completion and bitmap acquisition. [Harness](../tests/native-com/Program.cs) · [Native log](../out/photosx-tests/native-com/runtime.log)

The render check compares the complete native bitmap for each fixture and compares the center of every enlarged fixture pixel in the `RenderTargetBitmap` BGRA8 readback at 100% scale. This samples the WinUI-rendered tree before desktop output. The temp I/O check gates background creation, forces directory creation under a regular file, and holds the live response open without delete sharing to force cleanup failure. The controls check exercises the actual WinUI buttons through their automation peers and posts Left and Right to the focused viewer window. It checks that the highlighted thumbnail has a decoded image and is visible after navigation, including when the selection starts outside the set of realized rows. [Presentation log](../out/photosx-tests/continuation-presentation.log) · [I/O log](../out/photosx-tests/continuation-io.log) · [Gallery and controls log](../out/photosx-tests/thumbnail-check/gallery.log)

```powershell
dotnet run --project tests/native-com/NativeComChecks.csproj -c Release
dotnet build app/PhotosX.csproj -c Debug -p:PhotosXLifecycleChecks=true -p:IntermediateOutputPath=obj/continuation/ --output out/photosx-tests/continuation
$exe = (Resolve-Path ./out/photosx-tests/continuation/PhotosX.exe).Path
$fixtures = (Resolve-Path ./tests/fixtures).Path
$logs = (Resolve-Path ./out/photosx-tests).Path
foreach ($check in @('presentation', 'io', 'viewer-controls')) {
    $log = Join-Path $logs "continuation-$check.log"
    [IO.File]::WriteAllText($log, '')
    & $exe "--$check-check" $fixtures $log | Out-Null
    Get-Content -LiteralPath $log
    if ($LASTEXITCODE -ne 0 -or (Select-String -LiteralPath $log -Pattern '^FAILED:')) {
        throw "$check failed"
    }
}
```

### Photo context commands

The opt-in WinUI check opens the photo context menu and checks that Copy, Edit, Share and Delete form one row above the secondary commands. It checks the Set as submenu, current target and clipboard data, and cancels the Delete dialog. It reads the exported PNGs back with the Windows PNG decoder and compares exact rotated and flipped pixels for orientation-6 TIFF. It also checks byte-for-byte original-format copy, resize dimensions and source preservation. A separate shell probe recycled and restored a disposable PNG. [Photo commands log](../out/photosx-tests/fluent-check/photo-commands.log) · [Recycle Bin log](../out/photosx-tests/photo-commands-check/recycle.log)

After building with `PhotosXLifecycleChecks=true`, pass `--photo-commands-check <fixture directory> <log path>` to the test executable. The check uses temporary files for export and returns a nonzero exit code on failure. [Check source](../tests/viewer-photo-commands.cs)

### Viewer lifecycle regression

Run an opt-in test build on the Windows desktop with the native worker and viewer DLL in their normal build location. The test uses the real decoder and WinUI dispatcher. It observes bitmap source assignments and posts the system Close command to the test window only after confirming the worker is active. [Test source](../tests/viewer-lifecycle.cs)

Use a 4096×4096 progressive JPEG as the long input. The recorded run generated one with NumPy and Pillow from RGB noise seeded with 136, JPEG quality 98 and 4:4:4 sampling. With `slow-4096.jpg` in the current directory, run the commands below from the project root. Each successful log contains `Switching passed`, `Upload replacement passed` and `Shutdown passed`.

```powershell
dotnet build app/PhotosX.csproj -c Debug -p:PhotosXLifecycleChecks=true --output out/photosx-tests/bin
$exe = (Resolve-Path ./out/photosx-tests/bin/PhotosX.exe).Path
$fixtures = (Resolve-Path ./tests/fixtures).Path
$large = (Resolve-Path ./slow-4096.jpg).Path
$log = Join-Path (Get-Location) 'out/photosx-tests/lifecycle.log'
[IO.File]::WriteAllText($log, '')
& $exe --lifecycle-check $fixtures $large $log | Out-Null
Get-Content -LiteralPath $log
```

### JPEG opening latency

The opt-in test build accepts `--jpeg-check <photo path> <log path>`. It times the first WinUI image-source assignment, checks that a scaled bitmap was published and times reopening the same cached bitmap. Run it on the Windows desktop with the viewer DLL and worker in their normal build location. The timing starts after host activation. Windows cache availability can affect the first result. [JPEG test source](../tests/viewer-lifecycle.cs) · [Measured run](handoff.md#large-jpeg-opening-and-latency)

```powershell
dotnet build app/PhotosX.csproj -c Release -p:PhotosXLifecycleChecks=true --output out/photosx-tests/release
$exe = (Resolve-Path ./out/photosx-tests/release/PhotosX.exe).Path
$photo = (Resolve-Path ./tests/fixtures/orientation-6.jpg).Path
$log = Join-Path (Get-Location) 'out/photosx-tests/jpeg-check.log'
& $exe --jpeg-check $photo $log | Out-Null
Get-Content -LiteralPath $log
```

## UI and platform matrix

The WinUI viewer check confirms the native title bar, Mica configuration, empty state, and light and dark surface colors. At compact width it checks that the gallery moves below the photo and the selected thumbnail stays visible. It then restores the wide layout and rechecks selection. [Controls log](../out/photosx-tests/fluent-check/viewer-controls.log)

Run the same functional smoke suite at 100%, 150%, and 200% display scaling, in light, dark, and high-contrast themes, and with single and multiple monitors. Verify keyboard-only navigation, screen-reader labels and focus order. Confirm layout, clipping, focus visibility, dialogs, and fullscreen behavior. Test low-memory conditions, GPU enabled and disabled, CPU/GPU rendering equivalence, sleep and resume, removable media removal, and cancellation during long operations.

Architecture coverage is x64 on native Windows. ARM64 remains `BLOCKED` until native PE generation and runtime support are demonstrated. Record OS version, device, display scale, GPU and driver, memory, and app/toolchain identity for every run.

## Performance methodology

Compare XAX Photos and Microsoft Photos on the same machine, OS build, image corpus, display scale, and power mode. Record at least 10 cold launches and 10 warm launches per application, randomize order, define cold-cache preparation, and report median and p95 from process start to usable first image. Time first JPEG preview from file access to present. For gallery indexing and thumbnail generation, use identical corpora at 1,000, 10,000, and over 100,000 images, repeat each run 5 times, and report elapsed time and throughput. Measure idle and peak working set, CPU and GPU use, allocations, and frame intervals during zoom and scroll at 60 Hz and on a high-refresh display. Report units, tool, sampling interval, configuration and corpus provenance.

Compare the results with the brief's targets of under 1 s cold startup, under 300 ms warm startup, under 100 ms standard JPEG preview, under 100 MB idle memory where practical, and at least 60 FPS in ordinary use. Record idle CPU and responsiveness after indexing completes.

## Benchmark record template

For each benchmark record: status (`MEASURED`, `NOT RUN`, or `BLOCKED`), date, machine and OS, architecture, toolchain commit, build identity, app version, corpus source and count, cache state, procedure, repetitions, raw observations, summary statistic, units, and log location. A benchmark remains `NOT RUN` until its raw observations are attached.

## Release acceptance

`dotnet build app/PhotosX.csproj -c Release --output out/photosx-portable` produced the current framework-dependent x64 folder. The build includes `App.xbf` and `PhotosX.pri`, both of which were missing from the incremental publish output. The desktop smoke test opened the TIFF by command line, confirmed the viewer enabled Next, and closed the WinUI window with process exit 0. The installed .NET and Windows App runtimes are prerequisites for this build. [Portable smoke log](../out/photosx-tests/thumbnail-check/portable-smoke.log)

For each proposed artifact, verify package identity, architecture, manifest, icon, file associations, runtime dependencies, license notices, installation, launch, upgrade where applicable, and clean uninstall. Verify SHA-256 checksums against published files and retain build provenance. Use legitimate signing credentials and standard Windows installation procedures. Record package size and executable size.
