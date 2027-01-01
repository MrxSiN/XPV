# Measure XPV on your PC

`XPV-Benchmark.exe` opens three photos in XPV, 20 times each, and writes how long XPV's window was on the screen before the photo was visible in it. It takes about 3 minutes.

## Run it

1. Download this folder: on the [main page](https://github.com/MrxSiN/XPV) choose **Code**, then **Download ZIP**, and unpack it. `XPV-Benchmark.exe` and `photos` must stay together. Install XPV, or put both beside a portable `XPV.exe`. To test another copy, drop its `XPV.exe` on `XPV-Benchmark.exe`.
2. In the settings of XPV, switch off **Keep XPV ready** if you had switched it on.
3. Plug the PC in, close other programs, start `XPV-Benchmark.exe` and choose **OK**.
4. Leave the mouse and the keyboard alone until the result opens. Hold `Esc` to stop early.

The result is a text file beside the program. It names your Windows build, processor, memory, graphics card, screen and whether the PC was plugged in, so that results can be compared. It holds no user name, no folder and no serial number, and nothing is sent anywhere. To share it, paste it into a [new issue](https://github.com/MrxSiN/XPV/issues/new).

## What it measures

| Column | Meaning |
| --- | --- |
| Time ms (median) | From XPV's window appearing on the screen until the photo is visible in it. Half of the runs were faster, half slower |
| 95% within ms | 95 of 100 runs were at least this fast |
| Slowest, fastest | The worst and the best run |
| Processor time ms | Work of all processor cores together, until 1.5 seconds after the photo appeared; the median |
| Peak memory MB | The most memory XPV used at once: the median, and the highest of all runs |

Time runs from the window appearing until the photo is visible; the time to start the program is not included.

Every single Time is listed below the table.

## How it works

- Each run starts a new XPV and closes it again. The three photos take turns. One more opening of each comes first and is not counted, so that the files are in Windows' file cache.
- The photos have a pink square in the middle. The clock starts when XPV's window is really on the screen: XPV keeps it hidden until the photo is drawn. The program then watches the middle of the window, and the clock stops when the square is there. Large photos sharpen a moment later; that is not in the time.
- **Precision:** a screen shows a new picture 60 to 240 times a second, and Time is exact to one of these steps: 17 ms at 60 Hz, 6 ms at 165 Hz. A Time below one step means that the photo came with the window or with the next picture of the screen.
- It changes no settings and ends only the copies of XPV that it started.
- Compare results only with the same method version, which the result names.

The three photos, 12, 24 and 50 megapixels, are cut from [Cosmic Cliffs](https://commons.wikimedia.org/wiki/File:NASA%E2%80%99s_Webb_Reveals_Cosmic_Cliffs,_Glittering_Landscape_of_Star_Birth.jpg) by NASA, ESA, CSA and STScI, which is in the public domain. The program is written in XAX like XPV itself; its source is [`tools/xpv-benchmark.batch`](../tools/xpv-benchmark.batch), and [the notes](../docs/xpv.md#benchmark) say how to build it.
