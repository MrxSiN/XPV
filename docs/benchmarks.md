# Benchmarks

[Overview](../README.md) · [Guide](guide.md) · [Formats](formats.md)

XPV against seven other photo viewers, 1 January 2027. All results are `MEASURED` unless marked. To measure XPV on your own PC, use [XPV-Benchmark](../benchmark/README.md).

## Time until the photo is visible

Time runs from the window appearing until the photo is visible; the time to start the program is not included.

XPV keeps its window hidden until the photo is drawn, so its Time is close to one refresh of the screen. Most of the other viewers show their window first and load the photo in it, so more of their work is inside the Time.

### 12 MP JPEG

| Viewer | Runs | Time, median | 95% within | Slowest | XPV is | Processor time | Peak memory |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XPV** | 20 | 7.0 ms | 11.6 ms | 13.1 ms |  | 1,055 ms | 168 MB |
| qimgv | 20 | 100 ms | 136 ms | 168 ms | 14× faster | 609 ms | 134 MB |
| IrfanView | 20 | 139 ms | 179 ms | 202 ms | 20× faster | 211 ms | 58 MB |
| FastStone | 20 | 165 ms | 177 ms | 203 ms | 24× faster | 680 ms | 95 MB |
| XnView MP | 20 | 179 ms | 222 ms | 260 ms | 26× faster | 375 ms | 124 MB |
| qView | 20 | 200 ms | 251 ms | 325 ms | 29× faster | 562 ms | 165 MB |
| ImageGlass | 20 | 287 ms | 408 ms | 423 ms | 41× faster | 805 ms | 264 MB |
| Microsoft Photos | 20 | 359 ms | 372 ms | 373 ms | 51× faster | 1,922 ms | 325 MB |

### 51 MP JPEG

| Viewer | Runs | Time, median | 95% within | Slowest | XPV is | Processor time | Peak memory |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XPV** | 20 | 5.7 ms | 8.8 ms | 9.8 ms |  | 3,047 ms | 277 MB |
| qimgv | 20 | 108 ms | 201 ms | 237 ms | 19× faster | 1,367 ms | 284 MB |
| ImageGlass | 20 | 302 ms | 324 ms | 423 ms | 53× faster | 2,859 ms | 665 MB |
| Microsoft Photos | 20 | 363 ms | 985 ms | 1,010 ms | 63× faster | 2,297 ms | 399 MB |
| IrfanView | 20 | 618 ms | 651 ms | 806 ms | 108× faster | 875 ms | 197 MB |
| XnView MP | 20 | 666 ms | 708 ms | 994 ms | 116× faster | 859 ms | 237 MB |
| FastStone | 20 | 748 ms | 789 ms | 931 ms | 130× faster | 1,203 ms | 76 MB |
| qView | 20 | 860 ms | 881 ms | 1,253 ms | 150× faster | 1,633 ms | 464 MB |

### 27 MP PNG

| Viewer | Runs | Time, median | 95% within | Slowest | XPV is | Processor time | Peak memory |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XPV** | 20 | 6.6 ms | 9.5 ms | 11.5 ms |  | 2,906 ms | 419 MB |
| qimgv | 20 | 101 ms | 126 ms | 130 ms | 15× faster | 1,148 ms | 191 MB |
| FastStone | 20 | 126 ms | 138 ms | 140 ms | 19× faster | 1,016 ms | 140 MB |
| ImageGlass | 20 | 291 ms | 309 ms | 310 ms | 44× faster | 1,016 ms | 417 MB |
| Microsoft Photos | 20 | 366 ms | 409 ms | 656 ms | 55× faster | 2,164 ms | 394 MB |
| qView | 20 | 596 ms | 606 ms | 621 ms | 90× faster | 1,062 ms | 382 MB |
| IrfanView | 20 | 635 ms | 647 ms | 668 ms | 96× faster | 844 ms | 100 MB |
| XnView MP | 20 | 641 ms | 650 ms | 674 ms | 97× faster | 844 ms | 167 MB |

### 123 MP progressive JPEG

| Viewer | Runs | Time, median | 95% within | Slowest | XPV is | Processor time | Peak memory |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| qimgv | 10 | 242 ms | 287 ms | 287 ms | 11× slower | 3,523 ms | 1,209 MB |
| ImageGlass | 10 | 2,133 ms | 2,216 ms | 2,216 ms | 1.3× slower | 5,984 ms | 1,662 MB |
| XnView MP | 10 | 2,285 ms | 2,320 ms | 2,320 ms | 1.2× slower | 2,461 ms | 1,133 MB |
| IrfanView | 10 | 2,331 ms | 2,352 ms | 2,352 ms | 1.2× slower | 2,438 ms | 1,118 MB |
| **XPV** | 10 | 2,705 ms | 2,757 ms | 2,757 ms |  | 13,062 ms | 467 MB |
| qView | 10 | 2,897 ms | 2,924 ms | 2,924 ms | 1.1× faster | 6,406 ms | 2,426 MB |
| Microsoft Photos | 10 | 4,098 ms | 7,767 ms | 7,767 ms | 2× faster | 6,266 ms | 1,003 MB |
| FastStone | 10 | 4,845 ms | 4,952 ms | 4,952 ms | 2× faster | 6,008 ms | 773 MB |

"XPV is" compares the medians. XPV's Time in the first three tables is one or two refreshes of the screen (6 ms each here), so the exact factor moves with a few milliseconds.

With the 123 MP photo XPV is behind most of the others: its window appears after 0.8 s, before the photo is ready. Its first picture then sharpens for about 5 seconds more, with about 41 s of processor time in all; the table counts to the first picture. qimgv, like XPV, keeps its window hidden while it loads, here for 2.5 s.

## Browsing

30 photos of 12 MP in one folder, the next-photo key pressed 12 times with a pause after each, 3 rounds: 36 steps for each viewer. From the key until the next photo is recognisable, and until the picture no longer changes.

| Viewer | Recognisable, median | 95% within | Slowest | Complete, median |
| --- | ---: | ---: | ---: | ---: |
| qimgv | 43 ms | 70 ms | 78 ms | 56 ms |
| ImageGlass | 47 ms | 117 ms | 122 ms | 47 ms |
| FastStone | 54 ms | 63 ms | 67 ms | 54 ms |
| qView | 57 ms | 71 ms | 106 ms | 107 ms |
| XnView MP | 63 ms | 116 ms | 133 ms | 63 ms |
| **XPV** | 104 ms | 178 ms | 198 ms | 244 ms |
| IrfanView | 131 ms | 148 ms | 159 ms | 131 ms |

XPV's next photo slides in, which is most of its time here. `NOT RUN`: Microsoft Photos, which did not go to the next photo when it was started this way; a held key.

## Zoom and pan

The 51 MP photo from fit to window to 100%, then dragged by 480 x 320 pixels: to a part not seen before, back, and there again. 5 rounds, medians. A drag starts 0.1 s after the mouse button goes down, which is in its numbers.

| Viewer | 100%, recognisable | 100%, complete | Drag, first movement: new part | Seen part | Longest gap in the drag: new part | Seen part |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| ImageGlass | 17 ms | 17 ms | 192 ms | 121 ms | 77 ms | 25 ms |
| qimgv | 20 ms | 20 ms | 142 ms | 125 ms | 134 ms | 25 ms |
| qView | 20 ms | 20 ms | 146 ms | 123 ms | 158 ms | 25 ms |
| FastStone | 47 ms | 47 ms | 133 ms | 121 ms | 121 ms | 14 ms |
| IrfanView | 104 ms | 104 ms | 241 ms | 223 ms | 12 ms | 21 ms |
| XnView MP | 124 ms | 124 ms | 251 ms | 350 ms | 111 ms | 110 ms |
| **XPV** | 211 ms | 392 ms | 133 ms | 134 ms | 19 ms | 19 ms |
| Microsoft Photos | 322 ms | 377 ms | 140 ms | 126 ms | 24 ms | 21 ms |

The longest gap is the longest time without a new picture until the photo is where the drag leaves it. Gaps of 0.1 s and more are visible as a stutter.

## Is every pixel right?

A lossless 4000 x 3000 PNG pattern at 100%, 2200 x 800 screen pixels compared with the file. Tolerance for "identical" is 0.

| Viewer | Identical pixels | Largest difference |
| --- | ---: | --- |
| ImageGlass, IrfanView, FastStone, XnView MP, qimgv | 100% | 0 |
| XPV | 94.1% | 1 of 255 |
| qView | 49.7% | Resampled at 100%, mean 6 |
| Microsoft Photos | 19% | Resampled, and converted to the screen's profile |

| | |
| --- | --- |
| Exactly 200% and 400% | XnView MP and Microsoft Photos reach both, FastStone 200%. `NOT RUN` at exact sizes for the others: their steps miss them (XPV and qView go to 195% and 381%) |
| Enlarging near 200% | XPV and FastStone smooth (linear), IrfanView smooth (cubic, a loose match), XnView MP and ImageGlass sharp squares. Not determined: qView, Microsoft Photos, qimgv |
| Enlarging near 400% | XPV and XnView MP sharp squares, FastStone smooth |
| Display P3 photo | XPV, ImageGlass and qView convert it to sRGB, Microsoft Photos and XnView MP to the screen's profile. FastStone, IrfanView and qimgv ignore the profile by default |

## Decoders alone

The whole picture to pixels in memory, without a window or a screen, one thread, 12 times each. This is a yardstick; XPV uses neither for JPEG and PNG.

| Photo | libjpeg-turbo 3.1.4.1, libpng for PNG (Pillow 12.3.0) | Windows' codecs (WIC) |
| --- | ---: | ---: |
| 12 MP JPEG | 41 ms (slowest 60) | 40 ms (slowest 126) |
| 51 MP JPEG | 385 ms (394) | 393 ms (410) |
| 27 MP PNG | 407 ms (419) | 296 ms (318) |
| 123 MP progressive JPEG | 1,839 ms (1,859) | 3,501 ms (3,553) |

## Method

- **PC:** Ryzen 9 5900HS, 39 GB of memory, GeForce RTX 3060 Laptop, 3440 x 1440 screen at 165 Hz and 100% scale, NVMe SSD, Windows 11 build 26300, plugged in, Balanced power plan.
- **Viewers:** XPV from this repository after v1.0.0 (`XPV.exe` SHA-256 `bc39b9ad…`), Microsoft Photos 2608.1401.21.0, ImageGlass 10.1.0.1221, IrfanView 4.76, FastStone 8.5, XnView MP 1.12.4, qView 7.1, qimgv 1.0.2, all 64-bit where there is one, with their own default settings.
- **State:** maximised and fitted to the window; FastStone in its usual full screen. Each run started a new program and ended it again. XPV started normally, without a waiting copy.
- **Clock:** the window counts when it is visible, not cloaked by Windows and larger than 200 x 200 pixels, looked for every 1 to 2 ms, seldom later (up to about 10 ms). The screen was recorded with Desktop Duplication. The photo counts as visible in the first picture that matches the finished one (correlation 0.9 or more, mean difference 24 of 255 or less). That can be a soft first picture, which then sharpens.
- **Order:** the viewers took turns. For the first three photos XPV was measured again afterwards, on the same PC and with the same files, because [a fault](xpv.md#the-window-waits-for-winuis-frame) that showed its window too early was fixed in between. Browsing, zoom and pixels were measured with the build before that, which differs only there.
- **Files:** in Windows' file cache. The 123 MP photo was a new copy each time, because Microsoft Photos and ImageGlass otherwise showed a stored picture or a loading page first. A test of XPV with files read from the disk showed no meaningful difference on this SSD.
- **Processor time** is that of all cores together, **peak memory** the largest working set.

| Photo | Size | Source |
| --- | --- | --- |
| 12 MP JPEG | 4000 x 2998, 3.0 MB | Saslonch, as below, made smaller |
| 51 MP JPEG | 8272 x 6200, 36.6 MB | [Saslonch da Sacun Gherdëina](https://commons.wikimedia.org/wiki/File:Saslonch_da_Sacun_Gherd%C3%ABina.jpg), Wikimedia Commons, CC BY-SA 3.0 |
| 27 MP PNG | 6000 x 4497, 43.8 MB | The same, made smaller |
| 123 MP progressive JPEG | 14575 x 8441, 47.4 MB | [Cosmic Cliffs](https://commons.wikimedia.org/wiki/File:NASA%E2%80%99s_Webb_Reveals_Cosmic_Cliffs,_Glittering_Landscape_of_Star_Birth.jpg), NASA, ESA, CSA, STScI, public domain |

`NOT RUN`: a second PC, another screen, a slow disk, battery power.
