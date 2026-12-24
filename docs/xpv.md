# XPV viewer internals

Reference for `graph/XPV.xax`. Batches cannot carry comments, so its limits and memory offsets are named here.

## Limits

| Name | Value | Meaning |
| --- | --- | --- |
| `max_source_side` | 65535 | Longest side accepted, in pixels |
| `max_source_pixels` | 268435456 | Most pixels accepted (2^28), checked before any pixel decode |
| `max_dib_bytes` | 2147483647 | Largest decoded bitmap |
| `max_path_units` | 1700 | Path buffer in UTF-16 units, so 1699 plus the terminator |
| `decode_grace_ms` | 150 | Time a decode may take before the "Opening" window appears |
| `opening_client_width`, `opening_client_height` | 800, 600 | Size of the "Opening" window |
| `min_client_width`, `min_client_height` | 320, 240 | Smallest initial window |

An image over the source limit exits with `0x88982F51`.

## Resolution

Every format uses the same path. The decoded size is the largest fit inside the primary screen, never enlarged. The codec scales while decoding, so memory follows the screen size where the format allows it. The window then shows that bitmap at 100% or smaller. There is no zoom, so there is no full-resolution or tiled decode.

## Decode thread

A worker thread decodes with its own memory page and COM apartment. It copies its input from a shared record and writes the result there. The UI thread reads the result only after the thread handle is signaled. Closing the window during a decode ends the process without waiting for the codec.

| Block | Offsets |
| --- | --- |
| Shared record | 0 bitmap, 8 width and height, 16 HRESULT, 24 box, 512 path |
| Worker view | 16 factory, 24 box then decoder, 32 frame, 40 scaler, 48 converter, 56 cache, 64 rotator, 72 metadata reader, 136–159 variant, 176–223 metadata query, 256–287 GUIDs, 288 and 292 size, 320–359 bitmap header, 368 pixel pointer, 376 bitmap, 384 size, 392 HRESULT, 400 orientation, 512 path |
| UI view | 0 argument count, 8 argument pointer, 24 box, 256 work area or error text, 272 frame, 288 class name, 320 caption, 336 "Opening ", 352 thread handle, 360 window, 368–383 window rectangle, 384–407 result copy, 416–431 rectangle as shown, 432–447 current rectangle, 512 path prefix, 520 full path |

EXIF orientations 2–8 map to WIC transforms 8, 2, 16, 11, 1, 9 and 3. Other literals in the graph are Windows SDK constants.

## WinUI 3 build (`graph/XPV-winui.xax`)

`transactions/xpv-winui.batch` is rooted at `graph/XPV.xax` and replaces its entry point. Argument and path checks, the decoder, the decode thread body and the failure box are the Win32 build's. `build/XPV-winui.exe` needs `Microsoft.WindowsAppRuntime.Bootstrap.dll` (2.7.2, x64) beside it and the installed Windows App Runtime 2.7. Without the DLL the Windows loader ends the process with `0xC0000135` before any XPV code runs.

The decode thread starts before the runtime bootstrap. Its wrapper reads a message-only window handle from the shared record (offset 32), runs the decode and posts `WM_APP` as its last action. Only the UI thread calls XAML or runs delegates. Closing during a decode leaves the record and thread to process exit. The picture is stretched uniformly, so a small image is enlarged, and the window is not sized to the picture.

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

A decode failure exits with its `HRESULT`, as in the Win32 build. Otherwise:

| Exit | Meaning |
| ---: | --- |
| 0 | Both delegates ran once and were freed once |
| 1–6 | State block, bootstrap, `RoInitialize`, class names, application statics, callback object |
| 7, 8, 9 | `Start` failed; the callback, or the `Loaded` handler, did not run exactly once |
| 11–21 | In the callback: application, window and content creation, `put_Content`, handler, `Activate` |
| 31 | `remove_Loaded` failed |
| 41, 42 | The callback object, or the handler object, was not freed exactly once |
| 50–53 | Message window, title, window handle, `IImage` |
| 54–57 | DIB, `WriteableBitmap`, pixel buffer, `Image` properties |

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
