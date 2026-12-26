# XPV

XPV (X Photo Viewer) is a Windows 11 x64 viewer for a single local photo. Its application code is an XAX semantic graph compiled directly to a PE executable. Image decoding uses the codecs installed with Windows (WIC); QOI files are decoded by XPV itself. It browses the folder of the photo, shows a gallery of folders you choose, and edits the details stored in a photo. It does not edit pictures.

The window is WinUI 3. XPV needs the Windows App Runtime 2.7 and Microsoft's `Microsoft.WindowsAppRuntime.Bootstrap.dll` (2.7.2, x64, from the NuGet package `Microsoft.WindowsAppSDK.Foundation`) beside `XPV.exe`. The DLL is not in this repository.

## Use

```powershell
.\build\XPV.exe 'D:\Photos\photo.jpg'
```

You can also pass a photo by dragging it onto `XPV.exe`. The photo opens fitted to the window with its EXIF orientation applied, and small photos are not scaled up. Photos of up to 536 megapixels are accepted. Animated GIF, PNG and WebP files play. Of a multipage file only the first page is shown.

**F11** or **Alt+Enter** toggles fullscreen. **Esc** closes the settings or the gallery, leaves fullscreen, or closes the window. Opening `XPV.exe` without a photo shows the gallery. Network paths are rejected.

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
| `G` | Open or close the gallery |
| `Ctrl` + wheel in the gallery | Larger or smaller photos |
| `Ctrl+,` | Open or close the settings |
| `Ctrl+0` | Fit |
| `Ctrl+1` | 100% of the source pixels |
| Double click or double tap | Toggle fit and 100% |
| Left drag, or drag with a finger or pen | Pan |
| Pinch | Zoom about the fingers |

Move the mouse, tap or press `Tab` and a dock appears at the bottom with small pictures of the folder, the photo's name and place, a zoom slider, the most used buttons, and the photo's format, dimensions, megapixels and file size. The wheel over the dock changes photos. The dock fades away after 2.5 seconds, and the title bar has no buttons of its own. Every command is also in the right-click menu.

Open `XPV.exe` itself, press `G`, or choose **Gallery** in the dock or the right-click menu to see many photos at once. The gallery shows whole photos in rows, each in its own shape; the two buttons at the top right switch between that and squares, and the slider beside them sets the size. A click, `Enter` or `Space` opens a photo. `Esc` goes back to the photo that was open, or closes XPV when it was opened without one.

The pane on the left goes to the folder of the photo, to all photos, or to one of your gallery folders and the folders inside it. **Add folder** adds one. To take one out, choose it and press the minus beside its name; its files stay where they are. At first the list holds Windows' Pictures folder, which can be removed too. In a narrow window the pane shrinks to icons.

**Photo details** (`Ctrl+I`) is a panel of cards: a chart of the photo's light and its five main colours, size and shape, the day it was taken on a calendar leaf, camera and exposure, rating and words, file, and place. A card is there only when the photo has something for it. Click a value, such as the file size, the date, a colour or the coordinates, to copy just that one; **Copy all** copies everything. **Edit details** turns the panel into a form with the fields File Explorer can edit, such as title, tags, rating, authors and date taken; **More details** adds lens, flash and others. It works in formats for which Windows can write them, among them JPEG, PNG and HEIC. XPV changes a copy and puts it in the photo's place only when that worked. The picture itself is not touched.

When a photo knows its place, the details show the coordinates, **Show map** and **Google Maps**. XPV goes online only for these buttons and only when you press them: the map comes from [OpenStreetMap](https://www.openstreetmap.org/copyright), whose server then learns the place of the photo and your internet address. The map is dark when XPV is dark and light when it is light. **Google Maps** opens the place on Google's site in your browser.

The gear in the dock opens the settings: the background, the photo bar, the filmstrip, what the wheel does, the slideshow time, the buttons of the right-click menu and of the photo bar, the keyboard shortcuts, file types, colour matching, and whether XPV stays loaded. The bar, the menu, the gallery and the settings follow Windows' light or dark theme and accent colour.

Under **Menu and photo bar** you can move, remove and add buttons; many useful ones are left out at first, such as **Copy to folder**, **Zoom in** or **Set as desktop background**. **Keyboard shortcuts** shows every shortcut on a drawn keyboard and lets you change, clear or restore them. The table above lists the original ones.

**Open photos with XPV** adds XPV to **Open with** and gives each photo format an icon with its name, for folders shown without thumbnails. An icon appears when XPV is the default app for the format, or when no app is. Choose default apps with **Open Windows settings**. Keep the `icons` folder beside `XPV.exe`. [File types](docs/xpv.md#file-types)

Photos follow File Explorer's name order. Hidden files are left out. On a drive without a Recycle Bin, such as a network drive, Windows asks before it deletes.

A large progressive JPEG first appears as a coarse 1/8-resolution picture and sharpens when the picture is complete. For large 4:2:0 ones, whose 1/4- or 1/8-resolution picture still covers the screen, XPV makes the complete picture itself, sooner than Windows and with the same result. The sharper picture fades in over 150 ms, also after zooming; with Windows animation effects turned off it appears at once.

When zoomed past the screen-sized bitmap, it decodes only the visible part of the file. For a large progressive JPEG the Windows codec then needs much memory for a moment, about 1.4 GB at 476 megapixels.

After you close a photo, XPV keeps one hidden copy of itself ready so that the next photo opens faster. It uses about 60 MB of memory and no CPU while it waits, and it is gone after sign-out. To turn it off, open the settings and switch off **Keep XPV ready**. Before replacing or deleting the files, end it with `XPV.exe /?endspare`. [Details](docs/xpv.md#ready-spare).

XPV keeps the small pictures of the gallery and the dock on this PC, in `%LOCALAPPDATA%\XPV\Pictures`, so that a folder you have opened before fills faster. They are small copies of your photos and stay when you delete a photo, until the folder reaches 500 MB and a random quarter goes. Copies of photos that Windows encrypts and of those that are only in the cloud are not kept. To delete them all and keep none, switch off **Keep small pictures** in the settings.

[Behaviour in detail](docs/xpv.md#winui-3-window).

## Build

The canonical graph is `graph/XPV.xax`, the result of the fifty-eight transactions below. Building needs only the native compiler from a sibling `XAX` checkout at the revision in `xax-toolchain.json`.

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
    'xpv-winui-lossless', 'xpv-winui-colour', 'xpv-winui-jxl', 'xpv-winui-gallery', 'xpv-winui-heif',
    'xpv-winui-library', 'xpv-winui-place', 'xpv-winui-copy', 'xpv-winui-sheet', 'xpv-winui-panel', 'xpv-winui-keys', 'xpv-winui-home', 'xpv-winui-small') {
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

XPV opens JPEG, PNG, BMP, GIF, TIFF, WebP, ICO, CUR, QOI, TGA, PCX, PNM, ICNS, DDS, JPEG 2000, PSD, HDR, OpenEXR, PFM, SGI, Sun raster, Amiga IFF, WBMP, XBM and JPEG XL files, camera raw files that hold a large JPEG, HEIC, and AVIF and other camera raw files when Windows has the codec. A photo that is slow to decode shows an "Opening" window that can be closed at any time. Photos are converted from their colour profile (sRGB, Adobe RGB, Display P3 and others) to that of the screen they are on, and HDR photos are fitted to its brightness. There is no HDR output. [Colour in detail](docs/xpv.md#colour)

### Formats

| Format | Opens | Within 100 ms with the spare | Within 150 ms without | Notes |
| --- | --- | --- | --- | --- |
| JPEG | ✓ | ✓ baseline 76 ms, ✓ progressive 35 ms | ✓ baseline 140 ms, ✓ progressive 148 ms |  |
| PNG | ✓ | ✗ 102 ms | ✗ 164 ms | APNG plays |
| BMP | ✓ | ✓ 72 ms | ✓ 140 ms |  |
| GIF | ✓ | ✓ 75 ms | ✓ 140 ms | Plays |
| TIFF | ✓ | ✓ uncompressed 57 ms, ✓ LZW 88 ms, ✓ Deflate 80 ms, ✓ BigTIFF 88 ms | ✓ uncompressed 140 ms, ✓ LZW 144 ms, ✓ Deflate 147 ms, ✗ BigTIFF 152 ms | First page only. BigTIFF opens |
| WebP | ✓ | ✓ lossy 94 ms, ✗ lossless 251 ms | ✓ lossy 146 ms, ✗ lossless 250 ms | Plays. Windows' codec opens animated and turned files |
| ICO, CUR | ✓ | ✓ ICO 29 ms, ✓ CUR 31 ms | ✓ ICO 121 ms, ✓ CUR 121 ms | Largest image |
| QOI | ✓ | ✗ 102 ms | ✓ 140 ms |  |
| TGA | ✓ | ✓ raw 62 ms, ✓ run-length 74 ms | ✓ raw 145 ms, ✓ run-length 134 ms |  |
| PCX | ✓ | ✓ 78 ms | ✓ 146 ms |  |
| PNM, PAM | ✓ | ✓ 64 ms | ✓ 140 ms |  |
| PSD, PSB | partly | ✓ raw 90 ms, ✓ run-length 92 ms | ✓ raw 146 ms, ✓ run-length 139 ms | The merged picture; no Lab, 32-bit or zip-compressed files |
| Radiance HDR | partly | ✓ 92 ms | ✓ 141 ms | Bright parts are fitted to the screen |
| OpenEXR | partly | ✓ ZIP 97 ms, ✓ PIZ 96 ms | ✗ ZIP 158 ms, ✗ PIZ 152 ms | Not DWAA, DWAB, HTJ2K or Zstandard. Float and transparent files are cut off at white |
| PFM | ✓ | ✓ 94 ms | ✗ 158 ms | Bright parts are fitted to the screen |
| SGI | ✓ | ✓ 93 ms | ✓ 138 ms |  |
| Sun raster | ✓ | ✓ 85 ms | ✓ 138 ms |  |
| Amiga IFF | ✓ | ✓ 83 ms | ✓ 144 ms |  |
| WBMP | ✓ | ✓ 79 ms | ✗ 158 ms | Black and white |
| XBM | ✓ | ✓ 78 ms | ✓ 146 ms | Black and white |
| ICNS | partly | ✓ 48 ms | ✓ 127 ms | Largest PNG, JPEG 2000 or run-length entry |
| DDS | partly | ✓ RGBA 63 ms, ✓ BC1 59 ms, ✓ BC7 71 ms | ✓ RGBA 146 ms, ✓ BC1 140 ms, ✗ BC7 152 ms | No BC6H, signed or floating-point formats |
| AVIF | partly | ✗ 180 ms | ✗ 202 ms | Needs Windows' AV1 codec. No transparency |
| HEIC | partly | ✓ 87 ms | ✓ 145 ms | 10-bit and unusual files need Windows' HEVC codec and take 0.4 to 1.2 s |
| Camera raw with a large JPEG inside | ✓ | ✓ NEF 83 and 94 ms, ✓ RAF 97 ms, ✓ ORF 95 ms, ✗ CR3 103 ms, ✗ PEF and DNG 116 ms, ✗ CR2 127 ms | ✓ 132 to 140 ms | Shows the camera's own JPEG |
| Other camera raw | partly | ✗ 578 ms | ✗ 589 ms | Needs Windows' raw codec. The first ARW and RW2 samples and one RAF are of this kind. A Leica M8 and a DJI DNG show only a small picture |
| JPEG 2000 | partly | ✗ lossless 207 ms, ✗ lossy 200 ms, ✗ lossy in tiles 156 ms | ✗ lossless 292 ms, ✗ lossy 231 ms, ✗ lossy in tiles 213 ms | No high-throughput (HTJ2K) files, regions of interest or more than 4 components |
| JPEG XL | partly | ✗ lossless 728 ms, ✗ lossy 189 ms | ✗ lossless 880 ms, ✗ lossy 218 ms | No patches, splines, noise, layers, upsampling, CMYK or floating point |

The times run from launch to the picture on screen, medians of 3 to 9 on one PC, started through File Explorer; camera raw was measured earlier, another way. All rows but the icons, HEIC and camera raw use the same noisy 12-megapixel picture, which is harder than most photos. A larger photo takes longer, and times differ by several ms from run to run. [All details and limits](formats.json)

See [viewer internals](docs/xpv.md) for limits, test evidence and what has not been tested, and [AGENTS.md](AGENTS.md) for the development rules.

## Earlier work

The other files in `docs` and the `photo-*` graphs record the earlier PhotosX WinUI build. The C# host, tests and scripts they mention have been removed from this folder.
