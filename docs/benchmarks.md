# Benchmarks

[Overview](../README.md) · [Guide](guide.md) · [Formats](formats.md)

XPV against Microsoft Photos, 26 December 2026. All results are `MEASURED`: medians of 5 runs, with the lowest and highest in brackets.

## Time until the photo is on screen

| Photo | XPV, kept ready | XPV, first open | Microsoft Photos |
| --- | ---: | ---: | ---: |
| 12 MP JPEG | 87 ms (86–94) | 134 ms (133–146) | 626 ms (577–727) |
| 50 MP JPEG | 192 ms (191–211) | 200 ms (195–225) | 602 ms (584–707) |
| 100 MP progressive JPEG | 80 ms (70–80) | 140 ms (134–146) | 597 ms (583–705) |

*First open* is the normal state. *Kept ready* needs the switch **Keep XPV ready**, which is off by default since 30 December 2026: a hidden copy of XPV then waits for the next photo.

## Memory with the photo open

| Photo | XPV, kept ready | XPV, first open | Microsoft Photos |
| --- | ---: | ---: | ---: |
| 12 MP JPEG | 83 MB | 71 MB | 154 MB |
| 50 MP JPEG | 86 MB | 73 MB | 229 MB |
| 100 MP progressive JPEG | 92 MB | 80 MB | 524 MB |

## Processor time

| Photo | XPV, kept ready | XPV, first open | Microsoft Photos |
| --- | ---: | ---: | ---: |
| 12 MP JPEG | 391 ms | 359 ms | 1,594 ms |
| 50 MP JPEG | 516 ms | 453 ms | 1,672 ms |
| 100 MP progressive JPEG | 2,109 ms | 2,031 ms | 3,984 ms |

## Size

| App | Size |
| --- | ---: |
| XPV (graph root `3f5273ee`) | 3.6 MB, and 0.4 MB for Microsoft's bootstrap DLL |
| XPV, 31 December 2026 (graph root `56833b60`) | 5.4 MB, and 0.4 MB for the same DLL |
| Microsoft Photos | 527 MB installed |

XPV also needs the Windows App Runtime, which is not counted. The setup adds Microsoft's shared one; the [portable copy](xpv.md#portable-copy) has its files in its own folder, 65 MB in all, and starts as fast. The optional file type icons, `XPV.Icons.dll`, add 2.7 MB.

## Method

- PC: Ryzen 9 5900HS, 2560×1440 screen, Windows 11 build 26300.
- Apps: XPV graph root `492cf691`, Microsoft Photos 2608.1401.21.0.
- Each run started a new process. A script opened the photo, Photos through its registered file type, and watched the middle of the screen until the photo appeared. The apps took turns.
- Memory and processor time were read 2.5 seconds later.
- The photos were computer-made, one to a folder, and already in Windows' file cache.

## What to keep in mind

- One PC, three JPEG photos. Your times will differ.
- For the 100 MP photo, XPV's time is that of its first picture, at 1/8 of the size. It then sharpens.
- While it waits, the hidden copy uses about 60 MB of memory.
- Microsoft Photos was started without a waiting process of its own.
- XPV is not faster with every format. AVIF, JPEG XL, JPEG 2000 and some others miss our 100 ms target: [times by format](formats.md#support-and-speed).
- `NOT RUN`: other viewers in this round, a slow disk, a battery-powered PC. An [older comparison](https://github.com/MrxSiN/XPV/blob/v1.0.0/docs/handoff.md#no-opening-animation-and-a-second-comparison) includes ImageGlass.
