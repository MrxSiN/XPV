<div align="center">

<img src="docs/images/icon.png" width="88" alt="">

# XPV

**Your photos, before you can blink.**

The fast, beautiful photo viewer for Windows 11.

**[Download](https://github.com/MrxSiN/XPV/releases/latest)** · [Why XPV](#why-xpv) · [Benchmark](#benchmark) · [Get started](#get-started) · [Guide](docs/guide.md) · [New in 1.0.2](CHANGELOG.md)

<img src="docs/images/tour.webp" width="920" alt="XPV in use: the gallery scrolls, a photo grows out of its place, the next ones follow, a zoom, and back to the gallery">

<table>
<tr>
<td align="center" width="230"><h2>7 ms</h2> 12 MP JPEG, in 1.0.1</td>
<td align="center" width="230"><h2>51×</h2>faster than Microsoft Photos, in 1.0.1</td>
<td align="center" width="230"><h2>5.8 MB</h2>app size. Photos: 527 MB</td>
<td align="center" width="230"><h2>27</h2>supported format</td>
</tr>
</table>

</div>

## Why XPV

| | |
| --- | --- |
| ⚡ **Instant** | The window opens with your photo in it, not with an empty page. |
| 🖼️ **Whole photos** | A gallery that shows every photo in its true shape. |
| 🧭 **Finds its way** | An address bar for your folders: click, pick or type. |
| 🎨 **True colour** | Matched to your screen, from sRGB to Display P3. |
| 📷 **Opens more** | HEIC, camera raw, PSD, JPEG XL, OpenEXR and more, mostly with its own decoders. |
| 🔭 **Goes big** | Photos up to 536 megapixels. In huge JPEG, HEIC and TIFF files only the part you look at is decoded. |
| 🪶 **Light** | A 5.8 MB app. A 12 MP photo takes 168 MB of memory, in Microsoft Photos 325 MB. |
| 🔒 **Private** | No account. No ads. Online only when you ask for a map. |

## Benchmark

**Eight viewers, the same photos, the same PC.** How long do you look at a window before your photo is in it?

<picture>
<source media="(prefers-color-scheme: dark)" srcset="docs/images/speed-dark.svg">
<img src="docs/images/speed-light.svg" width="960" alt="From the window to the photo, 12 MP JPEG: XPV 7.0 ms, qimgv 100 ms, IrfanView 139 ms, FastStone 165 ms, XnView MP 179 ms, qView 200 ms, ImageGlass 287 ms, Microsoft Photos 359 ms.">
</picture>

| | 12 MP JPEG | 51 MP JPEG | 27 MP PNG | XPV is |
| --- | ---: | ---: | ---: | ---: |
| **XPV** | **7.0 ms** | **5.7 ms** | **6.6 ms** | |
| qimgv | 100 ms | 108 ms | 101 ms | **14–19× faster** |
| ImageGlass | 287 ms | 302 ms | 291 ms | **41–53× faster** |
| FastStone | 165 ms | 748 ms | 126 ms | **19–130× faster** |
| Microsoft Photos | 359 ms | 363 ms | 366 ms | **51–63× faster** |
| IrfanView | 139 ms | 618 ms | 635 ms | **20–108× faster** |
| XnView MP | 179 ms | 666 ms | 641 ms | **26–116× faster** |
| qView | 200 ms | 860 ms | 596 ms | **29–150× faster** |

- **Measured with 1.0.1.** Since 1.0.2 the photo is in the window from its first frame and fades in with Windows' opening animation. [XPV-Benchmark](benchmark/README.md) counts that fade, about 75 ms. The comparison has not been measured again.
- **Always quick.** The slowest of XPV's 60 openings took 13 ms. The fastest of any other viewer took 77 ms.
- **Smooth to move around.** Dragging a 51 MP photo to a part not seen before, XPV never went longer than 25 ms without a new picture. Four of the others paused for more than 0.1 s.
- **Lighter than Microsoft Photos with JPEGs.** 168 MB against 325 MB with the 12 MP photo, 277 MB against 399 MB with the 51 MP one.
- **Not first at everything.** Some of these viewers are faster with a 123 MP progressive JPEG, to the next photo, and when zooming to 100%. XPV also uses more processor time than most.

**[All results and the method](docs/benchmarks.md)** · **[Measure XPV on your PC](benchmark/README.md)**

<sub>Time runs from the window appearing until the photo is visible; the time to start the program is not included. Medians of 20 runs for each photo and viewer on one Windows 11 PC, 1 January 2027.</sub>

## See it

### Nothing but the photo

The controls appear when you need them, then get out of the way.

<img src="docs/images/viewer.webp" width="960" alt="A mountain photo filling the window, with the filmstrip and photo bar at the bottom">

### A gallery that respects your photos

No cropping. Search, sort, group and filter thousands of photos, and scroll them smoothly. Go to any folder from the address bar, and choose whether the photos in the folders inside it are shown too.

<img src="docs/images/gallery.webp" width="960" alt="The gallery with an address bar at the top, folders on the left, landscapes in rows, each in its own shape, and a bar for sorting and filters at the bottom">

<table>
<tr>
<td width="50%" valign="top"><img src="docs/images/details.webp" alt="The details panel over a photo"><br><b>The story behind it.</b> Light, colours, camera, date and place. Copy or edit in a click.</td>
<td width="50%" valign="top"><img src="docs/images/settings.webp" alt="The settings, with a live editor for the right-click menu"><br><b>Make it yours.</b> Drag the menu and the photo bar into the shape you like.</td>
</tr>
<tr>
<td valign="top"><img src="docs/images/select.webp" alt="Four photos selected in the gallery, with a bar of commands"><br><b>Tidy up in one go.</b> Select many to copy, move, rename, rate or delete. <code>Ctrl+Z</code> undoes a rename.</td>
<td valign="top"><img src="docs/images/shortcuts.webp" alt="The keyboard shortcuts, shown on a drawn keyboard"><br><b>Your shortcuts.</b> See every key on a keyboard, and change any of them.</td>
</tr>
</table>

## Opens almost anything

**Everyday:** JPEG · PNG · HEIC · WebP · GIF · AVIF · BMP · TIFF<br>
**Camera raw:** NEF · CR2 · CR3 · RAF · ORF · PEF · DNG · ARW<br>
**Creative:** PSD · PSB · OpenEXR · HDR · JPEG XL · JPEG 2000 · TGA · DDS<br>
**And** QOI, ICNS, ICO, PCX, SGI, PNM and others.

GIF, APNG and WebP animations play. Some formats have limits or need a free Windows codec. [Every format, with its speed](docs/formats.md)

## Get started

Take one from [Releases](https://github.com/MrxSiN/XPV/releases/latest). Both work offline and without administrator rights.

| | |
| --- | --- |
| **Setup** `XPV-…-setup-x64.exe` | Open it, then choose **Set as default** at the end to open photos with a double-click. |
| **Portable** `XPV-…-portable-x64.zip` | Unpack it and open `XPV.exe`. Nothing is installed. |

They are not signed, so Windows may warn before they open. `SHA256SUMS.txt` holds their hashes. To remove XPV, use **Installed apps** in Windows' settings: its settings and favourites go too, your photos stay.

| Press | To |
| --- | --- |
| `←` `→` | Browse |
| `G` | Open the gallery |
| `Esc` | Go back to the gallery, or close |
| `Ctrl+L` | Type a folder in the gallery |
| `Ctrl+I` | See the details |
| `F11` | Go full screen |
| `Space` | Start a slideshow |

[All shortcuts and features](docs/guide.md)

## Good to know

- XPV views and organizes photos and edits their details. It does not edit pictures.
- Windows 11, x64.
- Closing XPV ends it: nothing stays in the background. **Keep XPV ready** in the settings changes that, for faster opening and about 60 MB of memory.
- XPV keeps small copies of your photos for the gallery. A switch in the settings turns that off and deletes them.

## For developers

XPV is a native WinUI 3 app written entirely in [XAX](https://github.com/MrxSiN/XAX): the viewer, its decoders, the setup and the check programs. Each change is a small transaction, and GitHub replays all of them to the same bytes for every release.

[Internals and test evidence](docs/xpv.md) · [Benchmarks](docs/benchmarks.md) · [Measure XPV yourself](benchmark/README.md) · [Changes](CHANGELOG.md) · [Rules for contributors](AGENTS.md)

<details>
<summary><b>Build from source</b></summary>

The canonical graph is `graph/XPV.xax`, the result of the seventy-seven transactions below. Building needs only the native compiler from a sibling `XAX` checkout at the revision in `xax-toolchain.json`.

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
    'xpv-winui-library', 'xpv-winui-place', 'xpv-winui-copy', 'xpv-winui-sheet', 'xpv-winui-panel', 'xpv-winui-keys', 'xpv-winui-home', 'xpv-winui-small', 'xpv-winui-icons', 'xpv-winui-codecs', 'xpv-winui-codecs-more', 'xpv-winui-tables', 'xpv-winui-svg', 'xpv-winui-steady', 'xpv-winui-regions', 'xpv-winui-tiles',
    'xpv-winui-organize', 'xpv-winui-preferences', 'xpv-winui-strip', 'xpv-winui-flight', 'xpv-winui-smooth', 'xpv-winui-fluid',
    'xpv-winui-return', 'xpv-winui-address', 'xpv-winui-scope', 'xpv-winui-menus', 'xpv-winui-veil', 'xpv-winui-exit', 'xpv-winui-open') {
    & $xax edit $graph "transactions\$step.batch" "build\$step.xax"
    if ($LASTEXITCODE) { throw $step }
    $graph = "build\$step.xax"
}
Copy-Item $graph graph\XPV.xax
& $xax verify graph\XPV.xax build\XPV.verify
& $xax resolve graph\XPV.xax build\XPV.snapshot.xax
& $xax build build\XPV.snapshot.xax build\XPV.exe build\XPV.provenance
```

Each command must exit 0. The expected hashes are in `build/XPV.sha256`. [Check programs](docs/xpv.md#checks) · [Setup](docs/xpv.md#setup)
</details>

<sub>The pictures in the screenshots are computer-made. Microsoft, Windows and Microsoft Photos are trademarks of Microsoft. XPV is not affiliated with Microsoft.</sub>
