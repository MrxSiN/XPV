# XPV guide

[Overview](../README.md) · [Formats](formats.md) · [Benchmarks](benchmarks.md)

## Open a photo

```powershell
& "$env:LOCALAPPDATA\Programs\XPV\XPV.exe" 'D:\Photos\photo.jpg'
```

In the portable copy, `XPV.exe` is in the folder you unpacked. You can also pass a photo by dragging it onto `XPV.exe`. The photo opens fitted to the window with its EXIF orientation applied, and small photos are not scaled up. Photos of up to 536 megapixels are accepted. Animated GIF, PNG and WebP files play. Of a multipage file only the first page is shown.

**F11** or **Alt+Enter** toggles fullscreen. **Esc** goes back to the gallery when the photo was opened from it, closes the settings or the gallery, leaves fullscreen, or closes the window. Opening `XPV.exe` without a photo shows the gallery. Network paths are rejected.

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
| `F` | Add the photo to your favourites or take it out |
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

Open `XPV.exe` itself, press `G`, or choose **Gallery** in the dock or the right-click menu to see many photos at once. The gallery shows whole photos in rows, each in its own shape, or squares. A click, `Enter` or `Space` opens a photo, which grows out of its place; going back shrinks it into its place again. With Windows' animation effects switched off nothing moves. `Esc` goes back to the photo that was open, or closes XPV when it was opened without one. Quick photos appear first, very large ones follow.

The address bar at the top shows where you are, beside **Back**, **Forward** and **Up**:

- Click a part of the path to go there, or the arrow after it to pick one of the folders inside it. The house goes to all photos; the arrow after it lists your gallery folders and the drives.
- Click the empty part, or press `Ctrl+L`, `Alt+D` or `F4`, to type or paste an address. XPV suggests folders while you type. A name without a drive starts in the folder shown, and the path of a file opens its folder. `Esc` leaves the address as it was.

Below it are the folder's name, the folders inside it as buttons, and the number of photos. When there are folders inside, choose beside the number whether their photos are shown too: **This folder only** or **With folders inside**. The bar at the bottom has **Sort**, **Group**, **Filter**, the view and size, and **More**. In a narrow window some of these move under **More**.

- **Sort** by name, date taken (date changed when a photo has none), date modified, size, type, dimensions or rating.
- **Group** by folder, date (by month, or by day within one month), type or rating.
- `Ctrl+F` searches file names, ignoring capitals and accents. **Filter** by format, favourites or stars. `Esc` clears.
- `Alt+Left`, `Alt+Right`, `Alt+Up`, `Backspace` (back) and the mouse's side buttons move between folders.
- **More** pins the folder to the pane, and finds identical files. It deletes nothing by itself.

The viewer's next and previous photo follow what the gallery shows. Changes in the folder appear by themselves.

The pane on the left goes to the folder of the photo, to all photos, to pinned folders, or to one of your gallery folders and the folders inside it. **Add folder** adds one. To take one out, choose it and press the minus beside its name; its files stay where they are. At first the list holds Windows' Pictures folder, which can be removed too. Drag the pane's edge to make it wider, or focus the edge and use the arrow keys. In a narrow window the pane shrinks to icons.

### Select several photos

Hold `Ctrl` and click photos, or click the circle in a photo's corner. `Shift`+click selects a run, `Ctrl+A` everything, `Esc` clears. On a touch screen press and hold. While something is selected a click selects and `Enter` opens.

While photos are selected the bar at the bottom copies, moves, renames, favourites, rates and deletes the selection, and can be cancelled while it works. The right-click menu has the same commands. These gallery keys are fixed; **Keyboard shortcuts** does not change them:

| Input | Action on the selected photos, or on the focused one |
| --- | --- |
| `Space` | Select, once something is selected |
| `Ctrl+C`, `Ctrl+X` | Copy or cut the files, to paste in File Explorer |
| `Delete` | Move to the Recycle Bin, after a question. Where there is none, XPV asks again before it deletes for good |
| `F2` | Rename with a pattern: `{name}`, `{n}`, `{n:3}`, `{date}`. The ending stays. `Ctrl+Z` undoes the last rename |
| `F` | Favourite. Favourites are XPV's own list on this PC |
| `0` to `5` | Stars, written into the photo so that other programs see them. JPEG and PNG can hold them; XPV says so when a photo cannot |

If a name is taken where you copy or move to, XPV asks once: keep both, skip, or replace. With thousands of photos a move or copy can take some seconds to start.

## Photo details

**Photo details** (`Ctrl+I`) is a panel of cards: a chart of the photo's light and its five main colours, size and shape, the day it was taken on a calendar leaf, camera and exposure, rating and words, file, colour, and place. The colour card says which colour profile the photo and the screen have, and whether XPV converts between them. A card is there only when the photo has something for it. Click a value, such as the file size, the date, a colour or the coordinates, to copy just that one; **Copy all** copies everything. **Edit details** turns the panel into a form with the fields File Explorer can edit, such as title, tags, rating, authors and date taken; **More details** adds lens, flash and others. It works in formats for which Windows can write them, among them JPEG, PNG and HEIC. XPV changes a copy and puts it in the photo's place only when that worked. The picture itself is not touched.

When a photo knows its place, the details show the coordinates, **Show map** and **Google Maps**. XPV goes online only for these buttons and only when you press them: the map comes from [OpenStreetMap](https://www.openstreetmap.org/copyright), whose server then learns the place of the photo and your internet address. The map is dark when XPV is dark and light when it is light. **Google Maps** opens the place on Google's site in your browser.

## Settings

The gear in the dock or `Ctrl+,` opens the settings. A list at the left has Appearance, Browsing, Filmstrip, Menu and photo bar, Keyboard shortcuts, Colour, Performance and storage, File types and About; in a narrow window it shrinks to icons, then moves to the top. **Search** (`Ctrl+F`) shows matching settings of every category. **Reset** puts one category back, with **Undo**. **About** can save the settings to a file and take them from one; gallery folders are included only when you tick the box, and a file XPV cannot read changes nothing. The bar, the menu, the gallery and the settings follow Windows' light or dark theme and accent colour.

**Menu and photo bar:** the preview is the editor. Drag items in it, from **Available** into it, or out of it to remove them; or `Tab` to an item, press `Space`, move it with the arrows and press `Space` again. `Delete` removes, `T` shows or hides the name, `Ctrl+Z` undoes the last change. The photo bar can have separators and flexible spaces, the menu separators and one **More** submenu.

**Filmstrip:** the small pictures can sit at the bottom, top, left or right. Choose their size and spacing, how much of the window they may take, when they hide, and whether they cover the photo or get their own space. At a side, `Up` and `Down` move along them. A slideshow hides them.

**Keyboard shortcuts** shows every shortcut on a drawn keyboard and lets you change, clear or restore them. When a key is taken, XPV asks before it moves it.

**Window for a new photo** opens XPV fitted to the photo or where you left the last window, also maximized or in full screen. **Zoomed-in photos** sets how a photo looks above 100%: smooth, as sharp pixels, or **Automatic**, which is smooth at first and shows sharp pixels from 300%. **Memory** sets how much XPV may use for photos it decodes before you ask for them; **Custom** uses **Memory limit**. The whole program needs more than this limit for a moment while it decodes.

## File types

**Open photos with XPV** adds XPV to **Open with** and gives each photo format an icon with its name, for folders shown without thumbnails. An icon appears when XPV is the default app for the format, or when no app is. Choose default apps with **Open Windows settings**. Keep `XPV.Icons.dll` beside `XPV.exe`. Before you move or delete a portable copy, switch **Open photos with XPV** off. [File types](xpv.md#file-types)

## Large photos

A large progressive JPEG first appears as a coarse 1/8-resolution picture and sharpens when the picture is complete. For large 4:2:0 ones, whose 1/4- or 1/8-resolution picture still covers the screen, XPV makes the complete picture itself, sooner than Windows and with the same result. The sharper picture fades in over 150 ms, also after zooming; with Windows animation effects turned off it appears at once.

For a huge JPEG, HEIC or TIFF, XPV decodes only the part you look at and keeps the parts you have seen until you open another photo. Other photos, and every PNG, are decoded whole at the first zoom.

## Speed, memory and disk

When you close XPV, nothing stays in the background. If you want the next photo to open faster, open the settings and switch on **Keep XPV ready**: one hidden copy then waits, with about 60 MB of memory and no CPU. It ends by itself after 30 minutes without use, in battery saver, when memory is short, and when you sign out. Before replacing or deleting the files, end it with `XPV.exe /?endspare`. [Details](xpv.md#ready-spare).

The window appears with the photo already in it. [XPV-Benchmark](../benchmark/README.md) measures how fast that is on your PC; the [comparison](benchmarks.md) has our numbers.

XPV keeps the small pictures of the gallery and the dock on this PC, in `%LOCALAPPDATA%\XPV\Pictures`, so that a folder you have opened before fills faster. A photo that was slow to open is kept there too, at the size of your screen, so that it opens faster the next time. Their size, date taken and rating are kept as well. These are copies of your photos and stay when you delete a photo. You choose how much space they may use, 500 MB at first; the longest unused go first. Nothing is kept of photos that Windows encrypts or that are only in the cloud. To delete everything and keep none, switch off **Keep small pictures** in the settings; **Clear now** only empties it.

[How it works](xpv.md#winui-3-window)
