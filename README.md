# XPV

XPV (X Photo Viewer) is a Windows 11 x64 viewer for a single local photo. Its application code is an XAX semantic graph compiled directly to a PE executable. Image decoding uses the codecs installed with Windows (WIC). There is no gallery, folder navigation or editing yet.

There are two builds:

| | `build/XPV.exe` | `build/XPV-winui.exe` |
| --- | --- | --- |
| Window | Win32 | WinUI 3 |
| Zoom and pan | No | Yes, up to 800% with full-resolution detail |
| Largest photo | 268 megapixels | 536 megapixels |
| Needs | Windows 11 | Windows App Runtime 2.7 and `Microsoft.WindowsAppRuntime.Bootstrap.dll` (2.7.2, x64) beside the exe |
| Compiler | The revision in `xax-toolchain.json` | XAX `release/0060`, a temporary exception recorded in [the handoff](docs/handoff.md) |
| Use | | Development only, not for release |

## Win32 build

```powershell
.\build\XPV.exe 'D:\Photos\photo.jpg'
```

You can also pass a photo by dragging it onto `XPV.exe`. The photo opens fitted to the window with its EXIF orientation applied. Photos larger than the primary screen are scaled down while decoding, so 100% detail is not available. Only the first frame of an animated or multipage file is shown.

**F11** or **Alt+Enter** toggles fullscreen. **Esc** leaves fullscreen, or closes the window. Launching without a file exits with 0. Network paths are rejected.

## WinUI 3 build

```powershell
.\build\XPV-winui.exe 'D:\Photos\photo.jpg'
```

It opens the same way, without scaling small photos up, and has the same keys. In addition:

| Input | Action |
| --- | --- |
| Wheel | Zoom about the cursor |
| `+`, `-` | Zoom about the centre |
| `Ctrl+0` | Fit |
| `Ctrl+1` | 100% of the source pixels |
| Double click | Toggle fit and 100% |
| Left drag | Pan |

A large progressive JPEG first appears as a coarse 1/8-resolution picture and sharpens when Windows has decoded it.

When zoomed past the screen-sized bitmap, it decodes only the visible part of the file. For a large progressive JPEG the Windows codec then needs much memory for a moment, about 1.4 GB at 476 megapixels.

After you close a photo, XPV keeps one hidden copy of itself ready so that the next photo opens faster. It uses about 40 MB of memory and no CPU while it waits, and it is gone after sign-out. To turn it off, right-click a photo (or press `Shift+F10`) and uncheck **Keep XPV ready for faster opening**. Before replacing or deleting the files, end it with `XPV-winui.exe /?endspare`. [Details](docs/xpv.md#ready-spare).

[The build commands and behaviour](docs/xpv.md#winui-3-build-graphxpv-winuixax) are in the viewer internals.

## Build

These commands build the Win32 viewer.

The canonical graph is `graph/XPV.xax`, authored by `transactions/xpv.batch` and then `transactions/xpv-safe-decode.batch`. The first batch also holds the icon. Building needs only the native compiler from a sibling `XAX` checkout at the revision in `xax-toolchain.json`.

```powershell
$xax = '..\XAX\compiler\bootstrap\windows\xaxc-windows-x86_64.exe'
& $xax edit ..\XAX\compiler\integration\windows_helpers\hash_request.xax transactions\xpv.batch build\base.xax
& $xax edit build\base.xax transactions\xpv-safe-decode.batch graph\XPV.xax
& $xax verify graph\XPV.xax build\XPV.verify
& $xax resolve graph\XPV.xax build\XPV.snapshot.xax
& $xax build build\XPV.snapshot.xax build\XPV.exe build\XPV.provenance
```

Each command must exit 0. The expected hashes are in `build/XPV.sha256`.

To build the check program, edit `graph\XPV.xax` with `tests\xpv-checks.batch`, then verify, resolve and build the result under separate names. Run it alone, then once with each file in `tests\fixtures`. It exits 0 on success.

## Status

Both builds open JPEG, PNG, BMP, GIF and TIFF files and reject larger photos than their limit. A photo that is slow to decode shows an "Opening" window that can be closed at any time. There is no color management, so embedded ICC profiles are ignored.

See [viewer internals](docs/xpv.md) for limits, test evidence and what has not been tested, and [AGENTS.md](AGENTS.md) for the development rules.
## Earlier work

The other files in `docs` and the `photo-*` graphs record the earlier PhotosX WinUI build. The C# host, tests and scripts they mention have been removed from this folder.
