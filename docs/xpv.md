# XPV viewer internals

Reference for `graph/XPV.xax`. Batches cannot carry comments, so its limits and memory offsets are named here.

## Limits

| Name | Value | Meaning |
| --- | --- | --- |
| `max_source_side` | 65535 | Longest side accepted, in pixels |
| `max_source_pixels` | 268435456 Win32, 536870912 WinUI | Most pixels accepted (2^28 and 2^29), checked before any pixel decode |
| `max_dib_bytes` | 2147483647 | Largest decoded bitmap |
| `max_path_units` | 1700 | Path buffer in UTF-16 units, so 1699 plus the terminator |
| `decode_grace_ms` | 150 | Time a decode may take before the "Opening" window appears |
| `opening_client_width`, `opening_client_height` | 800, 600 | Size of the "Opening" window |
| `min_client_width`, `min_client_height` | 320, 240 | Smallest initial window |

An image over the source limit exits with `0x88982F51`.

## Resolution

Every format uses the same path. The decoded size is the largest fit inside the primary screen, never enlarged. The codec scales while decoding, so memory follows the screen size where the format allows it. The window then shows that bitmap at 100% or smaller. The Win32 build has no zoom, so it has no full-resolution decode. The WinUI build zooms and decodes the visible source rectangle on demand (below).

## Decode thread

A worker thread decodes with its own memory page and COM apartment. It copies its input from a shared record and writes the result there. The UI thread reads the result only after the thread handle is signaled. Closing the window during a decode ends the process without waiting for the codec.

| Block | Offsets |
| --- | --- |
| Shared record | 0 bitmap, 8 width and height, 16 HRESULT, 24 box, 512 path |
| Worker view | 16 factory, 24 box then decoder, 32 frame, 40 scaler, 48 converter, 56 cache, 64 rotator, 72 metadata reader, 136–159 variant, 176–223 metadata query, 256–287 GUIDs, 288 and 292 size, 320–359 bitmap header, 368 pixel pointer, 376 bitmap, 384 size, 392 HRESULT, 400 orientation, 512 path |
| UI view | 0 argument count, 8 argument pointer, 24 box, 256 work area or error text, 272 frame, 288 class name, 320 caption, 336 "Opening ", 352 thread handle, 360 window, 368–383 window rectangle, 384–407 result copy, 416–431 rectangle as shown, 432–447 current rectangle, 512 path prefix, 520 full path |

EXIF orientations 2–8 map to WIC transforms 8, 2, 16, 11, 1, 9 and 3. Other literals in the graph are Windows SDK constants.

## WinUI 3 build (`graph/XPV-winui.xax`)

`transactions/xpv-winui.batch` is rooted at `graph/XPV.xax` and replaces its entry point. `transactions/xpv-winui-controls.batch` is rooted at that result and adds photo before window, natural size, window sizing and the keyboard. `transactions/xpv-winui-zoom.batch`, rooted at that, adds zoom, pan and full detail. `transactions/xpv-winui-limit.batch` then raises `max_source_pixels` for this build only, and `transactions/xpv-winui-pan.batch` skips detail decodes that would show nothing new. Argument and path checks, the decoder, the decode thread body, the fit function and the failure box are the Win32 build's. `build/XPV-winui.exe` needs `Microsoft.WindowsAppRuntime.Bootstrap.dll` (2.7.2, x64) beside it and the installed Windows App Runtime 2.7. Without the DLL the Windows loader ends the process with `0xC0000135` before any XPV code runs.

Build order, with the temporary XAX `release/0060` compiler recorded in `docs/handoff.md`:

```powershell
$xax = '..\XAX-for-XPV\compiler\bootstrap\windows\xaxc-windows-x86_64.exe'
& $xax edit graph\XPV.xax transactions\xpv-winui.batch build\XPV-winui.base.xax
& $xax edit build\XPV-winui.base.xax transactions\xpv-winui-controls.batch build\XPV-winui.controls.xax
& $xax edit build\XPV-winui.controls.xax transactions\xpv-winui-zoom.batch build\XPV-winui.zoom.xax
& $xax edit build\XPV-winui.zoom.xax transactions\xpv-winui-limit.batch build\XPV-winui.limit.xax
& $xax edit build\XPV-winui.limit.xax transactions\xpv-winui-pan.batch graph\XPV-winui.xax
& $xax verify graph\XPV-winui.xax build\XPV-winui.verify
& $xax resolve graph\XPV-winui.xax build\XPV-winui.snapshot.xax
& $xax build build\XPV-winui.snapshot.xax build\XPV-winui.exe build\XPV-winui.provenance
```

The decode thread starts before the runtime bootstrap. Its wrapper reads a message-only window handle from the shared record (offset 32), runs the decode and posts `WM_APP` as its last action. Only the UI thread calls XAML or runs delegates. Closing during a decode leaves the record and thread to process exit.

Just before `Activate` the UI thread polls the thread with a zero timeout and never waits. A finished decode is shown before the window appears. Otherwise the window opens with an `opening_client_width` by `opening_client_height` client titled `Opening <name>`, and `WM_APP` shows the photo later.

The window content is a `Canvas` with a transparent brush, so the whole client receives input. The photo is an `Image` child placed with `UIElement.Translation` and `Scale` from physical pixels and the current DPI. At fit, one bitmap pixel is at most one physical pixel: a larger window shows the photo centred at that size, a smaller one shrinks it uniformly. The DPI is read again on every resize and input. The window client is the bitmap fitted inside the primary work area, at least `min_client_width` by `min_client_height`, centred. A window that the user moved or resized while it showed `Opening` is left alone.

### Zoom and pan

Zoom is screen pixels per source pixel. Fit is the minimum and 800% of the source the maximum. The wheel zooms by 1.25 per notch about the cursor, `+` and `-` about the centre, `Ctrl+0` fits, `Ctrl+1` shows 100% of the source, a double click toggles between fit and 100%, and a left drag pans. The photo cannot be dragged off screen: an axis smaller than the client is centred, a larger one leaves no gap at its edges. Resize and fullscreen keep fit, or keep the centre point and clamp again. A drag starts where the cursor is when the press is handled, so movement before that is not applied.

The geometry (anchor, clamp, limits, visible rectangle, orientation mapping, `float` bits, keys) is in pure functions. Nothing extra happens at startup beyond registering five handlers (wheel, pressed, moved, double-tapped, size changed).

### Full detail

When the shown scale needs more pixels than the decoded bitmap has, and `settle_ms` after the last zoom or pan input, a worker thread opens the file again and decodes the visible source rectangle plus a margin of a quarter of the client on each side: clipper on the stored rectangle (mapped back through the EXIF orientation), Fant scaler only below 100%, 32bppPBGRA converter, then the rotator. The output is at most one and a half times the client in each direction. A second `Image` shows it over the base picture, which stays visible meanwhile.

No decode starts while the visible source rectangle, without the margin, is inside the detail already shown and the decode scale is the same. The decode scale is the zoom, capped at 100%, so zooming above 100% reuses the detail too. Nothing else is cached and no decoder is kept.

One decode runs at a time and at most one request waits. Every input gives a new generation; a result of an older one is freed unshown. The worker copies in strips of `detail_strip_rows` rows and stops between strips when replaced. Returning to fit drops the detail. A failed detail decode (file deleted or changed) leaves the base picture. Closing during a decode leaves the thread and its memory to process exit.

The worker's WIC call for a region is not incremental. For a progressive JPEG the Windows codec decodes the whole coefficient set again for every request, about 1.4 GB of temporary commit for a 476-megapixel photo (see Evidence). The bitmap limit of `max_dib_bytes` and the source limits are checked before every allocation.

| Name | Value | Meaning |
| --- | --- | --- |
| `zoom_max` | 8 | Screen pixels per source pixel |
| `wheel_notch_factor` | 1.25 | Zoom per wheel notch and per `+` |
| `settle_ms` | 120 | Quiet time before a detail decode; the timer exists only during a gesture |
| `detail_margin` | 1/4 of the client | Extra source area decoded on each side |
| `detail_strip_rows` | 256 | Rows per copy between cancel checks |

`F11` and `Alt+Enter` toggle fullscreen and `Esc` leaves it; otherwise `Esc` closes the window. The photo element takes focus without a click. Keys pressed before it has focus are ignored. After fullscreen was entered during `Opening`, leaving it returns to the opening size.

| State block offset | Content |
| --- | --- |
| 0, 8, 16 | Start callback: frees, calls, last argument |
| 24, 32, 40 | `Loaded` handler: frees, calls, last argument |
| 48, 56, 64, 72 | Window, element, event token, handler registered |
| 80, 88 | Failure code, application |
| 96, 104, 112, 192, 208 | Class name and title strings |
| 120, 128, 136, 264 | Temporary object, content element, its `IUIElement`, application statics |
| 144, 152, 160, 168, 176, 184 | Shared record, thread, decode done, shown, decode failed, message window |
| 200, 216–256, 272 | Ready to show, bitmap and image interfaces, XAML window handle |
| 280, 288 | Window activated, `AppWindow` |
| 296, 304, 312 | `KeyDown` handler: frees, calls, last argument |
| 320, 328, 336 | `KeyDown` event token, handler registered, fullscreen |
| 344–359, 360 | Window rectangle as placed, path |
| 368–400 | Source width, height (as shown), EXIF orientation, bitmap width, height |
| 408–432 | Zoomed flag, zoom (2^24 is 100%), picture origin x, y |
| 440–480 | Client width, height, DPI, dragging, last cursor x, y |
| 488–520 | Fit zoom, canvas children, photo and detail elements |
| 528–576 | Generation, job, job thread, pending, decode scale of the detail shown (0 none), its source rectangle and size |
| 584–600 | `Canvas` and brush class names, brush |
| 608 + 40·n | Input handler n: frees, calls, last argument, event token, registered |

The detail job is an 8192-byte page of 8-byte fields: generation 0, message window 8, stored rectangle 16–40, output size 48–56, transform 64, stored size 72–80, cancel 88, `HRESULT` 96, pixels 104, pixel size 112–120, shown rectangle 128, done 136, interfaces 144–208, path 512. The shared record adds the stored size at 40 and the orientation at 48.

A decode failure exits with its `HRESULT`, as in the Win32 build. Otherwise:

| Exit | Meaning |
| ---: | --- |
| 0 | Every delegate that was created was freed once |
| 1–6 | State block, bootstrap, `RoInitialize`, class names, application statics, callback object |
| 7, 8 | `Start` failed; the callback did not run exactly once |
| 9 | The `Loaded` handler ran more than once. A window closed before `Loaded` is a normal close |
| 11–21 | In the callback: application, window and content creation, `put_Content`, handler, `Activate` |
| 31 | `remove_Loaded` failed |
| 41, 42 | The callback object, or the `Loaded` handler object, was not freed exactly once |
| 50–53 | Message window, title, window handle, `IImage` |
| 54–57 | DIB, `WriteableBitmap`, pixel buffer, `Image` properties and size limits |
| 58, 59, 60 | `KeyDown` handler or registration; `remove_KeyDown`; the handler object was not freed exactly once |
| 61, 62 | `AppWindow`; tab stop and focus visuals |
| 63, 64 | `Canvas`, brush or children; input handler or registration |
| 65, 66 | An input `remove_` failed; an input handler object was not freed exactly once |

The start callback always returns `S_OK`: a failing `HRESULT` makes XAML end the process with `0xC000027B`. The verifier does not check COM reference counts or the raw memory copies.

## Checks

`tests/xpv-checks.batch` replaces the entry point with a check program. Without an argument it tests the fit, orientation and source-limit functions. With an image path it also decodes 600 deterministic mutations of that file (300 per pass, seed 2463534242) and looks for leaks. Exit code 0 is a pass.

| Exit bits | Failure |
| --- | --- |
| 0–7 | Fit |
| 8–15 | Orientation mapping |
| 16–25 | Source limit |
| 26 | Setup or file write |
| 27 | Failed decode returned a bitmap |
| 28 | Successful decode returned an invalid bitmap |
| 29 | Leak |
| 30 | Temporary file left behind |
| 31 | The unmodified image did not decode |

`tests/xpv-winui-zoom-checks.batch` is rooted at `graph/XPV-winui.xax` and checks the zoom functions, the orientation mapping for all eight values and the 2^29 source limit. It takes no argument; exit 0 is a pass.

```powershell
& $xax edit graph\XPV-winui.xax tests\xpv-winui-zoom-checks.batch build\XPV-winui.checks.xax
& $xax verify build\XPV-winui.checks.xax build\XPV-winui.checks.verify
& $xax resolve build\XPV-winui.checks.xax build\XPV-winui.checks.snapshot
& $xax build build\XPV-winui.checks.snapshot build\XPV-winui.checks.exe build\XPV-winui.checks.provenance
```

| Exit bit | Failure |
| --- | --- |
| 0 | Orientation mapping and WIC transform |
| 1, 2, 3 | Clamp; zoom about a point; visible source rectangle |
| 4, 5, 6 | Decoded size; screen length; zoom limits and wheel |
| 7, 8, 9 | `float` bits; keys; sign extension |
| 10, 11 | Source limit; fit |
| 12 | Detail already covers the view |

Bits above 7 do not fit in an 8-bit shell status: read the exit code with PowerShell's `$LASTEXITCODE`, not with `$?` in Git Bash.

## Evidence, 2026-12-24, WinUI zoom

Same machine. Memory is the process private bytes, a count, not a timing. Performance was not measured.

| Status | Result |
| --- | --- |
| `EXECUTED` | At 100% the client equals the source pixels exactly for TIFF with all eight orientations, PNG and BMP, after panning, at the corners and after returning from fit. |
| `EXECUTED` | At 100% and after five pans, 476-megapixel progressive, 460-megapixel baseline and 225-megapixel progressive JPEGs differ from Pillow's decode by a mean of 0.00. Peak private bytes: 1445 MB, 143 MB and 803 MB. |
| `EXECUTED` | A crafted 23170×23170 4:4:4 progressive JPEG is shown and zoomed with a 3187 MB peak; 23171×23171 is rejected with `0x88982F51`. |
| `EXECUTED` | 200 zoom and pan cycles left handles, GDI and USER objects and private bytes no higher. Closing 0 to 2.5 s after `Ctrl+1` on the large progressive photos exited with 0. |
| `EXECUTED` | With decodes counted in a scratch build on the 476-megapixel progressive photo: 40-pixel pans, zoom to 125% and back, and leaving fullscreen started none; a pan beyond the margin, 80%, back to 100%, fullscreen and fit then 100% each started one. Every view at 100% matched the source pixels exactly. Peak private bytes: 1463 MB; a skipped pan stayed at about 73 MB. |
| `NOT RUN` | Performance, a second monitor or a scale other than 100%, touch and pen. |

A crafted progressive JPEG within the WinUI limit can make the Windows codec commit about 3.1 GB, and each new detail decode of it does so again.

## Evidence, 2026-12-23

Windows 11 build 26300, Ryzen 9 5900HS, 40 GB RAM, 3440×1440, XAX `e1920f9b5898ff4da6e574c735a54e2585ae8ee9`. Artifact hashes are in `build/XPV.sha256`. The times are informal medians with a warm file cache.

| Status | Result |
| --- | --- |
| `EXECUTED` | A 768-byte progressive JPEG claiming 65,000×65,000 pixels is rejected with a 6 MB peak commit. The previous build committed 25 GB. |
| `EXECUTED` | 58 closes at different points of a slow decode all exited with 0. The slowest took 40 ms in that run and 82 ms in a separate one. |
| `EXECUTED` | The check program exits 0 alone and on all four fixtures. |
| `EXECUTED` | The four fixtures and all eight EXIF orientations match reference decodes. |
| `MEASURED` | A 200-megapixel progressive JPEG shows its window after 189 ms and the photo after 6.2 s. Previously the window took 6.2 s. |
| `MEASURED` | A 600×400 JPEG shows its window and photo after 37 ms. |
| `NOT RUN` | Fuzzing beyond the four fixtures, HEIF, AVIF, WebP and RAW files, multiple monitors, Explorer drag-and-drop, and the performance qualification in the family contract. |

Known limitation: a crafted progressive JPEG within the pixel limit can still make the Windows codec commit about 1.6 GB before it fails.
