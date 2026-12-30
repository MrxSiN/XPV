# XPV guide

[Overview](../README.md) · [Formats](formats.md) · [Benchmarks](benchmarks.md)

## Open a photo

```powershell
.\build\XPV.exe 'D:\Photos\photo.jpg'
```

You can also pass a photo by dragging it onto `XPV.exe`. The photo opens fitted to the window with its EXIF orientation applied, and small photos are not scaled up. Photos of up to 536 megapixels are accepted. Animated GIF, PNG and WebP files play. Of a multipage file only the first page is shown.

**F11** or **Alt+Enter** toggles fullscreen. **Esc** closes the settings or the gallery, leaves fullscreen, or closes the window. Opening `XPV.exe` without a photo shows the gallery. Network paths are rejected.

Photos follow File Explorer's name order. Hidden files are left out. On a drive without a Recycle Bin, such as a network drive, Windows asks before it deletes.

## Keys and mouse

These are the original shortcuts. **Keyboard shortcuts** in the settings changes them.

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

## Photo bar

Move the mouse, tap or press `Tab` and a dock appears at the bottom with small pictures of the folder, the photo's name and place, a zoom slider, the most used buttons, and the photo's format, dimensions, megapixels and file size. The wheel over the dock changes photos. The dock fades away after 2.5 seconds, and the title bar has no buttons of its own. Every command is also in the right-click menu.

## Gallery

Open `XPV.exe` itself, press `G`, or choose **Gallery** in the dock or the right-click menu to see many photos at once. The gallery shows whole photos in rows, each in its own shape; the two buttons at the top right switch between that and squares, and the slider beside them sets the size. A click, `Enter` or `Space` opens a photo. `Esc` goes back to the photo that was open, or closes XPV when it was opened without one.

The pane on the left goes to the folder of the photo, to all photos, or to one of your gallery folders and the folders inside it. **Add folder** adds one. To take one out, choose it and press the minus beside its name; its files stay where they are. At first the list holds Windows' Pictures folder, which can be removed too. In a narrow window the pane shrinks to icons.

## Photo details

**Photo details** (`Ctrl+I`) is a panel of cards: a chart of the photo's light and its five main colours, size and shape, the day it was taken on a calendar leaf, camera and exposure, rating and words, file, colour, and place. The colour card says which colour profile the photo and the screen have, and whether XPV converts between them. A card is there only when the photo has something for it. Click a value, such as the file size, the date, a colour or the coordinates, to copy just that one; **Copy all** copies everything. **Edit details** turns the panel into a form with the fields File Explorer can edit, such as title, tags, rating, authors and date taken; **More details** adds lens, flash and others. It works in formats for which Windows can write them, among them JPEG, PNG and HEIC. XPV changes a copy and puts it in the photo's place only when that worked. The picture itself is not touched.

When a photo knows its place, the details show the coordinates, **Show map** and **Google Maps**. XPV goes online only for these buttons and only when you press them: the map comes from [OpenStreetMap](https://www.openstreetmap.org/copyright), whose server then learns the place of the photo and your internet address. The map is dark when XPV is dark and light when it is light. **Google Maps** opens the place on Google's site in your browser.

## Settings

The gear in the dock opens the settings: the background, the photo bar, the filmstrip, what the wheel does, the slideshow time, the buttons of the right-click menu and of the photo bar, the keyboard shortcuts, file types, colour matching, and whether XPV stays loaded. The bar, the menu, the gallery and the settings follow Windows' light or dark theme and accent colour.

Under **Menu and photo bar** you can move, remove and add buttons; many useful ones are left out at first, such as **Copy to folder**, **Zoom in** or **Set as desktop background**. **Keyboard shortcuts** shows every shortcut on a drawn keyboard and lets you change, clear or restore them.

**Window for a new photo** opens XPV fitted to the photo or where you left the last window, also maximized or in full screen. **Zoomed-in photos** sets how a photo looks above 100%: smooth, as sharp pixels, or **Automatic**, which is smooth at first and shows sharp pixels from 300%. **Memory** sets how much XPV may use for photos it decodes before you ask for them; **Custom** uses **Memory limit**. The whole program needs more than this limit for a moment while it decodes.

## File types

**Open photos with XPV** adds XPV to **Open with** and gives each photo format an icon with its name, for folders shown without thumbnails. An icon appears when XPV is the default app for the format, or when no app is. Choose default apps with **Open Windows settings**. Keep `XPV.Icons.dll` beside `XPV.exe`. [File types](xpv.md#file-types)

## Large photos

A large progressive JPEG first appears as a coarse 1/8-resolution picture and sharpens when the picture is complete. For large 4:2:0 ones, whose 1/4- or 1/8-resolution picture still covers the screen, XPV makes the complete picture itself, sooner than Windows and with the same result. The sharper picture fades in over 150 ms, also after zooming; with Windows animation effects turned off it appears at once.

For a huge JPEG, HEIC or TIFF, XPV decodes only the part you look at and keeps the parts you have seen until you open another photo. Other photos, and every PNG, are decoded whole at the first zoom.

## Speed, memory and disk

When you close XPV, nothing stays in the background. If you want the next photo to open faster, open the settings and switch on **Keep XPV ready**: one hidden copy then waits, with about 60 MB of memory and no CPU. It ends by itself after 30 minutes without use, in battery saver, when memory is short, and when you sign out. Before replacing or deleting the files, end it with `XPV.exe /?endspare`. [Details](xpv.md#ready-spare).

XPV keeps the small pictures of the gallery and the dock on this PC, in `%LOCALAPPDATA%\XPV\Pictures`, so that a folder you have opened before fills faster. A photo that was slow to open is kept there too, at the size of your screen, so that it opens faster the next time. These are copies of your photos and stay when you delete a photo, until the folder reaches 500 MB and a random quarter goes. Copies of photos that Windows encrypts and of those that are only in the cloud are not kept. To delete them all and keep none, switch off **Keep small pictures** in the settings.

[How it works](xpv.md#winui-3-window)
