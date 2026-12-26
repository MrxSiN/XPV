# XPV

XPV (X Photo Viewer) is a Windows 11 x64 viewer for a single local photo. Its application code is an XAX semantic graph compiled directly to a PE executable. Image decoding uses the codecs installed with Windows (WIC); QOI files are decoded by XPV itself. It browses the folder of the photo. There is no gallery or editing.

The window is WinUI 3. XPV needs the Windows App Runtime 2.7 and Microsoft's `Microsoft.WindowsAppRuntime.Bootstrap.dll` (2.7.2, x64, from the NuGet package `Microsoft.WindowsAppSDK.Foundation`) beside `XPV.exe`. The DLL is not in this repository.

## Use

```powershell
.\build\XPV.exe 'D:\Photos\photo.jpg'
```

You can also pass a photo by dragging it onto `XPV.exe`. The photo opens fitted to the window with its EXIF orientation applied, and small photos are not scaled up. Photos of up to 536 megapixels are accepted. Animated GIF, PNG and WebP files play. Of a multipage file only the first page is shown.

**F11** or **Alt+Enter** toggles fullscreen. **Esc** closes the settings, leaves fullscreen, or closes the window. Launching without a file exits with 0. Network paths are rejected.

| Input | Action |
| --- | --- |
| Wheel | Zoom about the cursor |
| `+`, `-` | Zoom about the centre |
| `Left`, `Right`, `Page Up`, `Page Down` | Previous and next photo in the folder |
| `Home`, `End` | First and last photo |
| `Space`, `F5` | Start or stop the slideshow, four seconds per photo unless changed in the settings |
| `Delete` | Move the photo to the Recycle Bin. **Undo** or `Ctrl+Z` brings it back for six seconds |
| `Ctrl+R`, `Ctrl+Shift+R` | Turn the photo right or left on screen. The file is not changed |
| `Ctrl+S` | Save a copy of the file |
| `F2` | Rename the file |
| `Ctrl+C`, `Ctrl+Shift+C` | Copy the photo and its file, copy its path |
| `Ctrl+E`, `Ctrl+P` | Edit or print with the app Windows uses for it |
| `Ctrl+I` | Show or hide the photo details |
| `Ctrl+Shift+E` | Show in File Explorer |
| `Ctrl+,` | Open or close the settings |
| `Ctrl+0` | Fit |
| `Ctrl+1` | 100% of the source pixels |
| Double click or double tap | Toggle fit and 100% |
| Left drag, or drag with a finger or pen | Pan |
| Pinch | Zoom about the fingers |

Move the mouse, tap or press `Tab` and a dock appears at the bottom with small pictures of the folder, the photo's name and place, a zoom slider, the most used buttons, and the photo's format, dimensions, megapixels and file size. The wheel over the dock changes photos. The dock fades away after 2.5 seconds, and the title bar has no buttons of its own. Every command is also in the right-click menu.

The gear in the dock opens the settings: the background, the photo bar, the filmstrip, what the wheel does, the slideshow time, the order of the right-click menu, and whether XPV stays ready.

Photos follow File Explorer's name order. Hidden files are left out. On a drive without a Recycle Bin, such as a network drive, Windows asks before it deletes.

A large progressive JPEG first appears as a coarse 1/8-resolution picture and sharpens when the picture is complete. For large 4:2:0 ones, whose 1/4- or 1/8-resolution picture still covers the screen, XPV makes the complete picture itself, sooner than Windows and with the same result. The sharper picture fades in over 150 ms, also after zooming; with Windows animation effects turned off it appears at once.

When zoomed past the screen-sized bitmap, it decodes only the visible part of the file. For a large progressive JPEG the Windows codec then needs much memory for a moment, about 1.4 GB at 476 megapixels.

After you close a photo, XPV keeps one hidden copy of itself ready so that the next photo opens faster. It uses about 40 MB of memory and no CPU while it waits, and it is gone after sign-out. To turn it off, open the settings and switch off **Keep XPV ready**. Before replacing or deleting the files, end it with `XPV.exe /?endspare`. [Details](docs/xpv.md#ready-spare).

[Behaviour in detail](docs/xpv.md#winui-3-window).

## Build

The canonical graph is `graph/XPV.xax`, the result of the forty-seven transactions below. Building needs only the native compiler from a sibling `XAX` checkout at the revision in `xax-toolchain.json`.

```powershell
$xax = '..\XAX\compiler\bootstrap\windows\xaxc-windows-x86_64.exe'
$graph = '..\XAX\compiler\integration\windows_helpers\hash_request.xax'
foreach ($step in 'xpv', 'xpv-safe-decode', 'xpv-winui', 'xpv-winui-controls', 'xpv-winui-zoom', 'xpv-winui-limit',
    'xpv-winui-pan', 'xpv-winui-preview', 'xpv-winui-parallel', 'xpv-winui-preview-fast', 'xpv-winui-startup',
    'xpv-winui-icon', 'xpv-winui-spare', 'xpv-winui-fade',
    'xpv-winui-eighth', 'xpv-winui-quarter', 'xpv-winui-formats', 'xpv-winui-fullscreen',
    'xpv-winui-more-formats', 'xpv-winui-jpeg2000', 'xpv-winui-touch',
    'xpv-winui-tiff-gif', 'xpv-winui-png', 'xpv-winui-jpeg-threads', 'xpv-winui-browse', 'xpv-winui-dock', 'xpv-winui-commands',
    'xpv-winui-rotate', 'xpv-winui-filmstrip', 'xpv-winui-details', 'xpv-winui-share',
    'xpv-winui-raster', 'xpv-winui-swift', 'xpv-winui-animation', 'xpv-winui-sharp', 'xpv-winui-bigtiff',
    'xpv-winui-hold', 'xpv-winui-half', 'xpv-winui-exr', 'xpv-winui-heic', 'xpv-winui-ready', 'xpv-winui-few',
    'xpv-winui-webp', 'xpv-winui-scroll', 'xpv-winui-settings',
    'xpv-winui-lossless', 'xpv-winui-colour') {
    & $xax edit $graph "transactions\$step.batch" "build\$step.xax"
    if ($LASTEXITCODE) { throw $step }
    $graph = "build\$step.xax"
}
Copy-Item $graph graph\XPV.xax
& $xax verify graph\XPV.xax build\XPV.verify
& $xax resolve graph\XPV.xax build\XPV.snapshot.xax
& $xax build build\XPV.snapshot.xax build\XPV.exe build\XPV.provenance
```

Each command must exit 0. The expected hashes are in `build/XPV.sha256`. [Check programs](docs/xpv.md#checks)

## Status

XPV opens JPEG, PNG, BMP, GIF, TIFF, WebP, ICO, CUR, QOI, TGA, PCX, PNM, ICNS, DDS, JPEG 2000, PSD, HDR, OpenEXR, PFM, SGI, Sun raster, Amiga IFF, WBMP and XBM files, camera raw files that hold a large JPEG, HEIC, and AVIF and other camera raw files when Windows has the codec. A photo that is slow to decode shows an "Opening" window that can be closed at any time. There is no color management, so embedded ICC profiles are ignored.

### Formats

| Format | Opens | Within 100 ms with the spare | Within 150 ms without | Notes |
| --- | --- | --- | --- | --- |
| JPEG | ✓ | ✓ baseline 81 ms, ✓ progressive 52 ms | ✓ baseline 140 ms, ✗ progressive 156 ms |  |
| PNG | ✓ | ✗ 102 ms | ✗ 157 ms | APNG plays |
| BMP | ✓ | ✓ 76 ms | ✓ 141 ms |  |
| GIF | ✓ | ✓ 81 ms | ✗ 153 ms | Plays |
| TIFF | ✓ | ✓ uncompressed 65 ms, ✓ LZW 93 ms, ✓ Deflate 88 ms, ✓ BigTIFF 95 ms | ✓ uncompressed 141 ms, ✓ LZW 149 ms, ✓ Deflate 147 ms, ✗ BigTIFF 159 ms | First page only. BigTIFF opens |
| WebP | ✓ | ✗ lossy 116 ms, ✗ lossless 378 ms | ✗ lossy 154 ms, ✗ lossless 393 ms | Plays. Windows' codec opens lossless, transparent, animated and turned files |
| ICO, CUR | ✓ | ✓ ICO 37 ms, ✓ CUR 35 ms | ✓ ICO 142 ms, ✓ CUR 140 ms | Largest image |
| QOI | ✓ | ✗ 117 ms | ✗ 152 ms |  |
| TGA | ✓ | ✓ raw 68 ms, ✓ run-length 78 ms | ✗ raw 155 ms, ✓ run-length 145 ms |  |
| PCX | ✓ | ✗ 134 ms | ✓ 149 ms |  |
| PNM, PAM | ✓ | ✓ 67 ms | ✓ 149 ms |  |
| PSD, PSB | partly | ✓ raw 96 ms, ✓ run-length 99 ms | ✓ raw 146 ms, ✗ run-length 153 ms | The merged picture; no Lab, 32-bit or zip-compressed files |
| Radiance HDR | partly | ✓ 93 ms | ✓ 145 ms | Brighter than white is clipped |
| OpenEXR | partly | ✗ ZIP 101 ms, ✗ PIZ 101 ms | ✗ ZIP 161 ms, ✗ PIZ 164 ms | Not DWAA, DWAB, HTJ2K or Zstandard. Brighter than white is clipped |
| PFM | ✓ | ✓ 96 ms | ✗ 159 ms | Brighter than white is clipped |
| SGI | ✓ | ✓ 99 ms | ✓ 148 ms |  |
| Sun raster | ✓ | ✓ 92 ms | ✗ 152 ms |  |
| Amiga IFF | ✓ | ✓ 88 ms | ✗ 153 ms |  |
| WBMP | ✓ | ✓ 68 ms | ✓ 148 ms | Black and white |
| XBM | ✓ | ✓ 83 ms | ✓ 140 ms | Black and white |
| ICNS | partly | ✓ 50 ms | ✓ 138 ms | Largest PNG, JPEG 2000 or run-length entry |
| DDS | partly | ✓ RGBA 82 ms, ✓ BC1 82 ms, ✓ BC7 76 ms | ✓ RGBA 144 ms, ✓ BC1 150 ms, ✗ BC7 160 ms | No BC6H, signed or floating-point formats |
| AVIF | partly | ✗ 175 ms | ✗ 188 ms | Needs Windows' AV1 codec. No transparency, strong colours can shift |
| HEIC | partly | ✓ 92 ms | ✗ 153 ms | 10-bit and unusual files need Windows' HEVC codec |
| Camera raw with a large JPEG inside | ✓ | ✓ NEF 83 and 94 ms, ✓ RAF 97 ms, ✓ ORF 95 ms, ✗ CR3 103 ms, ✗ PEF and DNG 116 ms, ✗ CR2 127 ms | ✓ 132 to 140 ms | Shows the camera's own JPEG |
| Other camera raw | partly | ✗ 578 ms | ✗ 589 ms | Needs Windows' raw codec. The first ARW and RW2 samples and one RAF are of this kind. A Leica M8 and a DJI DNG show only a small picture |
| JPEG 2000 | partly | ✗ lossless 220 ms, ✗ lossy 181 ms, ✗ lossy in tiles 176 ms | ✗ lossless 265 ms, ✗ lossy 228 ms, ✗ lossy in tiles 206 ms | No high-throughput (HTJ2K) files, regions of interest or more than 4 components |
| JPEG XL | ✗ | – | – | Windows has no working codec for it here |

The times run from launch to the picture on screen, medians of 3 to 7 on one PC. All rows but the icons, HEIC and camera raw use the same noisy 12-megapixel picture, which is harder than most photos. A larger photo takes longer, and times differ by several ms from run to run. [All details and limits](formats.json)

See [viewer internals](docs/xpv.md) for limits, test evidence and what has not been tested, and [AGENTS.md](AGENTS.md) for the development rules.

## Earlier work

The other files in `docs` and the `photo-*` graphs record the earlier PhotosX WinUI build. The C# host, tests and scripts they mention have been removed from this folder.
