<div align="center">

<img src="docs/images/icon.png" width="88" alt="">

# XPV

**Your photos, before you can blink.**

The fast, beautiful photo viewer for Windows 11.

[Why XPV](#why-xpv) · [Proof](#proof) · [Get started](#get-started) · [Guide](docs/guide.md)

<img src="docs/images/tour.webp" width="920" alt="XPV in use: the gallery scrolls, a photo opens, the next ones follow, and the details slide in">

<table>
<tr>
<td align="center" width="230"><h2>87 ms</h2>to a 12 MP photo, kept ready</td>
<td align="center" width="230"><h2>3–7×</h2>faster than Microsoft Photos</td>
<td align="center" width="230"><h2>5.8 MB</h2>app size. Photos: 527 MB</td>
<td align="center" width="230"><h2>27</h2>format families</td>
</tr>
</table>

</div>

## Why XPV

| | |
| --- | --- |
| ⚡ **Instant** | Double-click, and the photo is there. |
| 🖼️ **Whole photos** | A gallery that shows every photo in its true shape. |
| 🎨 **True colour** | Matched to your screen, from sRGB to Display P3. |
| 📷 **Opens more** | HEIC, camera raw, PSD, JPEG XL, OpenEXR and more. |
| 🪶 **Light** | About half the memory of Microsoft Photos, or less. |
| 🔒 **Private** | No account. No ads. Online only when you ask for a map. |

## Proof

<picture>
<source media="(prefers-color-scheme: dark)" srcset="docs/images/speed-dark.svg">
<img src="docs/images/speed-light.svg" width="960" alt="Time until the photo is on screen. 12 MP: XPV 87 ms kept ready, 134 ms first open, Microsoft Photos 626 ms. 50 MP: 192, 200 and 602 ms. 100 MP: 80, 140 and 597 ms.">
</picture>

| | XPV | Microsoft Photos |
| --- | ---: | ---: |
| Memory, 12 MP photo | **71 MB** | 154 MB |
| Memory, 50 MP photo | **73 MB** | 229 MB |
| Memory, 100 MP photo | **80 MB** | 524 MB |
| App size | **5.8 MB** | 527 MB |

<sub>Medians of 5 runs on one Windows 11 PC, 26 December 2026; app size 31 December. XPV memory is for a first open. The 100 MP photo starts as a preview, then sharpens. XPV also needs Microsoft's shared Windows App Runtime. <a href="docs/benchmarks.md">How we measured</a></sub>

## See it

### Nothing but the photo

The controls appear when you need them, then get out of the way.

<img src="docs/images/viewer.webp" width="960" alt="A mountain photo filling the window, with the photo bar and small pictures at the bottom">

### A gallery that respects your photos

No cropping. Search, sort, group and filter, or select many photos to copy, move, rename, rate or delete them.

<img src="docs/images/gallery.webp" width="960" alt="The gallery with folders on the left and landscapes in rows, each in its own shape">

<table>
<tr>
<td width="50%" valign="top"><img src="docs/images/details.webp" alt="The details panel over a photo"><br><b>The story behind it.</b> Light, colours, camera, date and place. Copy or edit in a click.</td>
<td width="50%" valign="top"><img src="docs/images/settings.webp" alt="The settings, with an editor for the right-click menu"><br><b>Make it yours.</b> Your menu, your buttons, your shortcuts, your filmstrip.</td>
</tr>
</table>

## Opens almost anything

**Everyday:** JPEG · PNG · HEIC · WebP · GIF · AVIF · BMP · TIFF<br>
**Camera raw:** NEF · CR2 · CR3 · RAF · ORF · PEF · DNG · ARW<br>
**Creative:** PSD · PSB · OpenEXR · HDR · JPEG XL · JPEG 2000 · TGA · DDS<br>
**And** QOI, ICNS, ICO, PCX, SGI, PNM and others.

GIF, APNG and WebP animations play. Some formats have limits or need a free Windows codec. [Every format, with its speed](docs/formats.md)

## Get started

1. Download `XPV-…-setup-x64.exe` from [Releases](https://github.com/MrxSiN/XPV/releases) and open it. Everything XPV needs is inside, so it works offline and without administrator rights.
2. Open XPV from the Start menu.

The setup is not signed, so Windows may warn before it opens. `SHA256SUMS.txt` beside it holds its hash.

To open photos with a double-click, choose **Set as default** at the end of the setup. To remove XPV, use **Installed apps** in Windows' settings: its settings and favourites go too, your photos stay.

The portable zip needs no setup, but Microsoft's [Windows App Runtime 2.7](https://learn.microsoft.com/en-us/windows/apps/windows-app-sdk/downloads) (x64) must be installed.

| Press | To |
| --- | --- |
| `←` `→` | Browse |
| `G` | Open the gallery |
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

XPV is a native WinUI 3 app written in [XAX](https://github.com/MrxSiN/XAX). Its check programs are in this repository.

[Internals and test evidence](docs/xpv.md) · [Changes](CHANGELOG.md) · [History](docs/handoff.md) · [Rules for contributors](AGENTS.md)

<details>
<summary><b>Build from source</b></summary>

The canonical graph is `graph/XPV.xax`, the result of the seventy-two transactions below. Building needs only the native compiler from a sibling `XAX` checkout at the revision in `xax-toolchain.json`.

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
    'xpv-winui-organize', 'xpv-winui-preferences', 'xpv-winui-strip', 'xpv-winui-flight', 'xpv-winui-smooth', 'xpv-winui-fluid') {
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
