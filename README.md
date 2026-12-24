# XPV

XPV (X Photo Viewer) is a Windows 11 x64 viewer for a single local photo. Its application code is an XAX semantic graph compiled directly to `build/XPV.exe`. Image decoding uses the codecs installed with Windows (WIC). The WinUI 3 shell is deferred until [XAX issue #474](https://github.com/MrxSiN/XAX/issues/474) is resolved, so there is no gallery, zoom, folder navigation or editing yet.

```powershell
.\build\XPV.exe 'D:\Photos\photo.jpg'
```

You can also pass a photo by dragging it onto `XPV.exe`. The photo opens fitted to the window with its EXIF orientation applied. Photos larger than the primary screen are scaled down while decoding, so 100% detail is not available. Only the first frame of an animated or multipage file is shown.

**F11** or **Alt+Enter** toggles fullscreen. **Esc** leaves fullscreen, or closes the window. Launching without a file exits with 0. Network paths are rejected.

## Build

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

The viewer opens JPEG, PNG, BMP, GIF and TIFF files. Images over 268 megapixels are rejected. Photos that take longer than 150 ms to decode show an "Opening" window that can be closed at any time. There is no color management, so embedded ICC profiles are ignored. The WinUI 3 shell is `BLOCKED` on [XAX issue #474](https://github.com/MrxSiN/XAX/issues/474).

See [viewer internals](docs/xpv.md) for limits, test evidence and what has not been tested, and [AGENTS.md](AGENTS.md) for the development rules.
## Earlier work

The other files in `docs` and the `photo-*` graphs record the earlier PhotosX WinUI build. The C# host, tests and scripts they mention have been removed from this folder.
