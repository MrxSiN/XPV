# Changelog

## v1.0.2

1 January 2027.

### Changed

- The window opens with Windows' own opening animation, with the photo already in it. A full-screen start has none. [XPV-Benchmark](https://github.com/MrxSiN/XPV/blob/v1.0.2/benchmark/README.md) counts that fade, about 75 ms. With **Keep XPV ready** on, the window begins to appear about 0.08 s later than before.

### Fixed

- After the settings were opened from the photo bar, the mouse wheel changed photos even with that option off, and `Ctrl` did not zoom.
- Going from the settings back to the gallery no longer flashes the last photo.

## v1.0.1

1 January 2027.

### Added

- New address bar in the gallery: a menu of folders after each part of the path, an address that can be typed or pasted, with suggestions, and the folders inside the shown one as buttons.
- [XPV-Benchmark](https://github.com/MrxSiN/XPV/blob/v1.0.1/benchmark/README.md) measures XPV on your own PC. The [comparison](https://github.com/MrxSiN/XPV/blob/v1.0.1/docs/benchmarks.md) now covers seven other viewers.

### Changed

- `Esc` in a photo opened from the gallery goes back to the gallery instead of closing XPV.
- Sorting, grouping, filters, view and size are in a bar at the bottom, with their current choice written on them.
- **This folder only** or **With folders inside**, beside the number of photos, takes the place of the **Subfolders** button. It is there only when the folder has folders inside.

### Fixed

- The window minimises, maximises, restores and closes with Windows' animations again when a waiting XPV opened it.
- The gallery keeps your choice about the folders inside when it opens; the first list showed the folders inside anyway.
- The menus **Sort**, **Group**, **Filter** and **More** of the gallery take the first click each time. After an earlier pick they needed two.
- The window came up black before a photo that was ready early, such as a 12-megapixel JPEG. It now waits for the photo; a black flash of a frame or two is still possible.

## v1.0.0

Initial release. It covers the whole history of the repository, from 24 to 31 December 2026.

### Viewing

- Native WinUI 3 window for Windows 11 x64, with a title bar and icon that follow the app theme.
- Zoom and pan at full resolution with mouse, touch and pen. Sharp pixels from 300%, with a setting.
- Large progressive JPEGs show a first picture at once, and the sharp one fades in.
- Only the visible part of huge JPEG and HEIC photos is decoded, and TIFF is read in parts. Parts already seen are kept.
- Animated GIF, PNG and WebP files play.
- Fullscreen, rotation on screen, slideshow, and windows sized to the photo.

### Browsing

- Next and previous photo in the folder, with sharp pictures while an arrow key is held.
- A filmstrip at the bottom, top, left or right.
- A photo bar and a right-click menu, both with editors. Every shortcut of the viewer can be changed.

### Gallery

- Whole photos in rows, with folders, a navigation pane, search, sorting, grouping and filters.
- Select many photos to copy, move, rename, rate, mark as favourites or delete them.
- Small pictures kept on disk so that folders fill faster, with a switch that deletes them.

### Photo details

- A panel with a light chart, the main colours, camera, date, colour profile and place. Each value can be copied.
- Editing of details such as title, tags, rating and date taken.
- A small OpenStreetMap map and a Google Maps link, used only when you ask.

### Formats

- JPEG, PNG, BMP, GIF, TIFF and BigTIFF, WebP, HEIC, JPEG XL, JPEG 2000 and SVG.
- QOI, TGA, PCX, PNM, DDS, ICNS, ICO, CUR, PSD, Radiance HDR, OpenEXR, PFM, SGI, Sun raster, Amiga IFF, WBMP and XBM.
- The JPEG inside camera raw files. AVIF and other camera raw files need a Windows codec.
- Some formats are only partly supported. [Formats](docs/formats.md) lists the limits.

### Colour

- Photos are matched to the colours of the screen, and bright (PQ and HLG) ones are fitted to its brightness. There is no HDR output.

### Speed and memory

- XPV's own decoders use several threads. One memory limit covers them all, with a setting.
- Photos that were slow to open are kept on disk for the next time.
- Smooth scrolling in very large galleries and no pause when a zoom starts.
- Small pictures of large photos fill in faster, and the question before thousands of photos are deleted for good comes at once.
- Nothing stays in the background after closing. **Keep XPV ready** is optional.

### Windows

- A setup with everything inside, which works offline and updates XPV too. Removing XPV also removes its settings, small pictures and default app choices. There is a portable zip as well, which needs nothing installed.
- **Open with** registration, an icon for each file type, sharing, and setting a photo as desktop background or lock screen.
- Names for screen readers on photos, buttons and details.

### Known limits

- Windows 11 x64 only. The setup is not signed. Windows does not update the runtime files in the portable zip; a newer XPV will. After XPV is removed, Windows keeps Microsoft's shared runtime framework.
- The window can be dark for a moment before the first photo appears.
- XPV does not edit pictures. Network paths are not accepted.
- Not tested: a real touch screen or pen, a second monitor, a real HDR screen and Narrator itself.
