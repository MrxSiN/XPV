# XPV viewer internals

[Overview](../README.md) · [Guide](guide.md) · [Formats](formats.md) · [Benchmarks](benchmarks.md)

Reference for `graph/XPV.xax`. Batches cannot carry comments, so its limits and memory offsets are named here.

## Limits

| Name | Value | Meaning |
| --- | --- | --- |
| `max_source_side` | 65535 | Longest side accepted, in pixels |
| `max_source_pixels` | 536870912 | Most pixels accepted (2^29), checked before any pixel decode |
| `max_dib_bytes` | 2147483647 | Largest decoded bitmap |
| `max_path_units` | 1700 | Path buffer in UTF-16 units, so 1699 plus the terminator |
| `decode_grace_ms` | 150 | Time a decode may take before the "Opening" window appears |
| `opening_client_width`, `opening_client_height` | 800, 600 | Size of the "Opening" window |
| `min_client_width`, `min_client_height` | 320, 240 | Smallest initial window |

An image over the source limit exits with `0x88982F51`.

## Resolution

Every format uses the same path. The decoded size is the largest fit inside the primary screen, never enlarged. The codec scales while decoding, so memory follows the screen size where the format allows it. The window then shows that bitmap at 100% or smaller. Zooming decodes the visible source rectangle on demand (below).

## Decode thread

A worker thread decodes with its own memory page and COM apartment. It copies its input from a shared record and writes the result there. The UI thread reads the result only after the thread handle is signaled. Closing the window during a decode ends the process without waiting for the codec.

| Block | Offsets |
| --- | --- |
| Shared record | 0 bitmap, 8 width and height, 16 HRESULT, 24 box, 512 path |
| Worker view | 8 stream of a file converted by XPV, 16 factory, 24 box then decoder, 32 frame, 40 scaler, 48 converter, 56 cache, 64 rotator, 72 metadata reader, 136–159 variant, 176–223 metadata query, 256–287 GUIDs, 288 and 292 size, 320–359 bitmap header, 368 pixel pointer, 376 bitmap, 384 size, 392 HRESULT, 400 orientation, 512 path |
| UI view | 0 argument count, 8 argument pointer, 24 box, 256 work area or error text, 272 frame, 288 class name, 320 caption, 336 "Opening ", 352 thread handle, 360 window, 368–383 window rectangle, 384–407 result copy, 416–431 rectangle as shown, 432–447 current rectangle, 512 path prefix, 520 full path |

EXIF orientations 2–8 map to WIC transforms 8, 2, 16, 11, 1, 9 and 3. Other literals in the graph are Windows SDK constants.

## Formats

`formats.json` lists every format that was tried, with what is known to be missing. Windows' codecs decode most of them. Before the decoder is made, `native_stream` reads the start of the file. A QOI file is decoded to a 32-bit bitmap in memory. For an icon or cursor file, a one-image file with the best entry is made: the largest area, then for icons the most bits per pixel. An entry that is a PNG is passed on as that PNG, because Windows accepts it inside an icon only with 8-bit colour and alpha. Windows would show the first entry. The result is an `IStream` that owns its memory and that WIC opens in place of the file, so scaling, zoom and full detail work as for any other format. Everything else, and a file that is refused here, is opened by Windows as before.

`xpv-winui-more-formats` adds to `native_stream`:

- TGA, PCX, PNM and PAM, and DDS files are decoded to the same kind of 32-bit bitmap. TGA has no signature, so it is tried last and every header field must make sense.
- An Apple icon gives its largest PNG entry as it is, or its largest run-length entry as a bitmap with its mask.
- A camera raw file gives the largest JPEG found through its directories, or, when that is too small, in its first 512 KB. A TIFF counts as raw only when it has a colour filter array, linear raw, a raw compression, a DNG version or a camera maker's magic number, so ordinary TIFF files are not affected. The JPEG is used when both its sides are at least 60% of the raw picture's. The raw file's orientation is put in front of it as an EXIF segment.

| Name | Value | Meaning |
| --- | --- | --- |
| `NATIVE_BYTES` | 805306368 | Most memory for a picture decoded by XPV, 201 megapixels. The source limits apply as well |
| `ICO_BYTES` | 67108864 | Largest icon entry, Apple icon entry, or JPEG inside a raw file |
| `SCAN_BYTES` | 524288 | Part of a raw file searched for a JPEG that no directory names |
| `ROW_BYTES` | 262144 | Longest packed row. DDS pictures are at most 16384 wide |
| `NIN_SIZE`, `NOUT_SIZE` | 65536, 65536 | Bytes read, and pixels written, at a time |

`xpv-winui-raster` adds eight older or simpler formats. Each is recognised by its first bytes, never by its name, and is decoded to the same 32-bit bitmap:

- Photoshop PSD and PSB: the merged picture that Photoshop stores beside the layers, plain or run-length, 1, 8 and 16 bits; gray, indexed, RGB, CMYK (without its profile) and duotone (as gray). Its transparency is ignored. Lab, multichannel, 32-bit and zip-compressed files are refused. A file saved without the compatibility option has a white merged picture.
- Radiance HDR and PFM: values up to 1.0 are shown with the sRGB curve and brighter ones are fitted to white by the [tone curve](#colour), or clipped when it is off. The rows of a PFM file are shared between threads like those of a raw TGA file. XYZE files and turned Radiance pictures are refused.
- SGI, Sun raster and Amiga IFF (ILBM and PBM; palette, half-brite, HAM6, HAM8 and 24 bit), WBMP and XBM. WBMP has no signature, so its size must fit the file exactly.
- The Amiga planes are turned into pixels eight at a time with a table that takes the place of `TONE`. The three tables for the sRGB curve are at `TONE` 860160, `TLIM` 868352 and `TEXP` 868864 in the decoder's view.

`xpv-winui-jpeg2000` adds JPEG 2000 and spreads the work over threads:

- JPEG 2000 is read from a JP2 file, a bare codestream or an Apple icon entry: both wavelets, all progression orders and code-block styles, layers, precincts, tiles, palettes, subsampling, up to 16 bits and 4 components. Regions of interest, changed progression orders, packed packet headers, high-throughput files and files that end early are refused. Values with more than 8 bits are scaled down. A component without a sample in a tile counts as zeros there.
- Every JPEG 2000 thread reserves its own 8 GiB address range and commits only what it needs. Code blocks, wavelets and output rows are shared between threads; from `MANY_TILES` tiles on, each thread decodes whole tiles from its own copy of the file.
- Raw TGA, binary PNM and DDS have rows of a fixed size, so each thread reopens the file and decodes its share. If a thread fails, the rows are decoded again on one thread.
- For QOI, PCX, text PNM and run-length TGA four threads only make the memory of the output present.

| Name | Value | Meaning |
| --- | --- | --- |
| `WORKERS`, `TOUCHERS` | 16, 4 | Most decoding threads, never more than there are logical processors; threads that make output memory present |
| `MANY_TILES` | 8 | Tiles from which each thread decodes whole tiles |
| `COPIES` | 1073741824 | Most memory for the threads' copies of a JPEG 2000 file; fewer threads are used above it |
| `FILE_MAX` | 536870912 | Largest JPEG 2000 file |
| `PLANES_MAX` | 1610612736 | Most memory for decoded JPEG 2000 components, 32 bits a value |
| `ARENA`, `ARENA_END` | 33554432, 1073741824 | Range offsets of the block, precinct and tile records |
| `LINES`, `FILE`, `PLANES` | 12582912, 1073741824, 2147483648 | Range offsets of a thread's rows, the file and the components |

`xpv-winui-tiff-gif` adds the common TIFF files and GIF, decoded by up to `WORKERS` threads that each have their own address range:

- TIFF: the first page, uncompressed, LZW, Deflate or PackBits, with or without row differences, in strips or tiles, either byte order. The samples have 8 bits: gray, inverted gray, palette, RGB, or RGB with straight alpha. Each thread reopens the file and decodes its share of the strips or tiles.
- GIF: the first frame, with its transparency and interlacing. A decoder can start only at a clear code, so the code data is first searched for those, and each thread decodes the codes between some of them.
- Everything else goes to Windows as before: other bit depths, CMYK, JPEG and fax compression, separate planes, premultiplied or unknown alpha, an orientation other than upright, and any file that is damaged. So does a picture above `FEW` pixels with fewer than 4 compressed strips, tiles or stretches, because one thread is slower than Windows' codec.

`xpv-winui-exr` adds OpenEXR, which Windows cannot open. XPV shows the data window of the first part, at full size. It takes the channels R, G, B and A or Y without a layer name, or else those of the first layer that has a colour. Halves and floats become 16-bit linear light, are divided by alpha, clipped at 1.0 and turned into sRGB; the file's own primaries are not used. Blocks are independent, so up to 16 threads take turns. Every block must be where the list says and name its own line or tile, and must give exactly the bytes its size needs. Whole-number colours, subsampled channels, deep data, B44's second curve and the compressions DWAA, DWAB, HTJ2K and Zstandard are refused.

| Name | Value | Meaning |
| --- | --- | --- |
| `E_HEADERS`, `E_CHANNELS` | 16777216, 1024 | Most bytes of headers, most channels |
| `CHUNK_MAX` | 268435456 | Most bytes of an unpacked block |
| 1400–1527 | | State of the decoder in its address range: list, channels, columns of b, g, r and a |
| 1048576, 1179648, 1245184 | | Light and sRGB byte for each half, and the tone table, shared by copying |
| 16777216–17825791 | | PIZ: code lengths, symbols, table for 14 bits, value table |
| 3221225472 | | The unpacked block |

`xpv-winui-bigtiff` adds BigTIFF, which Windows cannot open. The same decoder reads its 64-bit directory; strips and tiles may lie up to `CHUNK_AT` bytes into the file. What that decoder leaves to Windows, such as 16-bit samples, JPEG, fax or a turned picture, gets a classic directory instead: the file is copied to memory, the first directory is written behind it with 32-bit numbers, and Windows' codec reads the copy. Other directories and XMP are left out. This needs a file of at most `CLASSIC_MAX` bytes. Every offset, count and size is checked against the file first.

| Name | Value | Meaning |
| --- | --- | --- |
| `NWIDE` | 232 | View offset: the file is a BigTIFF |
| `CHUNK_AT` | 68719476736 | Offsets of strips and tiles are below this; the list holds the offset in 36 bits and the size in 28 |
| `CLASSIC_MAX`, `EXTRA_MAX`, `ITEMS_MAX` | 805306368, 67108864, 8388608 | Largest file to copy, most bytes for its new directory, most values of an entry |
| `LIST_MAX` | 32768 | Most strips, tiles or GIF stretches |
| `CHUNK_MAX`, `G_PLANE` | 268435456 | Most bytes of one strip or tile, packed or unpacked; most pixels of a GIF |
| `FEW` | 2097152 | Pixels above which a file that cannot be split is left to Windows |
| `T_W`–`T_LINE`, `G_W`–`G_LACE` | 1024–1120, 1128–1176 | Range offsets of the TIFF and GIF numbers |
| `G_MADE`, `T_PAL` | 1280, 2048 | Pixels made by each thread; 256 palette pixels |
| `X_ROW`, `X_LIST` | 65536, 1048576 | One output row; the strips, tiles or stretches |
| `X_TAB`, `X_ONE` | 2097152, 2162688 | LZW strings; the 256 strings of one byte |
| `D_LIT`–`D_COUNT` | 2228224–2273280 | Deflate tables, code lengths, symbols and counts |
| `X_IN`, `X_OUT`, `G_PLANES` | 1073741824, 2147483648, 3221225472 | Packed data; unpacked data; the GIF pixels of each thread |

`xpv-winui-png` decodes large PNG files on several threads. The data of a PNG is one deflate stream, and both unpacking and the row filters need what came before, so the work is split in two steps:

- The data is cut into up to `STRETCHES` parts. Each thread searches its part for the start of a deflate block with its own codes and unpacks from there. Bytes that would come from the 32 KB before the part are kept as references. Once the part before is known, they are replaced. Every part must end exactly where the next one starts, so a false start cannot give a wrong picture. When a start fails within its first 32768 values, the search goes on behind it; a later failure makes the file go to Windows.
- The filters are undone in bands of `P_BAND` rows. A thread follows `P_PIECE` pixels behind the one that does the band above.
- Accepted: 8 bits a value without interlacing: gray, RGB, palette, gray with alpha and RGBA, with transparency for palettes. Left to Windows: 16-bit, 1-, 2- and 4-bit and interlaced files, a transparent colour in gray or RGB, data that starts with a stored or fixed-code block (fast encoders write those, and they cannot be split), pictures below `PNG_LEAST` pixels, computers with fewer than 4 processors, and damaged data.
- The threads read the file together, each its share, into the main range. Then the main thread lists the data chunks, at most `LIST_MAX`, and each thread copies what it needs through that list.
- While the process is younger than `START_SPAN`, files with less than 8 bits a pixel are left to Windows, and the decoder uses at most three quarters of the processors.
- Checksums, gamma, colour and orientation chunks are ignored. Windows ignores them too, except that it leaves the last rows black when the checksum of the pixel data is wrong; XPV shows them.

| Name | Value | Meaning |
| --- | --- | --- |
| `PNG_LEAST` | 4194304 | Pixels below which Windows is as fast |
| `START_SPAN` | 1500000 | 150 ms, in units of 100 ns |
| `P_MOST` | 150994944 | Most bytes of unpacked data |
| `P_SEARCH` | 1048576 | Bytes searched for the start of a block |
| `STRETCHES`, `P_BAND`, `P_PIECE` | 48, 4, 256 | Parts of the data; rows of a band; pixels of a piece |
| `P_W`–`P_SIZE` | 1200–1383 | Range offsets of the PNG numbers, the two counters, the file, its size, the chunk used last and the length of the list |
| `P_LEFT`, `P_DONE` | 1920, 8192 | Threads that are done with the values of others; progress of the last 32 bands |
| `P_START`–`P_STATE` | 16384–20479 | Start, end, length, place and state of each part |
| `P_HELD`, `P_READ` | 20480, 20544 | The two parts whose byte tables a thread holds; threads that have read their share |
| `P_KRAFT`–`P_SMALL` | 2359296–2367680 | Tables for the block search |
| `P_TAILS`, `P_KNOWN` | 16777216, 33554432 | Last 32768 values of each part; the byte for each value |
| `P_RING`, `P_WORK` | 3221225472 | Last rows of the last 32 bands, in the main range; a thread's rows, in its own |

A QOI file is refused when its data ends early, or when its channel or colour space byte is not one the format defines. The decode cannot be stopped halfway; closing the window ends the process without waiting for it.

| Format work area offset | Content |
| --- | --- |
| 0–64 | File handle, read position and end, last pixel, output position and limit, bytes read, stream, output memory |
| 256–393 | Bitmap header (`BITMAPV5HEADER`), or the one-image icon header |
| 1024 | The 64 pixels seen last, by hash |
| 2048, 4096 | Channel differences by opcode, and by the second byte of a luma opcode |
| 65528, 65536 | Unread bytes kept from the last read; input |
| 196608 | Output |
| 72–224 | Error flag, file size, picture size, alpha mask, run state, random-access position, byte order, best JPEG found, raw size, orientation, open directories |
| 400–719 | Helper threads: job page, 16 handles, their error flags, and which decoder handles the rows, its numbers, row size and data position |
| 8192, 9216 | Palette, 256 pixels; offsets of up to 32 directories |
| 9472–9983 | Block formats: end points, weights, colours, alphas, indices |
| 266240 | One packed row |
| 532480 | Pixels of one row, or of four rows 65536 bytes apart |
| 798720–803487 | BC7 partitions, modes and powers of two |

`xpv-winui-heic` adds XPV's own HEIC decoder, so these files no longer need Windows' HEVC codec. It takes still pictures with 8 bits a sample and 4:2:0 chroma, as one item or as a grid of equal tiles, turned or mirrored. The colours follow the file's `nclx` box, or else the stream, with the matrices BT.601, BT.709 and BT.2020 in full or limited range. Up to 16 threads each reopen the file and take tiles in turn, the largest first. Anything else goes to Windows as before: 10 bits, other chroma, several slices or scaling lists, alpha, a clean aperture, overlays, sequences and damaged files. So does a picture above `HEIC_FEW` pixels with fewer than 4 tiles.

For a page, `native_page` gets the size of the box and gives the pixels in the size shown; the stream then only tells WIC the size of the whole. If the picture is shown at half its size or less, HEIC tiles are written at half size, each pixel the mean of 4. `area_fit` then makes the size shown, for every format that XPV decodes itself: each new pixel is the mean of the area it covers, shared between threads, `S_ROWS` rows at a time. `decode_pipeline` skips Windows' scaler when the sizes are already equal. A quarter turn on screen swaps the sides of the box. Full detail still uses `native_stream` and gets every pixel.

`xpv-winui-few` makes these decoders faster without changing what they accept:

- PNG, TIFF and OpenEXR also write half-size pictures for a page (`half_will_do`), each pixel the mean of 4. Strips with an odd number of rows are taken in pairs, so that both rows of a mean are in one thread.
- Threads take strips, tiles and blocks from one shared counter.
- While the process is younger than `START_SPAN`, WinUI is still making the window. `hands` then gives the decoder half the processors, and its threads run below normal priority (`gently`). Otherwise the decoder delays the window by about 16 ms.
- Functions have at most three parameters of their own. The others are stored at `FEW_ARGS` before the call, because XAX keeps nothing in registers in larger functions ([issue 520](https://github.com/MrxSiN/XAX/issues/520)).

| Name | Value | Meaning |
| --- | --- | --- |
| `SHARE` | 4 | Eighths of the processors used while the window is being made |
| `FEW_ARGS` | 7168 | Parameters after the third |
| `J_AGES` | 7400 | Start time of the process and the time now |
| `T_NEXT` | 1384 | The shared counter |

`xpv-winui-webp` adds XPV's own decoder for lossy WebP pictures and makes less work of others:

- WebP follows RFC 6386 and gives the same pixels as libwebp. One thread reads the modes of all macroblocks from the first partition and one the coefficients. The others, `V_CREW` in all, predict, add and filter one row of macroblocks each, 8 macroblocks behind the row above. A row leaves its last 9 lines to the row below, because the filter still changes them. A page at half size or less gets the mean of 4 luma pixels with the chroma as it is. Lossless, transparent and animated files and those with an EXIF turn go to Windows as before.
- JPEG 2000 leaves out the finest resolutions (`J_LESS`) when the smaller picture still covers the box, so their blocks are neither decoded nor counted. Full detail still uses all of them.
- PCX, HDR and IFF make rows in small loops, WBMP and XBM two pixels at a time. A picture whose alpha is opaque everywhere is also scaled by `area_fit` for a page.

| Name | Value | Meaning |
| --- | --- | --- |
| `V_CREW` | 7 | Most threads for a WebP picture; more slow the one that reads coefficients |
| `V_MOST` | 268435456 | Largest WebP file |
| 1400–1720, 2048–2720 | | WebP: size, header fields, bit reader; steps, filter limits and partitions |
| `V_PR`, `V_BM` | 36864, 8192 | Probabilities by kind, place and neighbours; of the modes of 4x4 blocks |
| `V_DONEP`, `V_DONEF` | 16384, 20480 | Progress of the last 64 rows: predicted and filtered |
| `V_MODES`, `V_TOKS` | 268435456, 4294967296 | Modes and coefficients of all macroblocks |
| `V_TOPS`, `V_TAILS` | 3221225472, 3288334336 | Rings of 32 rows: unfiltered last lines, and the 9 luma and 5 chroma lines handed down |
| `V_ROW` | 2147483648 | A thread's row in work |
| `J_LESS`, `J_SX`, `J_SY` | 552, 560, 568 | JPEG 2000: resolutions left out, first column and row of the picture made |
| `NPAIR` | 9216 | Two pixels for each pair of bits |

`xpv-winui-lossless` adds lossless and transparent WebP pictures and makes PCX and QOI faster. Animated and turned WebP files still go to Windows.

- WebP lossless: one thread reads the codes and up to `VL_CREW` others undo the transforms, one row each. The codes are read from a copy of the file with the bits of each 4 bytes reversed, through a table of `VL_ROOT` bits and a second one for longer codes. A lossy file with an alpha plane uses the same code for that plane.
- PCX: a picture with at least 2 megapixels, on 4 or more processors, is cut into parts that are counted first, so each thread knows which rows its bytes make.

| Name | Value | Meaning |
| --- | --- | --- |
| `VL_GMAX` | 4096 | Most groups of codes; libwebp writes at most 2600 |
| `VL_ROOT`, `VL_CREW` | 8, 3 | Bits of the first code table; most threads for the transforms |
| `VL_TAB` | 1342177280 | Code tables, at most 512 MB |
| 8192–9120, `VL_LENS` | 12288 | Lossless WebP: state; code lengths |
| `VL_PAL`, `VL_CACHE` | 24576, 28672 | 256 colours; 2048 recent colours |
| `VL_DONEP`, `VL_DONEF` | 36864, 37376 | Progress of the last 64 rows: predicted, written |
| `VL_GRP`, `VL_CL` | 40960, 303104 | Table addresses of the groups; table of the code lengths |
| 1048576–1572864 | | A worker's rows |
| `VL_RAW`, `VL_IN` | 268435456, 805306368 | The file, and its reversed copy |
| `VL_PRD`, `VL_CRS`, `VL_META` | 2147483648, 2214592512, 2281701376 | Predictor, colour and group pictures |
| `VL_PIX`, `VL_A` | 3221225472, 4294967296 | Pixels before the transforms; alpha plane |
| `VL_P`, `VL_F` | 5368709120, 5385486336 | Rings of 64 rows: predicted, finished |
| `Q_MOST`, `Q_EDGE` | 536870912, 65536 | PCX: largest file, and lines together, for the parts; bytes behind a part searched for its end |
| 1400–1504, `Q_COUNT`, `Q_PAL` | 2048, 16384 | PCX: header fields; bytes made by each part; colours |
| `QSEEN`, `QFROM`, `V_ALPHA` | 7168, 7240, 1544 | QOI: colours seen, start; WebP: alpha present |

| Name | Value | Meaning |
| --- | --- | --- |
| `HEIC_FEW` | 2097152 | Most pixels of a picture with fewer than 4 tiles |
| `H_MOST` | 4096 | Most tiles |
| `S_ROWS` | 16 | Rows a thread scales at a time |
| `NBOX`, `NHALF` | 7000, 7008 | Decoder view: the box; address, width and height of the made picture, then the size of the whole |
| `PAGE_TURN` | 3568 | Quarter turns, in the page behind the path |

## WinUI 3 window

`transactions/xpv.batch` and `transactions/xpv-safe-decode.batch` hold the icon, argument and path checks, the decoder, the decode thread body, the fit function and the failure box. They also hold the original Win32 window, which `transactions/xpv-winui.batch` replaces together with the entry point. Each later transaction is rooted at the one before: `-controls` (photo before window, natural size, window sizing, keyboard), `-zoom` (zoom, pan, full detail), `-limit` (raises `max_source_pixels` from 2^28), `-pan` (skips detail decodes that would show nothing new), `-preview` (first-pass preview of progressive JPEGs), `-parallel` (moves it to its own thread), `-preview-fast` (faster preview decoder), `-startup` (no opening animation), `-icon` (window icon and title bar theme), `-spare` (ready spare and its menu), `-fade` (cross-fade from a softer picture to a sharper one), `-eighth` and `-quarter` (complete screen-sized picture of a very large progressive JPEG without the Windows decode), `-formats`, `-more-formats` and `-jpeg2000` (formats decoded by XPV), `-fullscreen` (window placement and held keys) and `-touch` (touch, pen and the photo's name for screen readers), `-tiff-gif` and `-png` (more formats decoded by XPV), and `-jpeg-threads` (large progressive JPEGs on three threads). [Build commands](../README.md#for-developers)

`XPV.exe` needs `Microsoft.WindowsAppRuntime.Bootstrap.dll` (2.7.2, x64) beside it and the installed Windows App Runtime 2.7. Without the DLL the Windows loader ends the process with `0xC0000135` before any XPV code runs. The [portable copy](#portable-copy) needs neither.

The decode thread starts before the runtime bootstrap. Its wrapper reads a message-only window handle from the shared record (offset 32), runs the decode, starting the preview thread first when the file allows one (below), and posts `WM_APP` as its last action. Only the UI thread calls XAML or runs delegates. Closing during a decode leaves the record and thread to process exit.

Just before `Activate` the UI thread polls the thread with a zero timeout and never waits. A finished decode is shown before the window appears. Otherwise the window opens with an `opening_client_width` by `opening_client_height` client titled `Opening <name>`, and `WM_APP` shows the photo later.

The window content is a `Canvas` with a transparent brush, so the whole client receives input. The photo is an `Image` child placed with `UIElement.Translation` and `Scale` from physical pixels and the current DPI. At fit, one bitmap pixel is at most one physical pixel: a larger window shows the photo centred at that size, a smaller one shrinks it uniformly. The DPI is read again on every resize and input. The window client is the bitmap fitted inside the primary work area, at least `min_client_width` by `min_client_height`, centred. A window that the user moved or resized while it showed `Opening` is left alone.

### Startup

The window-open animation hid the picture until about 185 ms after process creation and still moved it until about 285 ms. Just before `Activate` the UI thread sets `DWMWA_TRANSITIONS_FORCEDISABLED` (3) on its window with `DwmSetWindowAttribute` (`dwmapi.dll`), and the `Loaded` handler clears it. The animation is chosen when the window is shown, so clearing it at `Loaded` does not start it again, and minimise, restore and close animate as before. The result of both calls is ignored. A window closed before `Loaded` closes without the animation.

Timeline of the build before this change, instrumented, warm file cache, on a busy 2560x1440 165 Hz machine. Medians in ms from process creation for a 32x48 photo and a 50-megapixel progressive one:

| Point | 32x48 | 50 MP |
| --- | --- | --- |
| Loader done | 9 | 9 |
| Runtime bootstrap done | 13 | 13 |
| Before `Application.Start` | 21 | 21 |
| Start callback | 31 | 33 |
| Window created | 62 | 67 |
| Content built and picture set | 62 | 69 |
| `Activate` returned | 70 | 78 |
| `Loaded` | 103 | 116 |
| First change on screen | 119 | 129 |
| Picture visible | 185 | 184 |
| Picture at rest | 282 | 289 |

An empty WinUI 3 window is visible after about 150 ms on this machine, so 100 ms is out of reach for this process model.

| Candidate | Effect on picture visible, 32x48 / 50 MP | Note |
| --- | --- | --- |
| Window transitions off | 185 to 148 / 184 to 168 ms | Used. No size change |
| Cloak the window until `Loaded` | 185 to 148 / 184 to 165 ms | Not used: the window stays invisible if `Loaded` never comes |
| Runtime files beside the exe, no bootstrap | None | 121 MB with the full package, 28.9 MB in the 15 DLLs loaded; no automatic servicing |
| Direct3D device created on an early thread | Within noise | |
| `SwapChainPanel` or composition surface | `NOT RUN` | The bitmap upload costs 1.2 ms for a preview and 4 ms for a final picture |
| Delay-loaded DLLs | `NOT RUN` | All nine static imports were needed |
| Work moved after the first frame | `NOT RUN` | Only 0.7 ms is movable |
| No application resources | Already so | |
| `CompositionTarget.Rendering`, a minimal self-contained file set | `NOT RUN` | |
| Resident process | `NOT RUN` | Owner's decision |

Known follow-ups:

- The preview thins a DC picture wider or taller than `preview_max_side` by 2 or 4, so a photo 21504 pixels wide previews at 1344.
- When the preview's input ends without a marker, the decoder drops the eight oldest unread bits. This is kept so that output matches the previous decoder.

### Window icon and title bar

Before the window is shown the UI thread sends it the exe's icon resource (ID 1) with `WM_SETICON`, loaded with `LoadImageW` at the `SM_CXSMICON` and `SM_CXICON` sizes of the window's DPI, and loads it again on `WM_DPICHANGED`. A replaced handle is destroyed. The taskbar and Alt+Tab use the same two.

The title bar is dark exactly when the app theme is: the thread reads the foreground colour from `UISettings`, and sets `DWMWA_USE_IMMERSIVE_DARK_MODE` (20) when that colour is light. It reads it again on `WM_SETTINGCHANGE`, through a message posted to itself, because a broadcast is a call into the UI thread. A failed load or call leaves the icon or title bar as it was. The photo area stays black in both themes.

A window from the spare had no icon in its title bar, because it was a tool window before. `cool` takes the small icon away and sets it again when the photo arrives.

These messages reach the thread through a procedure chained onto the XAML window's with `SetWindowLongPtrW`; the previous one is kept in the window property `XPVproc`.

### Ready spare

After the user closes a photo window, that process starts one more XPV with `/?spare` as its last step. The spare starts the runtime, builds the window, draws it once unseen and waits. The next launch hands it the photo and exits with 0, and the spare becomes the window. Nothing else starts a spare: there is no autostart, scheduled task or service, and a launch without a photo starts none.

There is at most one per user session, held by the named event `Local\XPV.spare`; a second one that finds it exits. No spare is started when the option is off, the process is elevated, Windows is shutting down or announced the end of the session to that window, or the window failed. A spare that fails before it has a photo ends without a dialog and is not restarted: only the next closed window starts one.

The photo takes keyboard focus when it loads, but not in a waiting spare: that would take the focus away from the program in use. A spare sets the focus in `presented`, when it shows a photo.

A waiting spare has drawn its window once already, but not shown it, so that Windows animates it [when it opens](#windows-opening-animation). It guesses the size of the last photo: `place` leaves width and height in the environment variable `XPVsize`, two UTF-16 units, which the next spare inherits. Another photo only changes the size again. The window is cloaked (`DWMWA_CLOAK`), so nobody sees it. It also has the styles `WS_EX_TOOLWINDOW` and `WS_EX_NOACTIVATE`: it is not on the taskbar or in Alt+Tab, and closing another window never gives it the focus. When the photo arrives, `cool` takes both styles away, and `invoke_start` removes the cloak after it has shown the picture's window, also when the photo is refused.

When the photo arrives it reads the screen size, DPI and title bar theme again. A launch opens the photo itself when no spare is ready, when the spare is not the same exe file run by the same user, when it refuses, ends or does not answer the request within 200 ms, or when it has not shown the window after 5 seconds. A spare that cannot open the file before its window is up ends, so the launcher reports the error with the same message and exit code as without a spare. A failure after the window appeared is reported by that window, and the launcher has already exited with 0.

The switches contain `?`, which a Windows path cannot contain.

| Switch | Effect |
| --- | --- |
| `/?spare` | Become the waiting spare. Exits at once if the option is off, the process is elevated or a spare exists |
| `/?endspare` | End a waiting spare. Returns when it has gone, or after 5 seconds. Exits 0, also when none is waiting |

A spare ends on `WM_QUERYENDSESSION` followed by `WM_ENDSESSION` (sign-out, shutdown, Restart Manager) and on `WM_CLOSE`. While it waits it keeps `XPV.exe` and the bootstrap DLL open, so they cannot be replaced or deleted: run `XPV.exe /?endspare` first, or update with an installer that uses the Restart Manager, which ends it. A window that shows a photo keeps the files open as before.

The [settings page](#settings-page) has the switch **Keep XPV ready**, off by default since `xpv-winui-regions`. Turning it off ends a waiting spare at once. The setting is the per-user `REG_DWORD` value `KeepReady` under `HKCU\Software\XPV`, written only when the user changes it. Only a number other than 0 means on; a missing value or another type means off. A write that fails shows "XPV could not save this setting.", and the switch keeps showing the stored setting.

Other programs of the same user can send a waiting spare one thing: `WM_COPYDATA` to its message-only window of class `STATIC` titled `XPVres`, with data type `0x31767058`, 8 to 3400 bytes that hold exactly one NUL-terminated UTF-16 path, and in `wParam` an event handle duplicated into the spare, which the spare signals and closes. It is taken only while the spare waits, and only for an existing local file in drive-letter form (no network path, no stream name); the file is then opened with the same checks and limits as one from the command line. A program can also end the spare through the named event, or keep one from starting by creating that event first. Before it sends a path, the launcher checks that the window belongs to a process running the same exe file as the same user.

A waiting spare costs, on the machine in the evidence below: 58 MB private bytes, 82 MB working set, 706 handles, 281 ms of CPU time to get ready and none while waiting. It writes nothing to disk. The exe grew by 15872 bytes with the spare and the menu.

### First-pass preview

For a progressive JPEG the Windows codec entropy-decodes every scan before it gives any pixel. XPV therefore also reads the file itself on a second thread, decodes only the DC coefficients and posts that picture, at one pixel per 8x8 block, while WIC works. When a side of that picture would be above `preview_max_side`, only every 2nd or 4th block of each row and column is kept. The final picture does not wait for it. The decoder is written in XAX from ITU-T T.81; it has no IDCT and reads no AC data. WIC still decides whether the file is valid, except that it only checks the header of the files under [Large progressive JPEGs](#large-progressive-jpegs): after a preview, a failed decode ends the process exactly as it does without one.

A preview is made only for `SOF2` with 8-bit precision, one or three components and sampling factors 1 to 4, when DC first scans (`Ss` = 0, `Se` = 0, `Ah` = 0), interleaved or one component each, cover every component before any other scan. The photos tested have one scan per component (Y, then Cb, then Cr), so the decoder reads until each component has its DC. Restart intervals, the successive-approximation shift, the EXIF orientation and the Adobe transform marker are honoured. Anything else, and any inconsistency, silently means no preview. Baseline JPEG and other formats take the old path.

Huffman tables are rejected when over-subscribed or when a DC category is above 11. Every read, table index and block index is checked, the source limits are applied before any allocation, and the file is read through a 64 KiB buffer; other segments are skipped by length.

The UI thread shows the preview over the final photo rectangle, with the final title and window size, and then [cross-fades](#cross-fade) to the full picture. Each preview pixel is placed at the centre of the source block it came from (8, 16 or 32 source pixels a side, from the source size and the EXIF orientation), and the preview is clipped to the photo rectangle. Zoom and pan work during the preview; detail decodes start once the full decode is shown. A preview is never shown once the full result exists. There is no size threshold: a small progressive photo shows a coarse picture for a moment.

The pinned compiler allocates registers only for a function with at most four machine parameters and one machine result, whose calls pass no more than four. Any other function keeps every value on the stack, which made the first decoder five or more times slower. Keep the decoder's functions within those limits; the checks do not measure speed. Entropy bits are held left-aligned in 64 bits, and a table of the next 11 bits gives most codes and their difference in one load.

XAX has no constant data, so a table written word by word costs up to 40 bytes of code for every 8 bytes. `transactions/xpv-winui-tables.batch` keeps the number tables of AVIF, JPEG XL and lossy WebP (109,096 bytes) as deflate streams (54,079 bytes), three words to a call. `pk_open` and `pk_done` unpack them with `inflate` in a view of their own, so the memory of the decoder that asks is not touched, and it refuses the picture when that fails. This took 397 KB off `XPV.exe`. JPEG keeps its tables in code, because it is the most common format.

#### Threads, ownership and cancellation

The decode thread reads the header up to the frame header (`jpeg_eligible`). Only for a `SOF2`, 8-bit, one- or three-component frame does it create the preview thread; it closes that handle at once and starts WIC. Baseline JPEG, PNG and other files get no second thread. Nothing waits for the preview thread.

| Thread | Owns | Last action |
| --- | --- | --- |
| Decode | WIC objects, the decoded bitmap until it posts, the decode result fields of the shared record | Sets the cancel word (offset 176), then posts `WM_APP` |
| Preview | Its work area, component planes, rotation objects and the pixels until it publishes them at offset 64 | Posts `WM_APP` + 2, exactly once, with or without pixels |

The preview decoder reads the cancel word before every block row, when scanning and when composing; once set it frees its buffers and publishes nothing. The pixel address is written last, so a nonzero value at offset 64 means the UI thread owns the pixels, and only the UI thread frees them:

| Order | What happens to the preview |
| --- | --- |
| Preview message, then full result | Shown, then replaced; the pixels are freed once uploaded |
| Cancel word set before the preview thread finished | Freed by the preview thread, never published |
| Published, full result handled before the preview message | Freed with the decode's leftovers when the full picture is shown; the message finds nothing |
| Published after the full picture was shown | Freed when the message arrives |
| Both waiting when the window becomes ready | Freed unshown, because the cancel word is set |

On close at any time nothing is waited for. Pixels published by then are freed by the UI thread if the decode had finished; everything a running thread holds, and the shared record page, which is never freed once the decode thread exists, goes with the process.

| Name | Value | Meaning |
| --- | --- | --- |
| `preview_header_and_scan_bytes` | 67108864 | Most bytes read or skipped up to the end of the last DC scan |
| `preview_input_bytes` | 65536 | File read buffer |
| `preview_view_bytes` | 1048576 | Decoder work area; component samples are a separate allocation bounded by the source limits |
| `preview_max_side` | 2560 | Longest preview side; a larger DC picture is thinned by 2 or 4 |

| Decoder work area offset | Content |
| --- | --- |
| 0–248 | Input, bit reader, frame and scan state, output size |
| 256 + 64·n | Component n (0–2): identifier, sampling, tables, predictor, shift, plane |
| 512, 544 | Quantisation DC values; DC table presence |
| 1024, 2560 | Powers of two; Huffman code counts |
| 3000–3047 | Record given to the caller: pixels, width, height, orientation, source width and height |
| 3064, 3072, 3080 | MCUs across and down; component planes |
| 3088, 3096, 3104, 3112 | Cancel word address and copy; header-only flag; thinning step |
| 8192–9215 | Clamp table for colour conversion |
| 65536, 131072 | Input buffer; EXIF segment |
| 196608, 393216 | Block staging and composing rows; output pixels |
| 458752 | Huffman lookup tables by the next 16 bits |
| 983040 | Code and difference tables by the next 11 bits |
| 1015808 | One plane row before it is spread over the output width |

The shared record adds the preview pixels at 64, their size at 72, the oriented source size at 80 and the orientation at 88; the decoder's record is at 96–143 the rotation objects at 144–168, the cancel word at 176 and, in counting builds only, at 184 whether a preview thread was started. State offsets 808–832 hold preview arrived, the natural size of the shown bitmap and preview shown. The preview message is `WM_APP` + 2.

### Large progressive JPEGs

For a picture shown at 1/4 of its size or less, the Windows codec decodes every coefficient, makes a 1/4 or 1/8 picture and scales that. For these files the decode thread makes that reduced picture itself (`jpeg_eighth_file`) and gives it to the same WIC scaler, converter and rotator in place of the frame. WIC still opens the file and supplies its size and orientation. The result equals the Windows one in every pixel.

At 1/8 the decoder reads the DC scans of all components and the chroma AC scans. It keeps the 24 AC coefficients per chroma block that a 2x2 inverse transform needs, and only looks for the end of luma AC scans. Luma uses the DC value alone.

At 1/4 it reads every scan. Luma keeps 24 AC coefficients per block for the 2x2 transform, chroma 48 for a 4x4 one, so chroma needs no enlarging.

At 1/2 (`transactions/xpv-winui-half.batch`) it reads every scan too. Luma keeps 48 coefficients for the 4x4 transform, chroma all 63 for an 8x8 one. Zooming in still decodes the original.

With more than one processor, `transactions/xpv-winui-jpeg-threads.batch` shares the work between three threads. The decode thread takes the scans of luma, and each of two helpers those of one chroma component. Every thread opens and reads the file itself and only looks for the end of the other scans, so every scan is still checked by one of them. A helper refuses the file when its size in pixels is not the one the buffers were made for. An error in one thread stops the others. Afterwards the three make the rows of the picture in turn, groups of 2 rows at 1/8, of 4 at 1/4 and of 8 at 1/2. What a thread that cannot be created would have done is done by the decode thread, which waits for the helpers before it frees anything.

It is used only when all of this holds; otherwise, or when a buffer or the WIC bitmap cannot be made, the Windows frame is used as before:

- `SOF2`, 8 bits, YCbCr with 4:2:0 sampling, no restart interval, within the source limits
- One side of the reduced picture, after EXIF rotation, is at least as long as that side of the primary screen, and the reduced picture is not smaller than the picture to be shown. The smallest that qualifies of 1/8, 1/4 and 1/2 is used
- At 1/4 the photo is at most 32768 pixels wide as stored, at 1/2 at most 16384. At both, luma AC scans use Huffman table 0 or 1
- Every scan continues exactly where the one before it for that component stopped, every coefficient is complete at the end, and the coded data of each decoded scan has no error and ends at the next marker
- Its frame size equals the one WIC reports

A file that fails halfway costs the time spent until then, on top of the Windows decode. The Windows codec still decodes the detail after zooming in.

| Name | Value | Meaning |
| --- | --- | --- |
| `EIGHTH_BYTES` | 805306368 | Most memory for coefficients, DC values and pixels together |
| `MAX_SCANS`, `MAX_AC_SCANS` | 64, 16 | Most scans, and most decoded AC scans |
| `CHUNK`, `BLOCK`, `BLOCK4`, `BLOCK8` | 1024, 56, 104, 136 | Blocks copied to the work area at a time; bytes per block with 24, 48 and 63 coefficients: one bit per nonzero coefficient, then values of 2 bytes |

The threads share a block of 16384 bytes: path, screen box, source size, buffers and stop word at 0–55, and a copy of the first 12288 bytes of the work area at 4096. In each work area 5760–5879 hold the address of that block, the components and rows of this thread, the thread handles and a copy of the block's first bytes. The decoder otherwise uses the preview decoder's work area layout with these differences: 3200–3455 scan state, 3456 needed-coefficient table, 3520 progress per coefficient, 3776 and 4288 quantiser tables, 5248 work space of the 4x4 transform, 5504, 5568 and 5632 coefficient slots of the three transforms, 131072 rows and coefficient blocks, 196608 two AC tables and, once the scans are read, the rows of the picture; at 1/4 those are at 262144 and the pixel row at 294912, at 1/2 the work space is at 458752, the rows are at 459264, 524800 and 590336 and the pixel row at 655872. 3408–3455 hold the reduction, block sizes and row addresses. Its result is in the shared record at 192–231: pixels, width, height, source width, source height. The worker view holds the WIC bitmap at offset 80. The decode thread owns and frees all of it.

### Cross-fade

A sharper picture that replaces a softer one fades in over 150 ms instead of switching in one step. The fade is a `ScalarTransition` on `UIElement.Opacity`, run by the compositor, so the UI thread does no work per frame. For the first sharp picture, the preview is a second `Image` above the photo and fades out. A new detail picture fades in over the older one. A timer 100 ms after the fade's end drops the picture underneath.

The preview is replaced in one step when Windows' animation effects are off, the window is not yet activated, the transition cannot be created, or the preview was not on screen for `preview_seen_ms`. XAML paints nothing before `Loaded`, and a spare's window is painted only once it is activated, so that time counts from the latest of those two and of setting the preview. A new detail is also shown in one step when animation effects are off or there is no transition. The first picture of a window never fades.

| Name | Value | Meaning |
| --- | --- | --- |
| `fade_ms` | 150 | Length of the fade |
| `preview_seen_ms` | 100 | Least time since the preview could first be painted; the first paint comes some frames after that point |
| `fade_margin_ms` | 100 | From the fade's end to dropping the picture underneath |

### JPEG XL

`transactions/xpv-winui-jxl.batch` adds XPV's own decoder, because Windows has none here. It reads bare codestreams and the box format, both kinds of coding (VarDCT and modular), JPEGs repacked without loss, transparency, turned pictures and 8 to 16 bits a channel. The first frame is shown.

- Refused, so Windows gives its error: patches, splines, noise, upsampling, low-frequency frames, layers that are blended, floating point, more than 16 bits, CMYK.
- The sections of a frame are shared between up to 16 threads. A page at half size or less gets a VarDCT picture without transparency made from the low frequencies alone, without the edge filter. That differs a little from the mean of the full picture; zooming shows the full one.
- A picture stored in XYB comes out as sRGB, so colours outside sRGB are cut. For other files `jxl_colour` reads the profile or the colour numbers from the headers, and the [colour step](#colour) converts them.

| Name | Value | Meaning |
| --- | --- | --- |
| `JX_MOST` | 268435456 | Largest file |
| `JX_PIXELS` | 201326592 | Most pixels |
| Sections, profile | 1048576, 4194304 | Most sections of a frame; largest colour profile, coded or not |
| `JC_HEAD` | 16777216 | Bytes `jxl_colour` reads |
| 8192–9999, 33000–65535 | | Decoder view: reader, header, frame, thread state. `JF_LOW` 8344 is 1 at half size |
| `JX_CONST` | 65536–786432 | Constant tables, `JX_SRGB` 131072 among them; `JV_COS` 224000, `JX_LENS` 240000, `JU_ENC` 280000–280351 |
| `JX_ARENA` | 1048576–268435455 | Code tables, trees, orders and weights |
| `JX_FILE`, `JX_CS`, `JX_WIN` | 268435456, 536870912, 805306368 | File or section; codestream out of its boxes; a thread's LZ77 window |
| `JX_PLANES`–`JX_PEND` | 1073741824–8589869056 | Planes |

`jxl_colour(path, out)` fills 24 bytes: a copy of the profile on the process heap or 0, its length, and primaries * 65536 + transfer as in H.273.

### Colour

`transactions/xpv-winui-colour.batch` converts every picture from its own colours to those of the screen: the photo, its preview, the filmstrip, animation frames and the parts decoded when zoomed. It runs on the decode threads, in place, after scaling and before the upload.

The colours of a file come from, in this order where more than one exists:

| File | Source |
| --- | --- |
| JPEG | ICC profile in APP2, in up to 255 parts; EXIF "R03" is Adobe RGB |
| PNG | cICP, iCCP, sRGB, then cHRM with gAMA |
| TIFF, raw | Tag 34675 |
| WebP, PSD, JPEG 2000 | ICCP; resource 1039; `colr` |
| JPEG XL | The profile or numbers in its header, unless stored in XYB |
| HEIC, AVIF | `colr`: a profile or the H.273 numbers |
| Anything else | sRGB |

The screen's colours are the profile of the monitor that holds the window. When Windows manages the colours of that screen itself (HDR or automatic colour management) XPV gives it sRGB. The profile is read on a thread of its own at start, and again when the display changes or the window moves to another monitor. When both sides are equal the pixels are not touched.

Three ways were measured for a 1920 by 1440 picture: WIC's `IWICColorTransform` 37–43 ms, Windows Color System (`mscms`) 7–11 ms at best and 35–49 on one thread, and a kernel of XPV's own that takes 5.5–6.7 ms for 2560 by 1600. Direct2D's effect was not measured, because the picture would have to go to the graphics card and back. So XPV converts matrix profiles itself and leaves profiles with lookup tables to `mscms`.

- Files with more than 8 bits a channel are converted from 16 bits when Windows' codec decodes them. XPV's own decoders hand over 8 bits. The bitmap on screen has 8 bits.
- Transparent pixels are divided by their alpha, converted and multiplied again.
- Values brighter than white are fitted to the screen (`tone`): unchanged up to 0.8 of white, then an extended Reinhard curve that reaches white at 16 times white. PQ takes 203 nits as white; HLG is shown as on a 1000-nit screen. Nothing is sent to the screen as HDR.
- `transactions/xpv-winui-heif.batch`: Windows' HEIC and AVIF codec converts a file with H.273 numbers to sRGB itself, cuts off what lies outside, and still names the file's own numbers, so XPV converted twice. `h_stream` now gives the codec a copy of the file in memory whose numbers say sRGB (at most `RETOLD_MOST`), and the codec leaves the values alone. The matrix stays as it is. An 8-bit AVIF with a BT.601 matrix gets primaries 6 instead of 1, because the codec otherwise decodes it as BT.709.
- PQ keeps its curve and changes only its primaries: the codec then gives linear floats per channel, where 1.0 is 80 nits (`c_halves`). `c_float` decodes such a file a second time, because the first decode ends in 8 bits cut off at 80 nits.
- **Match colours to this screen** (`Colour`) and **Keep detail in bright highlights** (`ToneMap`) in the [settings](#settings-page) turn these off, at once for the open photo.

Not converted: profiles in ICO, BMP and GIF files, CMYK profiles, and transparent pictures with a table profile. An OpenEXR file with floats or alpha is still cut off at white. A profile that is replaced in Windows' settings is used after a restart.

| Limit | Value |
| --- | --- |
| Profile | 4 MiB, 1024 tags, curves of 65536 entries |
| JPEG | 1024 segments |
| PNG chunks, WebP chunks, TIFF entries, boxes, PSD resources | 512, 64, 512, 512, 1024 |
| Display paths and modes | 64, 256 |
| Threads | 16 |
| `RETOLD_MOST` | 512 MB, the largest HEIC or AVIF file copied |

| Place | Content |
| --- | --- |
| Colour source 2048, 2056 | H.273 numbers: transfer, matrix from bit 16, primaries from bit 32; their place in the file |
| State 2024 | The colour block, 4096 bytes: 0 on, 8 tone mapping, 16 screen, 24 thread, 32 window, 40 sRGB, 48 next, 64 known, 512 scratch |
| Window property `XPVc` | The same block, on the message window |
| Animation job 3984 | The converted frame |
| Decoder view 7056, 7072 | Tone mapping switch and its name `XPVtone`, an environment variable of the process |
| Message 45058 | The screen's profile is ready, or must be read again |

### Zoom and pan

Zoom is screen pixels per source pixel. Fit is the minimum and 800% of the source the maximum. The wheel zooms by 1.25 per notch about the cursor, `+` and `-` about the centre, `Ctrl+0` fits, `Ctrl+1` shows 100% of the source, a double click or double tap toggles between fit and 100%, and a left drag pans. A finger or pen drag also pans, and a pinch zooms about the point between the fingers; neither goes on after the fingers are lifted. The photo cannot be dragged off screen: an axis smaller than the client is centred, a larger one leaves no gap at its edges. Resize and fullscreen keep fit, or keep the centre point and clamp again. A drag starts where the cursor is when the press is handled, so movement before that is not applied.

The geometry (anchor, clamp, limits, visible rectangle, orientation mapping, `float` bits, keys) is in pure functions. Nothing extra happens at startup beyond registering six handlers (wheel, pressed, moved, double-tapped, size changed, manipulation).

The mouse handlers read the cursor and the left button from Windows, which a finger or pen does not move or press. `transactions/xpv-winui-touch.batch` therefore handles touch and pen with `ManipulationDelta` and ignores mouse manipulations. `ManipulationMode` is `TranslateX`, `TranslateY` and `Scale` (0x23), without inertia. The movement is added to the picture's origin in 1/256 screen pixel, and what is left below a whole pixel is kept for the next event. `float` values become fixed-point integers; infinite, invalid and far too large ones count as 0.

| State offset | Content |
| --- | --- |
| 1112–1151 | The manipulation handler: frees, calls, last argument, token, registered |
| 1152, 1160 | Movement not yet applied, x and y, in 1/256 screen pixel |

For screen readers the photo is an image named like the window, which is the file name. The softer pictures and detail pictures laid over it are left out of the accessibility tree (`AccessibilityView` is `Raw`). If either cannot be set the photo is shown anyway.

### Browsing the folder

After the first photo is on screen, a low-priority thread lists the photos in its folder (`transactions/xpv-winui-browse.batch`). It keeps files with a known extension, leaves out hidden and system files except the opened one, and sorts with `StrCmpLogicalW`, as File Explorer does. The order is a merge sort. `WM_APP+4` hands the list to the UI thread.

The old photo stays until the new one is ready, and the window keeps its size. When a photo has been still for `SETTLED`, its neighbour in the direction of travel is decoded ahead. At most two decodes run at once: a key held down skips the photos in between. The list stops at both ends. A photo that cannot be opened shows its reason in the title and in the middle of the window, and browsing goes on.

Every photo has its own page, so a decode that finishes late is recognised by its address and thrown away.

| Name | Value | Meaning |
| --- | --- | --- |
| Photos in a list | 131072 | More are left out |
| `SETTLED` | 300 ms, 15 ms while browsing | Rest before the neighbour is decoded |

| State offset | Content |
| --- | --- |
| 1168, 1176, 1184 | Browsed at least once, folder list, waiting photo |
| 1192, 1200, 1208 | Index, direction, page decoded ahead |
| 1216, 1224 | Decodes running, listing thread |
| 2048, 3072 | Room for call results and for text |

| Photo page offset | Content |
| --- | --- |
| 4040, 4048 | Started, counted as running |
| 4056, 4064, 4072 | Index, parts finished (1 decode, 2 preview), early preview |
| 4080 | Quarter turns to the right; also in the worker view, which copies the page from 512 |

| List offset | Content |
| --- | --- |
| 8, 16, 24 | Count, order, place of the opened photo |
| 512, 4608, 5632, 8192 | Folder, opened name, search text, find data |
| 12288, 65536 | Known extensions, order; the second order is 1 MB and the names 2 MB further |

### Dock, menu and commands

`transactions/xpv-winui-dock.batch` adds the dock and `transactions/xpv-winui-commands.batch` the menu and commands. Both are one XAML text read with `XamlReader.Load` on the first `SETTLED`, so nothing is added before the photo is on screen. The dock is laid over the photo. It appears when the pointer moves, a button is pressed or `Tab` is used, and fades after `SLEEP` unless the pointer is on it or the menu is open. In fullscreen the cursor goes with it. Below 640 DIP the text is left out and below 420 the zoom buttons.

Buttons, menu items and keys all go through `act`, with one letter per command. The letter is the element's `x:Name` in the XAML.

**Delete** takes the photo out of the list at once and shows **Undo** for `UNDO_MS`. The file moves to the Recycle Bin when that time is over, when another photo is deleted, or when the window closes; until then nothing has happened to it, so an end by force keeps the file. This applies to fixed drives. On others Windows asks first, because it may delete for good. A path longer than 259 letters is refused, as Windows' recycle call does not take it.

**Rotate** (`transactions/xpv-winui-rotate.batch`) opens the photo again with a number of quarter turns in its page. `turned` adds them to the EXIF orientation, once in `decode_pipeline` and once for the preview. Everything later, such as zoom and full detail, uses the result. The turn is forgotten when another photo is shown, and the file is never written.

**Save a copy** copies the file byte for byte under a name chosen in Windows' dialog, so a turn is not part of it.

Commands that may open a window of Windows (all but browsing, zoom, copying, turning and the slideshow) run from timer `LATE`, after the click event has returned. A dialog inside the event would block the program that raised it, such as a screen reader.

**Copy** puts the file and the picture on the clipboard. A worker decodes the whole photo with the full-detail decoder, upright and with any turn, as a bottom-up `CF_DIB`. Above `COPY_MOST` pixels, or when that decode fails, only the file is copied.

**Photo details** (`transactions/xpv-winui-details.batch`) shows a card at the top right until it is chosen again. A worker reads the folder, size, dates, camera, lens and exposure from the Windows property system; a line without a value is left out. Since `xpv-winui-library` it also shows title, tags, author, comment, rating and place, and has buttons; see [Details and places](#details-and-places).

**Rename** uses Windows' save dialog, limited to the photo's folder. `good_name` refuses names Windows cannot use. An existing file is never replaced, and the photo keeps its place in the list. The save dialog was chosen because a WinUI `TextBox` ended the program in tests, when XPV had no application resources. Since `resources` adds them, text boxes work, and [Edit details](#details-and-places) uses them.

**Set as lock screen** calls `LockScreen.SetImageFileAsync` on a worker and asks up to 3000 times, 10 ms apart, whether each of its two steps is done.

**Share** (`transactions/xpv-winui-share.batch`) opens Windows' share window with the file, through `IDataTransferManagerInterop`. A worker opens the file as a `StorageFile`. When Windows asks for the data, `on_share` hands over a list of that one file, made by `new_list` and `begin_items`. The file is held until the next share or until the window closes. Windows blocks the photo window while the share window is open.

**Edit** and **Print** use the app registered with Windows; without an editor, **Edit** shows **Open with**.

| Name | Value | Meaning |
| --- | --- | --- |
| `SLEEP` | 2500 ms | Rest before the dock fades |
| `UNDO_MS`, `NOTE_MS` | 6000, 2500 ms | Time a message with and without **Undo** is shown |
| `COPY_MOST` | 2^26 pixels | Above this size only the file is copied |
| `SLIDE_MS` | 4000 ms | Time per photo in the slideshow, which keeps the display on |

| State offset | Content |
| --- | --- |
| 1240–1272 | Overlay, dock, name, facts, percent |
| 1280–1304 | Dock shown, pointer on it, last size, cursor hidden |
| 1320, 1352, 1384 | Handlers: click, pointer in, pointer out |
| 1416, 1424, 1432 | Page with the path to recycle, its name, its place in the list |
| 1440, 1448, 1456, 1464 | Message, its text, slideshow running, command to run later |

| 1472, 1480, 1496 | Filmstrip page, window has room for it, details shown |
| 1504, 1512, 1520 | Share manager, its event token, file being shared |
| 1528, 1536 | Released share handlers and lists |

| Message | Use |
| --- | --- |
| `WM_APP` + 6, 8, 10, 12, 14 | Thumbnail made, picture copied, details read, lock screen done, file ready to share |

| Timer | Use |
| --- | --- |
| 3, 4, 5, 6, 7, 8 | `SETTLED`, `SLEEP`, message, slideshow, `LATE` (1 ms), `REST_MS` |
| 11 | `PAGE_GONE` (200 ms): a page that has faded out is taken away |

### Settings page

`transactions/xpv-winui-settings.batch` adds the page, a new right-click menu, a zoom slider and photo facts. `resources` adds WinUI's own styles (`XamlControlsResources`) to the application once, when the dock is made, so nothing is added before the first photo. For that the application object is wrapped by `make_app`, which also answers `IXamlMetadataProvider`.

`Ctrl+,`, the gear in the dock or **Settings** in the menu opens the page over the blurred photo. It is made when it opens and dropped when it closes. `Esc` closes only the page. Every change is saved at once under `HKCU\Software\XPV`; a value that is missing or not usable means the default.

| Value | Type | Meaning |
| --- | --- | --- |
| `Background` | `REG_DWORD` | 0 black, 1 charcoal, 2 grey, 3 white |
| `PhotoBar` | `REG_DWORD` | 1 keeps the dock on screen |
| `Filmstrip` | `REG_DWORD` | 0 hides the small pictures |
| `WheelBrowses` | `REG_DWORD` | 1 makes the wheel change photos; with `Ctrl` it always zooms |
| `SlideSeconds` | `REG_DWORD` | 1 to 3600, seconds per photo in the slideshow |
| `KeepReady` | `REG_DWORD` | The [ready spare](#ready-spare) |
| `Colour`, `ToneMap` | `REG_DWORD` | 0 shows a file's numbers as they are; 0 cuts bright values off at white. [Colour](#colour) |
| `Menu` | `REG_SZ` | Order of the right-click menu, at most 99 letters |
| `Bar` | `REG_SZ` | Order of the photo bar, the same way |
| `Keys` | `REG_SZ` | Shortcuts: pairs of a command letter and 0x2000 + the virtual key, 256 for `Ctrl`, 512 for `Shift`; anything else is passed over |
| `GalleryView`, `GallerySize` | `REG_DWORD` | 1 shows squares; height of a row in DIP, 100 to 280 |
| `SmallPictures` | `REG_DWORD` | 0 keeps no [small pictures on disk](#small-pictures-on-disk) |
| `Memory`, `MemoryLimit` | `REG_DWORD` | 0 automatic, 1 saver, 2 balanced, 3 performance, 4 the limit in MB, 128 to 8192. [Memory](#memory) |
| `Opening` | `REG_DWORD` | 1 opens a window where the last one was left. [Window at the start](#window-at-the-start) |
| `Window` | `REG_BINARY` | The 44 bytes of `WINDOWPLACEMENT` of the window closed last, written only when `Opening` is 1; `showCmd` 100 is full screen |
| `ExactPixels` | `REG_DWORD` | Above 100%: 0 smooth, 1 sharp squares, 2 or none sharp squares from 300%. [Full detail](#full-detail) |
| `Folders` | `REG_SZ` | Gallery folders with a vertical bar between them; without the value it is Windows' Pictures folder |

The menu is one text with a letter per command. `|` ends the top row, `/` begins the hidden commands and `-` is a line. `menu_put` drops unknown and repeated letters and more than five lines, and `menu_fill` puts commands that are missing under the hidden ones, so any text gives a usable menu. On the page the lines are moved by dragging or with `Alt+Shift+Up` and `Down`, next to a preview.

`transactions/xpv-winui-colour.batch` takes the colours of the dock, the details, the menu and the page from WinUI's theme resources, so they follow Windows' light or dark theme and its accent colour. The background behind the photo stays the one chosen on the page.

The slider is logarithmic: 0 is the fitted size and 1000 is 800%. While `SLIDING` is set, a change made by the program is not taken for one by the user.

`PREFS` (state offset 2000) points to one 8 KB block, made on first use. State 2016 is the application object. A delegate counts its references in the 16 bytes at the address it is given, so each one gets a place of its own in the block and never the block's start.

| Block offset | Content |
| --- | --- |
| 0 | The window's state |
| 8, 16, 24, 32, 40 | Background, dock stays, filmstrip, wheel, slideshow seconds |
| 48, 56, 64, 72 | Turned, letters in the menu, page, list on the page |
| 80, 88, 96–135 | Slider, being set, photo facts |
| 136, 160 | Click handler, count for delegates |
| 512, 1024, 1088 | Menu letters, 8 bytes each, at most 48; registry key; value name |
| 1152, 1160, 2048 | Value, its size, text |
| 400, 408, 416, 456 | Tiny pictures, next one of the folder to make, its start, last filmstrip number |
| 424, 432 | Which list the page edits; the photo bar has to be made again |
| 464–504 | Gallery folders, number of the last request, view wanted, view listed, view to go back to, photo not in the list |
| 896, 912, 920, 928 | Delegate and choice of a gallery folder; details shown; details being edited |
| 944 | The open edit form |
| 1168, 1176, 1184, 1192, 1200 | Command waiting for a key, file being copied, command shown on the keyboard, keys pressed, table read |
| 1280, 1600, 1696 | Shortcuts, their commands, name of a key |
| 4096 | The photo bar's list, laid out like the menu's from the start of the block |

#### Photo bar order

`transactions/xpv-winui-library.batch` lets the page edit the photo bar with the same list, keys and preview as the menu. The bar's text also knows `P`, `N`, `A`, `B` and `M` for previous, next, name, zoom and **More**; submenus are not offered. When the page closes with a changed bar, `bar_away` drops the dock and the usual start path makes a new one. `bar_fit` hides the slider, the name, the zoom buttons and then the last buttons as the window gets narrower.

#### Buttons and shortcuts

`transactions/xpv-winui-keys.batch` lets both editors remove and add commands. **In use** is the list that can be dragged, **Available** what it leaves out, and a preview shows the result. The menu and the bar may be empty; `Ctrl+,` still opens the settings. What is new since then stays out of a saved list until it is added. Eighteen commands are new to one or both: previous, next, first and last photo, zoom in and out, fit, actual size, desktop background, lock screen, copy or move to a folder, copy file name, reload, filmstrip, keep the bar on screen, edit details and close.

**Copy to folder** and **Move to folder** use Windows' folder window and a worker, and refuse a name that exists in the folder. A move has no undo. When XPV is closed during a copy, an unfinished file can stay in the folder; the photo itself stays.

The shortcuts page draws a keyboard: keys with a shortcut are tinted and those of the chosen command have the accent colour. `on_press` takes the next key while a row waits for it. `key_refused` turns down `Alt`, `Enter`, `Tab`, the Windows keys and modifiers alone. Keys that another command has move to the new one, and the page says so. `Esc` cannot be changed. `key_command` looks a key press up in the table; some keys have a second meaning, such as the number pad's plus or `Page Down`, for as long as the main one has not been moved. Tooltips and the menu show the keys in use.

### File types

`transactions/xpv-winui-panel.batch` adds **Open photos with XPV** to the settings, off until the user turns it on. `types_set` then writes, for the current user only:

| Key under `HKCU\Software` | Content |
| --- | --- |
| `Classes\XPV.<ending>` | Name, icon and open command for each ending in `names_of` |
| `Classes\.<ending>\OpenWithProgids` | One value, so that XPV is offered under **Open with** |
| `XPV\Capabilities`, `RegisteredApplications` | What Windows' default apps page shows for XPV |
| `Classes\.<ending>\DefaultIcon` | Only an icon, for photo formats that XPV cannot open, and only where none is set |

It never writes the default value of an ending or `UserChoice`: which app opens a format is chosen in Windows' settings, which **Open Windows settings** opens. So a format shows XPV's icon only when XPV is its default app or no app has it. Turning the switch off takes back exactly these values; keys go only when they are empty. The switch shows on only when the open command names this very `XPV.exe`, so after moving the folder it must be turned on again.

`build/XPV.Icons.dll` holds one icon for each of the 299 single endings in the format directive, in nine sizes from 16 to 256 pixels, with the ending in full on a coloured tag at the bottom right. It is a resource file without code: icon groups and a version, nothing to run. The pictures are PNGs, nearly all with a palette, packed with Zopfli; flat areas may differ from the drawn icon by about 3 of 255 and the soft shadow by about 6, single edge pixels by at most 34. That makes the file 2.7 MB instead of 6.5 MB. An icon's number follows from its ending, so it stays the same when formats are added: from 0, for each lower-case letter, number = (number × 31 + letter) mod 32749 + 1 (`types_number`). `XPV.Icons.dll` must lie beside `XPV.exe`; without it the file types get no icon. A PC registered with the older single `.ico` files gets the new ones when the settings are opened. At 16 to 32 pixels 15 long endings, such as `bigtiff` and `procreate`, have a tag without text where the name does not fit. Having an icon does not mean that XPV opens a format; [Formats](#formats) says which it opens. `.nii.gz`, `.ome.tif` and `.ome.tiff` have none, because Windows sees only the last ending. Endings that other kinds of files use often, such as `.bin`, `.cal` and `.art`, have an icon but are not registered.

### Icons

`icons.json` is the registry: each ending and its ID, which is the icon group number in `XPV.Icons.dll` and, negated, the icon index in `DefaultIcon`. An ID never changes. A new ending gets `types_number(ending)`: from 0, for each lower-case letter or digit, number = (number × 31 + letter) mod 32749 + 1. Reserved are 0 (not a resource ID), 1 (`,-1` asks Windows for the number of icons) and 32512–32518 (Windows' own icons, as a precaution). If the number is taken or reserved, the check fails; then `types_number` needs a special case for that one ending. `XPV.exe`'s own icon (group 1) is in another file and does not clash.

`assets/icons/<ending>.ico` is the source picture of each ending: PNG entries of 16, 20, 24, 32, 40, 48, 64, 96 and 256 pixels. The generator copies their bytes unchanged.

To rebuild after adding an ending or changing a picture:

1. For a new ending, add it to `names_of` or `types_other` if XPV is to register it, add `assets/icons/<ending>.ico`, and add its line to `icons.json` in ascending order.
2. From the repository root, build and run the generator. It writes `build\XPV.Icons.dll`.

```powershell
$xax = '..\XAX\compiler\bootstrap\windows\xaxc-windows-x86_64.exe'
foreach ($n in 'tools\xpv-icons-pack', 'tests\xpv-icons-checks') {
    $o = 'build\' + (Split-Path $n -Leaf)
    & $xax edit graph\XPV.xax "$n.batch" "$o.xax"
    & $xax verify "$o.xax" "$o.v"
    & $xax resolve "$o.xax" "$o.s"
    & $xax build "$o.s" "$o.exe" "$o.p"
}
(Start-Process build\xpv-icons-pack.exe -Wait -PassThru -WorkingDirectory $PWD).ExitCode
(Get-FileHash build\XPV.Icons.dll).Hash.ToLower()
```

3. If the DLL changed on purpose, put the printed hash in `icons.json` as `sha256`.
4. Run the check from the repository root; 0 is a pass. Read the exit code in PowerShell, as some shells keep only its low 8 bits.

```powershell
(Start-Process build\xpv-icons-checks.exe -Wait -PassThru -WorkingDirectory $PWD).ExitCode
```

The generator exits 1 for a damaged `icons.json`, 2 for a missing or damaged icon file, 3 for one ID used twice and 4 when it cannot write. The same inputs give the same bytes.

### Gallery

`transactions/xpv-winui-gallery.batch` added the gallery and `transactions/xpv-winui-home.batch` rebuilt its page. The page takes the place of the settings page (`PAGE`), so wheel, drag, `Esc` and the resting state treat it the same way. It is made when it opens and dropped when it closes, so nothing is added before the first photo.

The pane is WinUI's `NavigationView`. Its rows are the photo's folder, all photos and the gallery folders. A folder's subfolders are read on a thread (`brancher`) when its row is opened: at most `J_MOST` of them, without hidden entries and links. Each folder seen gets a number, its view; at most `PATHS_MOST`.

The photos lie on a `Canvas` in a `ScrollViewer`. WinUI's `GridView` with an `ItemsWrapGrid` knows only tiles of one size, so XPV places them itself:

- `lay_rows` fills rows from left to right with photos in their own shape and gives each full row the height at which it is as wide as the window. A row takes one photo more when that brings it nearer to the chosen height. Shapes beyond 1:4 and 10:1 are cropped.
- `lay_squares` makes squares. Both only do arithmetic: 131,072 photos need no objects.
- `tiles_show` gives buttons to the photos on screen and half a window around them. The `TILES_ALL` buttons are made in sheets of `TILE_SHEET` when needed and used again.
- When the layout changes, `tiles_move` lets each photo glide from its old place and size to the new one.

The shapes come from the files' headers. `SHAPERS` threads read the first `SHAPE_READ` bytes of each JPEG for its size and EXIF orientation; for other files WIC is asked. The gallery waits at most `SHAPES_MS` for them when it opens, takes 4:3 for the rest and lays the page out again when they are known.

Small pictures come from the filmstrip's cache and threads. While the gallery is open `gather` wants the tiles on screen first and then the rows around them, with up to `GALLERY_CREW` threads. A baseline JPEG is decoded right away: asking Windows for a thumbnail that it does not have took 15 ms, nearly as long as decoding a 12-megapixel photo small. For other formats Windows' cache is still asked first. Then they are kept [on disk](#small-pictures-on-disk).

| Name | Value | Meaning |
| --- | --- | --- |
| `TILES` | 120 | Most photos on screen: in a large window the rows get higher |
| `TILES_AT_ONCE` | 150 | Most small pictures wanted at once; less than `KEPT` |
| `TILES_ALL`, `TILE_SHEET` | 512, 8 | Buttons; buttons made at once |
| `TILE_GAP`, `TILE_EDGE` | 6, 24 DIP | Space between photos and beside them |
| `SIZE_LEAST`, `SIZE_FIRST`, `SIZE_MOST` | 100, 160, 280 DIP | Height of a row; the slider moves in steps of 20 |
| `SHAPERS`, `SHAPE_READ`, `SHAPES_MS` | 4, 8192 bytes, 40 ms | Reading the shapes |
| `GALLERY_CREW` | 16 | Most threads for small pictures; also at most all processors but two, and one for each `THUMB_COST` of free memory |
| `PATHS_MOST`, `J_MOST` | 2000, 500 | Folders with a number; subfolders shown in one folder |

| Offset in the settings block | Content |
| --- | --- |
| 936 | The gallery's own block, 4.1 MB, committed on first use and kept |
| 952 | 0 opened with a photo, 1 opened without one, 2 without one but now showing one |
| 960, 968 | The settings lead back to the gallery; the window is still unseen |

| Offset in the gallery's block | Content |
| --- | --- |
| 8 to 144 | List, count, width and height of the view, scroll place, row height, mode, first and last photo on screen and with a button, size, elements, results of one row |
| 256 to 512 | Counts of the delegates |
| 4096, 32768 | Paths of the views; the buttons, 96 bytes each |
| 131072 | Shapes, places and sizes, 8 bytes each for 131,072 photos |

Messages 32786 and 32788 bring the shapes and the subfolders. The gallery has no selection of several photos and no delete.

#### Opening without a photo

The program's own path stands for "no photo", also in the message to a waiting spare, so nothing in that exchange changes. `xpvui_worker` then gives the window one clear pixel instead of a photo, `place` a client of 1360 by 880 DIP, and `home_in` opens the gallery with all gallery folders before the window is shown. The window stays cloaked until its first layout is done (`home_veil`, `home_shown`).

A waiting spare draws the controls of the gallery once, unseen (`warmed`), 0.4 s after it is ready, and drops them 0.2 s later. Their first use is slow, and without this the window was black for about 100 ms.

#### Fast scrolling

Tiles used to stay blank until a sharp small picture was made. `transactions/xpv-winui-library.batch` adds a table of tiny pictures, `TINY_SIDE` pixels at most in 5-6-5 bits, which outlive the sharp ones. A tile shows the tiny picture at once and the sharp one when it is there. After the tiles on screen and the rows around them, `gather_far` makes tiny pictures of the whole folder, nearest first. For a tiny picture `inner_thumb` takes the thumbnail inside a camera's JPEG if there is one, turned and without its black bars, and otherwise the file is decoded small.

| Name | Value | Meaning |
| --- | --- | --- |
| `TINY_PLACES` | 8192 | Places in the table, 8 KB each, committed on first use; photo number modulo this |
| `FAR_MOST` | 4000 | Photos before and after the shown one that get a tiny picture |
| `INNER_MOST` | 1024 | Largest side of a built-in thumbnail |

#### Small pictures on disk

`transactions/xpv-winui-small.batch` keeps finished small pictures in `%LOCALAPPDATA%\XPV\Pictures`. `thumb_worker` looks there first (`small_read`); a picture found there needs about 3 ms of a thread instead of 20 to 60, is final and appears without a fade.

- **Name:** the first 16 bytes of a SHA-256 over the photo's path, size and time of change, both colour switches, and the screen's profile (name, matrices, 192 samples of its curves). So a changed photo or another screen gets a new file, and the old one waits for the clean-up. The name does not tell which photo it is.
- **Content:** `XPVsmall`, the photo's width and height, then a JPEG from Windows' encoder with its default quality. The pixels already have the screen's colours. The file is not trusted: too long, damaged, or larger than `THUMB`, and the photo is decoded as before and the file replaced.
- **Writing** (`small_write`): after the window has the picture, on the same thread, from a copy. It goes to a file that ends in `.new` and is then renamed, so a torn file is never read.
- **Not kept:** pictures with transparent pixels, those read from the small picture inside a photo while scrolling fast, photos that are only in the cloud, and photos that Windows encrypts (EFS). A photo on a drive that is locked later, such as BitLocker, is kept like any other.
- **Last use:** a kept file's time of last write is when it was last read or written; reading renews it at most once a day.
- **Limit:** `CacheLimit` in MB (128, 256, 500, 1000, 2000 or 5000; 500 when absent). `small_sweep` runs after each kept page, after one small
  picture in 256 and when the limit is chosen. Above the limit the longest unused go until three quarters of it are left; pages keep at most
  half of that, or what the small pictures leave free. Half-written `.new` files older than an hour go. A damaged file goes when it is read.
- **Switch:** off removes every file XPV made there and the folder. Writers hold `Local\XPV.cache` and ask the switch again under it, so
  nothing is left behind by one that was writing. Only XPV's own names are removed, and a folder that is a link is not used.

| Limit | Value |
| --- | --- |
| `SMALL_MOST` | 256 KB, one file |

#### Gallery folders

A view is the photo's folder, all gallery folders, or one of them. `tree_lister` walks folders and subfolders on a thread. It leaves out hidden and system entries and does not follow junctions or symbolic links. Its list holds whole paths and has `\\?\` as its folder, so everything that joins folder and name works with it. The same limits hold as for a folder (131,072 photos); a path has at most 1690 characters, and `ROADS_END` bounds the folder names to 64 MB. A photo within two gallery folders is listed once.

Each request has a number, and a list that is no longer wanted is dropped. When a list replaces another, `thumbs_away` empties both picture caches first, because they are kept by the address of the name. Closing the gallery without choosing a photo brings back the list from which the open photo came. The folder picker is Windows' own; paths on the network are refused. At most `FOLDERS_MOST` (16) folders fit. A file that is only in the cloud gets its small picture from Windows and is not downloaded.

### Details and places

**Edit details** reads the fields on a worker with the file's own property handler, and opens the form only when Windows can open them for change. `save_worker` copies the photo beside itself, changes only the fields that differ, and swaps the files with `ReplaceFileW`. If any step fails the copy is deleted and the photo stays as it was; a message says why. Dates are written as year-month-day and hours:minutes[:seconds] in local time, in every language of Windows.

| Name | Value | Meaning |
| --- | --- | --- |
| `LETTERS_MOST` | 8000 | Letters in one field; a photo with more is not edited |
| `MAP_W`, `MAP_H` | 426, 240 | Pixels of the map, shown as 284 by 160 |
| `ZOOM` | 15 | OpenStreetMap's zoom level |

`read_place` takes degrees, minutes and seconds as fractions of whole numbers and refuses a zero denominator, more than 90 or 180 degrees, and 0, 0. `far_north` is the Mercator projection in whole numbers with 30 bits after the point, within 0.4 pixels up to 85 degrees.

`transactions/xpv-winui-panel.batch` moves editing into the photo info panel. `edit_ask` reads the fields as before and `form_xaml` puts text boxes in the cards' place; **Save** and **Cancel** stand below. It shows the fields that File Explorer lets one edit: title, subject, rating, tags, comments, authors, date taken, program name, copyright, camera maker and model. **More details** adds date acquired, lens, flash, serial number and ISO speed. A field that Windows cannot write for the format is left out. While the form is open `typing` is 1 and keys belong to it: only `Esc` and the shortcut of the panel act. A wrong date or ISO speed is named above **Save** and nothing is written. Showing another photo or page drops the form.

**Show map** is the only thing in XPV that goes online by itself, and only after the click. `map_worker` asks `tile.openstreetmap.org` for the two to six pieces around the place through `MSXML2.XMLHTTP.6.0`, which keeps them in Windows' internet cache as their server allows. The request holds the piece's numbers and the `User-Agent` `XPV/1.0`, because OpenStreetMap asks programs to name themselves, and not the photo or its name. A piece must be answered with 200, begin like a PNG and be 256 by 256 pixels before its pixels are read. **Google Maps** gives the standard browser a `google.com/maps/search` address with the coordinates (`transactions/xpv-winui-place.batch`). The small map does not come from Google, because that needs a billed API key in the program.

`transactions/xpv-winui-copy.batch` makes the map follow the theme and each detail a button that copies it. OpenStreetMap has no dark pieces, so `map_dark` makes them: it adds 255 - brightest - darkest to the three colours of a pixel, which swaps light and dark and keeps the hue, and then fits them between 28 and 227. Both maps are in the card, one over the other, and WinUI's theme resources decide whether the dark one shows. A change of theme needs no new request.

`transactions/xpv-winui-sheet.batch` replaces the card's lines with a panel that scrolls. `info_worker` writes records: letter 10, a letter for the kind, the value. `cells_xaml` makes a card for each side of the photo from the kinds that are there, and each value is a button named `CELL_NAME` + kind - 64. The values themselves are set as text and never read as XAML. `plain_letters` turns control letters into spaces, leaves out the invisible marks of direction that Windows puts into dates, and ends a value of more than 255 letters with an ellipsis. A click copies the value without its label. `shape_of` names the shape (3:2, 16:9) when it is exact with numbers up to 21 or within a hundredth of a usual one.

`look_worker` makes the photo's small picture once more, at most 320 pixels wide and high, on a thread of low priority. `look_count` counts its three colours and sorts the pixels into 4096 boxes of like colour; pixels more than half clear are left out. `look_draw` draws the chart, `look_colours` picks up to five colours: the box with the most pixels, vivid ones counting more, then without all boxes near it the next. It runs only while the panel is open, and only for the photo on screen. A picture without any pixels to count has no chart.

The folder is copied whole from the photo's path.

The dock hides the photo's name below 800 DIP, the slider below 940 and the zoom buttons below 570, so that no button is cut off.

### Filmstrip

`transactions/xpv-winui-filmstrip.batch` adds a row of up to 11 thumbnails above the dock buttons, with a ring around the photo shown. It needs more than one photo and a window of at least 640 by 420 DIP. Clicking a thumbnail opens that photo.

`transactions/xpv-winui-swift.batch` replaces how the row is filled and moved. The photo shown stays in the middle, 96 by 72 DIP; the others are half that size. The row has 13 reused buttons, photo `j` always in button `j mod 13`; the outer two are invisible, so one can jump to the other end unseen. Buttons glide by `Translation` and `Scale`.

Small pictures (longest side `THUMB`) are made by up to `CREW` low-priority threads, one file each: half the processors, at most 8. A progressive JPEG goes through the preview decoder and is shrunk and turned by EXIF. For any other file Windows is asked for a thumbnail it already has, and the property store for the size.

`xpv-winui-gallery` changes that: Windows is asked only for thumbnails in its cache. If there is none, or it is smaller than `THUMB_LEAST` and the photo is not, XPV decodes the file itself in the size of the small picture (`own_thumb`). Windows' thumbnail service can hang for good, and one missing thumbnail then held a thread and an empty place for as long as XPV ran. There is one thread for every `THUMB_COST` of free memory, at most half the processors and at most 8. A file that cannot be decoded shows its icon, which is never used as a quick picture.

Photos nearest in the direction of travel come first: 8 ahead and 6 behind after opening, then up to 48 ahead and 19 behind.

| Name | Value | Meaning |
| --- | --- | --- |
| `THUMB` | 320 pixels | Longest side of a small picture |
| `THUMB_LEAST`, `THUMB_COST` | 200 pixels, 512 MB | Smallest thumbnail taken from Windows; free memory for each thread |
| `KEPT`, `ENTRY` | 160, 32 bytes | Small pictures kept; one entry: name, picture, photo size, picture size |
| `PITCH`, `GAP` | 52, 24 DIP | Distance between thumbnails; extra space beside the large one |

| Page offset | Content |
| --- | --- |
| 16, 24, 32 | Threads running, turn count for the cache, most threads |
| 64, 192 | Photo in each button; its place and visibility |
| 320, 448, 576 | Button, picture and ring elements |
| 704, 832 | Transitions of each button |
| 1024, 6400 | Cache; index of the photo in each button |

### Quick picture

When the next photo is not decoded yet but its small picture exists, that is shown at once, stretched to the final place. The one-eighth preview and then the sharp picture replace it as before.

While a key is held (steps less than `HOLD_MS` apart) a photo with a small picture, or with one on its way, is not decoded until browsing has rested for `REST_MS`. Otherwise two decodes of photos already passed would hold up the one wanted.

| Name | Value | Meaning |
| --- | --- | --- |
| `HOLD_MS` | 150 ms | Steps closer than this count as a held key |
| `REST_MS` | 70 ms | Rest before the full decode, timer 8 |

| State offset | Content |
| --- | --- |
| 1544, 1552 | Quick picture shown, time of the last step |
| 1560, 1568 | Zoom transition, `ElementCompositionPreview` |

### Sharp pictures while browsing

`transactions/xpv-winui-sharp.batch` shows photos at full screen resolution while an arrow key is held. It replaces the two paragraphs above where they differ: the small picture is only a last resort now.

After the first step several photos ahead in the direction of travel are decoded at once, each on its own thread and without the one-eighth preview. A held key moves on only when the next photo is ready, so photos come at the pace of the processor instead of being shown coarse. When few are ready, steps are up to 80 ms apart so that the pace stays even. After `WAIT_MOST` it moves on anyway, so a slow file never blocks the way.

The photo before stays on the screen until the next one is sharp. Only after `PATIENCE` does the preview or the small picture appear. A preview that has at least the resolution of the final place counts as sharp.

| Name | Value | Meaning |
| --- | --- | --- |
| `POOLED` | 32 | Places for photos decoded ahead |
| `LIMIT` | one per physical core, at most three quarters of the logical processors, 2 to 28 | Decodes at a time, kept at 1728 |
| `COST` | bytes of the current photo at 32 bits per pixel, at least `COST_LEAST` (64 MiB) | What one decode is taken to need. All of them together may use half the free memory, which lowers the number of decodes |
| Photos ahead | 1, 5, decodes + 4 | After opening, after a step, while a key is held; 1 when memory allows only one decode |
| `WAIT_MOST`, `PATIENCE` | 600, 400 ms | Longest wait of a held key; longest wait for a sharp picture, timer 9 |

| State offset | Content |
| --- | --- |
| 1592, 1736–1991, 1992 | Key is held; photos decoded ahead; `COST` |

`transactions/xpv-winui-scroll.batch` changes the times: `WAIT_MOST` is 300 ms and `PATIENCE` 250, or 80 while photos follow each other within `RAPID_MS` (400 ms). Fast taps count like a held key, so more photos are decoded ahead for them too. After `WAIT_SOFT` (140 ms) a held key also moves on when the next photo has only its preview or small picture. While photos follow each other quickly, up to 3 times the number of decodes are held ahead, at most 28 photos, and no more than a quarter of the free memory at 16 MiB (`SHOWN_LEAST`) each. Those decodes run at a lower thread priority and with a quarter of the threads (`GENTLE_SHARE`), so the window keeps answering.

| Offset | Content |
| --- | --- |
| State 2008 | Time of the last quick step (`RAPID`) |
| Photo page 4024 | Decoded ahead while photos follow each other quickly (`GENTLE`) |

`transactions/xpv-winui-hold.batch` takes the limits above from the machine; they were fixed at 8 decodes and 12 photos. It also places the filmstrip directly while a key is held: the row used to glide after steps that came faster than the glide, so places on one side stayed empty.

### Motion

All of it follows the Windows setting for animations.

| What | How |
| --- | --- |
| Single step to a new photo | Slides in 72 DIP from the side of travel, 220 ms. Not while a key is held |
| Zoom by key, button or double click | 140 ms. Not for wheel, pinch or drag, which must follow the hand |
| Dock, message, photo info panel | Fade and rise 17 DIP, 160 and 200 ms |
| Settings, gallery, keyboard shortcuts | The page fades in 160 ms while its content comes in with WinUI's `EntranceThemeTransition`: 40 DIP from below, 60 DIP from the right for the shortcuts. Closing fades out |
| Edit form in the photo info panel | Opening, saving and cancelling: form and cards fade in 180 ms and move 17 DIP in 220 ms, while the panel goes to its new height in 280 ms (`panel_glide`) |
| Photos in the gallery | Glide to their new places when the view, the size or the window changes; small pictures fade in 120 ms, or are there at once when they were kept on disk; the one under the pointer comes 5 % closer |
| Buttons | Background changes over 120 ms |

### Animation

`transactions/xpv-winui-animation.batch` plays animated GIF, PNG and WebP files. The first frame appears as any photo does. Then a low-priority thread looks at the first bytes of the file, never at its name, and ends at once when nothing moves.

The thread builds each whole frame in its own memory, waits until it is due and posts it. The window copies it into one `WriteableBitmap` and signals the thread, so at most one frame is on its way.

- GIF: Windows' decoder gives the frames, their places, delays and disposal; XPV puts them together.
- WebP: Windows' decoder gives whole frames.
- PNG: Windows shows only one picture of an APNG. XPV reads the chunks and wraps the data of each frame as a PNG in memory, which Windows decodes. Every chunk length and frame size is checked first. Places, disposal and blending are XPV's.

The number of repeats in the file is kept; a GIF without one plays once. After the last one the last frame stays. A delay of 10 ms or less becomes 100 ms, as in browsers. A late frame moves the later ones, none is skipped. Playing pauses while the window is minimized and stops when another photo opens. A damaged frame ends it.

A photo turned on screen, one with an EXIF orientation, and one above `ANIM_MOST` stay still. Zooming in enlarges the frames; the full-detail decode is off, as they already have every pixel.

| Name | Value | Meaning |
| --- | --- | --- |
| `ANIM_MOST` | 2^24 pixels | Largest frame. Up to three frames are in memory, and one in the window |
| `FILE_MOST` | 2^28 bytes | Largest APNG, which is read whole |

State offsets 1576 and 1584 hold the player's page and whether the animation has the picture. Message `WM_APP` + 16 brings a frame, or the end.

| Page offset | Content |
| --- | --- |
| 0, 8, 16 | Message window, stop, event |
| 24, 32, 72, 80, 88 | Width, height, frames, kind, repeats left |
| 40, 48, 104, 120, 272 | Frame, saved frame, APNG file, decoded part, rebuilt PNG |
| 96, 200–232, 288–312 | Disposal of the last frame; place, delay, disposal, blending of this one; rectangle of the last |
| 320, 328 | Size of the still picture, which must match |
| 336, 344, 352 | Bitmap, its memory, its image source |
| 512, 4096 | Path; metadata names |

### Full detail

When the shown scale needs more pixels than the decoded bitmap has, and `settle_ms` after the last zoom or pan input, a worker thread opens the file again and decodes the visible source rectangle plus a margin of a quarter of the client on each side: clipper on the stored rectangle (mapped back through the EXIF orientation), Fant scaler only below 100%, 32bppPBGRA converter, then the rotator. The output is at most one and a half times the client in each direction. A second `Image` shows it over the base picture, which stays visible meanwhile.

No decode starts while the visible source rectangle, without the margin, is inside the detail already shown and the decode scale is the same. The decode scale is the zoom, capped at 100%, so zooming above 100% reuses the detail too. Nothing else is cached and no decoder is kept.

One decode runs at a time and at most one request waits. Every input gives a new generation; a result of an older one is freed unshown. The worker copies in strips of `detail_strip_rows` rows and stops between strips when replaced. Returning to fit drops the detail. A failed detail decode (file deleted or changed) leaves the base picture. Closing during a decode leaves the thread and its memory to process exit.

The worker's WIC call for a region is not incremental. For a progressive JPEG the Windows codec decodes the whole coefficient set again for every request, about 1.4 GB of temporary commit for a 476-megapixel photo (see Evidence). The bitmap limit of `max_dib_bytes` and the source limits are checked before every allocation.

| Name | Value | Meaning |
| --- | --- | --- |
| `zoom_max` | 8 | Screen pixels per source pixel |
| `wheel_notch_factor` | 1.25 | Zoom per wheel notch and per `+` |
| `settle_ms` | 60 | Quiet time before a detail decode; the timer exists only during a gesture |
| `detail_margin` | 1/4 of the client | Extra source area decoded on each side |
| `detail_strip_rows` | 256 | Rows per copy between cancel checks |

`F11` and `Alt+Enter` toggle fullscreen and `Esc` leaves it; otherwise `Esc` closes the window. The photo element takes focus without a click. Keys pressed before it has focus are ignored. These keys act once per press; holding them does nothing more. A photo that appeared while the window was fullscreen gets its window size when fullscreen is left, unless the user had moved or resized the window before.

| State block offset | Content |
| --- | --- |
| 0, 8, 16 | Start callback: frees, calls, last argument |
| 24, 32, 40 | `Loaded` handler: frees, calls, last argument |
| 48, 56, 64, 72 | Window, element, event token, handler registered |
| 80, 88 | Failure code, application |
| 96, 104, 112, 192, 208 | Class name and title strings |
| 120, 128, 136, 264 | Temporary object, content element, its `IUIElement`, application statics |
| 144, 152, 160, 168, 176, 184 | Shared record, thread, decode done, shown, decode failed, message window |
| 200, 216–256, 272 | Ready to show, bitmap and image interfaces, XAML window handle |
| 280, 288 | Window activated, `AppWindow` |
| 296, 304, 312 | `KeyDown` handler: frees, calls, last argument |
| 320, 328, 336 | `KeyDown` event token, handler registered, fullscreen |
| 344–359, 360 | Window rectangle as placed, path |
| 368–400 | Source width, height (as shown), EXIF orientation, bitmap width, height |
| 408–432 | Zoomed flag, zoom (2^24 is 100%), picture origin x, y |
| 440–480 | Client width, height, DPI, dragging, last cursor x, y |
| 488–520 | Fit zoom, canvas children, photo and detail elements |
| 528–576 | Generation, job, job thread, pending, decode scale of the detail shown (0 none), its source rectangle and size |
| 584–600 | `Canvas` and brush class names, brush |
| 608 + 40·n | Input handler n: frees, calls, last argument, event token, registered |
| 840–983 | Cross-fade: preview and older-detail images and elements, preview size and geometry, transition, class names, when the window could first be painted |

The detail job is an 8192-byte page of 8-byte fields: generation 0, message window 8, stored rectangle 16–40, output size 48–56, transform 64, stored size 72–80, cancel 88, `HRESULT` 96, pixels 104, pixel size 112–120, shown rectangle 128, done 136, interfaces 144–208, path 512. The shared record adds the stored size at 40 and the orientation at 48.

A decode failure exits with its `HRESULT`. Otherwise:

| Exit | Meaning |
| ---: | --- |
| 0 | Every delegate that was created was freed once |
| 1–6 | State block, bootstrap, `RoInitialize`, class names, application statics, callback object |
| 7, 8 | `Start` failed; the callback did not run exactly once |
| 9 | The `Loaded` handler ran more than once. A window closed before `Loaded` is a normal close |
| 11–21 | In the callback: application, window and content creation, `put_Content`, handler, `Activate` |
| 31 | `remove_Loaded` failed |
| 41, 42 | The callback object, or the `Loaded` handler object, was not freed exactly once |
| 50–53 | Message window, title, window handle, `IImage` |
| 54–57 | DIB, `WriteableBitmap`, pixel buffer, `Image` properties and size limits |
| 58, 59, 60 | `KeyDown` handler or registration; `remove_KeyDown`; the handler object was not freed exactly once |
| 61, 62 | `AppWindow`; tab stop and focus visuals |
| 63, 64 | `Canvas`, brush or children; input handler or registration |
| 65, 66 | An input `remove_` failed; an input handler object was not freed exactly once |

The start callback always returns `S_OK`: a failing `HRESULT` makes XAML end the process with `0xC000027B`. The verifier does not check COM reference counts or the raw memory copies.

### Steady browsing, memory and detail

`transactions/xpv-winui-steady.batch` changes the parts below. Where an earlier section says otherwise, this one holds.

#### Browsing

`keep_page` puts the photo that leaves the window back among the decoded ones, and `ahead_fill` keeps `BEHIND` photos behind the current one as well as those ahead, so a step back needs no decoding. When no key is held the next photo in the other direction is decoded too. A photo picked in the gallery starts from its own small picture or an empty window (`not_other`), never from the photo shown before. The filmstrip does not move while photos change fast (`RAPID`).

#### Memory

`memory_for` gives the bytes that decoded photos may take; decoders running together may take twice that. It is never more than a quarter of the free memory.

| Setting | Limit |
| --- | --- |
| Automatic | 1/32 of the free memory, 96 to 256 MB |
| Saver, Balanced, Performance | 96, 192, 1024 MB; the first two also use fewer threads for small pictures |
| Custom | `MemoryLimit` |

It bounds these caches. The decoders themselves share a second limit, the gate: `gate_set` allows them twice that memory or as much as one zoomed photo may take (`whole_most`), whichever is more. Before a photo is decoded ahead or a small picture is made, `gate_in` reads the size of the photo and waits until the running decoders leave room for it. The photo that is open and the one that is zoomed do not wait, but are counted. `weight` takes 4 bytes a pixel, 8 for a progressive JPEG and half a byte for a baseline one; photos under `WEIGHT_LEAST` are not counted. A photo larger than the limit is decoded alone, so one very large file can still go beyond it. Small pictures of JPEGs come from XPV's own decoder at reduced size; Windows' decoder is used when that fails.

#### Gallery

Finished small pictures wait in a line, and `line_take` puts them on screen for a few milliseconds at a time, so input is answered between them. Leaving a folder stops its search (`lister_stop`). The shape of each photo seen is kept in one file beside the small pictures (hashes of paths, width and height, at most 65,536), so a folder is laid out right at once; its scroll place is kept until XPV closes.

#### Decode size

`room_for` decodes for the window instead of the whole screen. After the window changes size, `refit` waits `REFIT_MS` and decodes the open photo once more, so that each decoded pixel is one pixel of the screen. Before, a photo decoded for the screen was resized again by the graphics card.

#### Detail from memory

When the whole photo (4 bytes a pixel) fits in `whole_most` (1/8 of the free memory, at most 1 GB, with Automatic and Performance; otherwise the limit of `memory_for`), the first zoom decodes all of it (`whole_made`), and later zooms and moves copy or scale the visible part from memory (`whole_part`), without waiting and without a fade. Its size is computed like the layout (`g_place`), so it is not resized again. The pixels go when another photo opens. Larger photos keep the decode of the visible part, after 60 ms of quiet. `zoom_blocks` makes a sharp square of each source pixel, from `EXACT_FROM` on or as `ExactPixels` says. For a photo that does not fit, Windows decodes the visible part as it is and `zoom_blocks` enlarges it.

#### Crash in the JPEG decoder

`jf_decode_part` decodes one part of a baseline JPEG on its own thread. It copied the data up to 128 KB beyond the start of the next part, but `jf_room` keeps only 64 KB behind the end of the data. When the data ended close to a megabyte boundary, XPV ended with 0xC0000005. A part ends where the next one starts, so it now copies 64 KB from there.

#### Window at the start

The window stays unseen until WinUI has drawn its photo or preview and one frame more (`veil`, `drawn`, `unveil`), at most `VEIL_MOST`; then it is shown in any case. [How it opens](#windows-opening-animation). Without a photo it waits for the gallery's first frame. With `Opening` at 1, `window_back` restores place, maximized state and full screen. A place whose title bar is on no screen is not used.

| Name | Value | Meaning |
| --- | --- | --- |
| `BEHIND` | 2 | Photos kept behind the current one |
| `REFIT_MS` | 150 ms | Rest after a change of size, timer 18 |
| `VEIL_MOST`, `HOME_MS` | 700, 100 ms | Longest time unseen, timer 19; wait for the gallery's first frame |
| `LINE_T` | 17 | Timer of the line of small pictures |
| `EXACT_FROM` | 300% | Zoom from which pixels are sharp squares |
| `WEIGHT_LEAST` | 32 MB | Smaller decodes are not counted |
| `GATE_NAME` | 0x5850 | Window property that leads the decoder threads to the gate |

| Offset | Content |
| --- | --- |
| State 1600–1640 | Line of finished small pictures: first, last, their place, taking them now, clock and its frequency |
| State 1648 | The gate: lock, bytes in use, most |
| State 1656, 1672 | Shapes seen; list being made |
| State 1680, 1688, 1696 | The whole photo (path, pixels at 4096); the last part came from memory; zoom drawn with sharp squares |
| State 1704, 1712, 1720 | Tries of `refit`; window unseen (1 waits, 2 drawn, 3 gallery); window restored |
| Detail job 8000–8119 | May keep the whole photo, its pixels, they were there before, WIC objects |

### Regions of huge photos, and no process left behind

`transactions/xpv-winui-regions.batch` changes the parts below. Where an earlier section says otherwise, this one holds.

#### Progressive JPEG

The scans are read row by row through an index of where each row starts, so no more than a few rows of coefficients are in memory. `photo_index` keeps a compact form of that index, and `jy_region` decodes any rectangle from it at 1/1, 1/2, 1/4 or 1/8, for baseline files too. Every read of scan data may pass its end by at most `JY_PAST` bytes, which are there and zero.

#### HEIC grids

Grids up to `HX_BIG` pixels are accepted, before 201326592. For a page the tiles are decoded one at a time and halved up to three times (`hx_halvings`, `hx_reduced`). `hx_region` decodes any rectangle at the same four sizes. Both need more than 3 tiles, 8 bits, and tile sides that the reduction divides; other files take the old path.

A page without its own full picture gets a stream of 1080 bytes, a run-length bitmap that holds only the size (`image_hollow`, `hx_shell`). Windows' bitmap codec refuses the other kinds without pixels.

#### How small a picture may be read

A picture read at a reduced size is scaled once more for the screen. It has at least twice the shown size on both sides, or the shown size where twice would be more than `HX_DENSE` or `PART_DENSE` pixels. With 1.5 times, a test file differed from the area average by 2.29 on average, with 3 times by 0.65.

#### Zoom

Photos of `INDEX_LEAST` pixels or more are not decoded whole. The window keeps their index (`whole_other`, `photo_gone` free it with the photo), made at the first zoom or `PREP_MS` after the photo was shown, but not ahead of time with the memory setting Saver. `index_part` decodes what the window shows; a move or a zoom with the same scale does not cancel the part under way. A block that a worker still reads is freed by that worker. When the index cannot be made, the old path is used.

`decode_worker_page` no longer decodes a photo a second time after a fast preview that has all its pixels (`page_frame`). `weight` and `gate_set` follow the smaller need of the decoders, and `allocate` refuses bitmaps above 268435456 bytes.

Above 300% the colours of large photos were not converted for the screen. They are now, in both paths.

#### Spare

It is off by default, so closing the last window leaves no process. When it is on, it starts only while battery saver is off and less than `SPARE_FULL` of the memory is in use, and `spare_rest` asks both again every minute. A spare that waited `SPARE_MOST` ends.

| Name | Value | Meaning |
| --- | --- | --- |
| `JY_PAST` | 4096 | Bytes behind the scan data that a decoder may read |
| `HX_BIG` | 536870912 | Most pixels of a HEIC grid |
| `HX_DENSE`, `PART_DENSE` | 33554432 | Most pixels of a picture that is read at twice the shown size |
| `INDEX_LEAST` | 32000000 | Pixels from which a photo is zoomed from its index |
| `PREP_T`, `PREP_MS` | 20, 400 ms | Timer that makes the index ahead of the first zoom |
| `SPARE_T` | 21, 60 s | Timer of a waiting spare |
| `SPARE_MOST`, `SPARE_FULL` | 30 minutes, 90% | Longest wait; memory in use from which no spare waits |

| Offset | Content |
| --- | --- |
| State 1664 | Clock when the spare began to wait |
| State 1680 | Block of the open photo: path at 0, kind at 4072 (0 pixels, 1 nothing, 2 JPEG index, 3 HEIC grid), index at 4080, pixels at 4088 |

### Tiles, colour card and kept pages

`transactions/xpv-winui-tiles.batch` changes the parts below. Where an earlier section says otherwise, this one holds.

#### Tiles of a huge photo

`index_part` keeps what it decoded, so moving back or zooming again needs no file. For each reduction (1/8, 1/4, 1/2, 1/1) the photo is a grid of tiles of `TILE` pixels in reserved address space (`tiles_open`). Memory is committed for a tile when it is stored (`tiles_store`, `tile_keep`). `tiles_missing` finds the smallest box around the tiles that are not there, one region job decodes it, and `tiles_join` puts the window's part together. When the limit is reached the tile that was used longest ago goes (`tile_oldest`). The limit is the memory setting's, half of it while the block below exists.

`index_ahead` also decodes the whole photo at the size just above the fitted one, 1.25 times, as one block (`mid_part`). So the first zoom steps need no decoding. With the memory setting Saver it is not made ahead of time.

Graphics memory holds one bitmap for the fitted photo and one for the visible part, each at most the window's size and its margin. The tiles are in main memory, so graphics memory needs no budget of its own.

#### TIFF and PNG

`rx_region` decodes a rectangle of a TIFF at the four sizes and is tried when `hx_region` refuses the file. Files that it does not read take the old path.

PNG cannot be read from the middle, so it is still decoded whole. Up to `P_MOST_FREE` bytes it is now decoded on several threads (`p_most`), but only for a photo that the person waits for and with `P_FREE` bytes of memory free. Otherwise the limit stays `P_MOST`.

#### Colour card

The photo info panel has a card with three records: 93 `Profile`, 94 `Screen` and 95 `Converted` (`profile_card`, `profile_records`). The readers of the colour code note what the file said (`P_SAID`), and `c_screen` whether the screen's own profile is used (`D_OWN`). Names from a file are at most 40 letters and only ever the text of a `TextBlock`. `Converted` is one of: Yes; Yes, except with transparency (a profile with tables); No, it matches the screen; No, turned off in settings; Unknown.

#### Kept pages

A photo that the person waited `PAGE_SLOW` or longer for is kept on disk at the size of the screen, without loss. `decode_worker_page` looks there first (`page_read`), also for photos that are decoded ahead, but only `decode_now` leads to a new file (`page_kept`, `page_write`), so browsing does not write.

- **Name:** SHA-256 over the photo's size and time of change, `XPVpage1`, the size it is made for, the turn, and the path. A changed photo gets a new file.
- **Content:** 64 bytes (`XPVpage1`, width and height, result, full size, orientation), then the pixels with the photo's own colours. The match to the screen comes after, so another screen can use the same file.
- **Not trusted:** the width and height must fit the size that was asked for, and the file must have exactly their length. Otherwise the photo is decoded and the file replaced.
- **The same rules** as for [small pictures](#small-pictures-on-disk): folder, switch, one limit for both together, writing through a `.new` file, and nothing from the cloud or from files that Windows encrypts.

| Name | Value | Meaning |
| --- | --- | --- |
| `TILE` | 512 | Side of a tile; 256 and 1024 were not better on two photos |
| `P_MOST_FREE`, `P_FREE` | 402653184, 6442450944 | Most bytes of unpacked PNG data on several threads; free memory that it needs |
| `PAGE_SLOW` | 100 ms | Shortest wait after which a page is kept |
| `PAGE_MOST` | 64 MB | Most bytes of pixels in one kept page |

| Offset | Content |
| --- | --- |
| Page 4016 (`SINCE`) | Clock when the person began to wait, or 0 |
| Block of the open photo | Block just above fit at 4016 and 4024, clock 4032, bytes in use 4040, tile count 4048, tile map 4056, tiles 4064 |
| Detail job 8128 (`J_MOST`) | Most bytes of tiles |

### Gallery tools, selection, settings page, filmstrip and flight

Five transactions, each rooted at the one before. Where an earlier section says otherwise, this one holds.

| Transaction | Content |
| --- | --- |
| `xpv-winui-organize` | Gallery list, selection, batch actions, favourites, ratings, the cache's limit and photo details |
| `xpv-winui-preferences` | Settings page, visual editors, settings file |
| `xpv-winui-strip` | Filmstrip on four sides |
| `xpv-winui-flight` | A photo grows out of its tile and shrinks back |
| `xpv-winui-smooth` | Opening from the gallery, small pictures, zoom, and faults found in the four above |

#### Gallery list

The list in s+LIST is the shown list: sorting and grouping reorder its name pointers, filtered names are kept
aside, so the viewer follows the gallery. Records (size, time, shape, rating) are read by 4 low-priority threads
through meta_look only when the order or a filter needs them; readers are told to stop, never waited for, and each
frees its job with its last message. Layout places each group with a 36 DIP header; 32 pooled TextBlocks serve the
headers in view. A watcher thread waits on the view's folders (names only), gathers 300 ms, and the window relists
and merges: kept photos keep their name address (pictures are cached by it). Duplicates: equal sizes only are
hashed with SHA-256 on a lowest-priority thread; cloud-only files are skipped.

Closing: the message window goes with the main window's `WM_DESTROY` (`colour_window`). Before, a timer could still lay out the gallery after XAML had let go of its tree, a crash on close that the earlier builds had too.

#### Selection and batch actions

Block of 64 KB at s+2152, made on first use. Selection and favourites are tables by full path (FNV-1a, ASCII case folded, compared
with CompareStringOrdinal); records never move, so workers may read while the window adds. Commands are posted to timer 24 so that
dialogs never open inside an event. Jobs: header + 32-byte items (path, new path, outcome, temporary path) + letters; one job at a time.
Copy/move/delete use IFileOperation with a progress sink (cancel = refusal in Pre*; a delete without TSF_DELETE_RECYCLE_IF_POSSIBLE is
refused and asked about again). Outcomes are checked on disk, not taken from the call. Rename: all checks, journal
%LOCALAPPDATA%\XPV\rename.journal (share 0, 256 MB at most; lines temp, old, new; "B" after step 1, "A" before a rollback; rename.journal.N while a line is open), temporary names, new names, never MoveFile over a
file. Sizes, dates and stars are read on workers.

Cancel takes effect at once: `pick_click` sets the job's flag, `pick_operation` stops filling the queue, and the progress sink returns `E_ABORT`. A photo that another program holds open for a moment is tried again before it counts as failed (`pick_rate_one`, `pick_move`), and XPV's own temporary files are always taken away (`pick_gone`). The gallery's keys (`F`, `Delete`, `F2`, `0` to `5`, `Ctrl+A`, `Ctrl+C`, `Ctrl+X`, `Ctrl+Z`, `Esc`) are fixed; the viewer's `F` is in the key table.

#### Settings page and settings file

The main XAML holds the simple cards (sections of other categories collapsed); the filmstrip, editor
and shortcut parts are made when first shown. Events only queue work; timer 25 does it (so nothing is taken apart inside
its own event). Cards move between up to three columns by the width. State: one block at s+2160 (16 KB).
Settings file: JSON {"format":"XPV settings","version":1,"settings":{name:number|string}}, at most 64 KB, names and
ranges from one table; anything unknown, repeated or out of range refuses the whole file. Folders: at most
16 "X:\\..." paths, only exported when ticked.
Photo bar order: `Menu` and `Bar` letters as before, plus '*' after a command (other look: name shown in the bar, name hidden
in the menu's top row), '_' flexible space (bar, at most 4), '>' start of the More submenu (menu, once). Older versions
drop unknown marks. bar_hidden decides what does not fit, for the real bar and the preview alike.

#### Filmstrip on four sides

`HKCU\Software\XPV` (DWORD): `FilmSide` 0 bottom, 1 top, 2 left, 3 right; `FilmSize` 32–160 (72); `FilmGap` 0–24 (4); `FilmMost` 10–40 % (25); `FilmHide` 0–10000 ms (2500); `FilmStay` (as the photo bar); `FilmRoom` (0).

`film_layout` picks a mode: 1 joined (bottom, not reserved, default delay and visibility: inside the
photo bar's grid), 2 own panel, 3 reserved band. In mode 3 `film_area` shrinks the client that `apply` fits and decodes for,
and `film_zplace`, `film_preview`, `film_zoom_at` shift by the left or top band. Block at state+2168 (VirtualAlloc, 4096).
Timer 26 hides a mode 2 panel. Changing the side makes new buttons (`film_unbutton`): moving the live ones made WinUI lose its whole accessibility tree.

#### Flight

`fly_run` moves only the composition visual of the `Canvas` that holds the picture elements (offset, scale and an inset clip) for 230 ms, block at state+2184, timer 28. It never waits for a decode, takes no pointer input, and any key, wheel turn, press or new photo ends it in its final state (`fly_end`). There is no flight when Windows' animation effects are off, in the list view, when less than half of the tile is in view, or when no picture of that very photo is there yet; the page then only fades.

#### Opening from the gallery

A photo picked in the gallery is decoded from the moment the pointer is pressed. The gallery stays up to 150 ms so
the viewer opens sharp; after that it opens with what there is and the sharp picture fades in. A decode nobody wants
any more stops (JPEG only), frees its memory and keeps no partial picture.

A decode that is stopped before it begins reports `OP_ABORT` as well (`ahead_worker`); reported as done, it would have no bitmap and `show_now` would end the program with 54. A JPEG decode that is stopped later must not fall back to Windows' codec: `decode_worker_page` tests the cancel word before it calls `page_frame`. Block at state+2176, timer 29.

#### Small pictures

A file of `HEAVY_BYTES` or more in view, for which neither the thumbnail inside it nor the DC-only decode works, is
given back to the window before it is decoded (`heavy_wait`, `heavy_back`) and noted (`G_HEAVY`). `gather_tiles` starts
the other tiles in view first, and such long ones only while at most half the threads are busy. So progressive JPEGs do
not wait for large baseline ones. The rest of the folder gets a quarter of the threads.

#### Photo details kept on disk

`meta_look` gives the file size, time of change, size in pixels, EXIF orientation, date taken (camera's local time) and rating of a photo.
It keeps them in `XPVmeta1` in the same folder: 65,536 records of 64 bytes, each with a checksum, found by a SHA-256 of the path; no names.
A record counts only while size and time of change are the same. JPEG and plain TIFF are read directly (XMP's rating before EXIF's, as
Windows does; XMP's `CreateDate` when EXIF has no date); other formats through Windows' property system. Nothing is kept for photos that are
only in the cloud or encrypted by Windows, or with the switch off.

#### JPEG with restart markers

A part of the scan that ended inside a restart interval took the wrong end for its data: `end // ri` was rounded down in both forms of `jf_decode_part` and in `jy_index_part`, so only 64 KB of the last interval were there and a longer one was read past its end (0xC0000005). All three now round up. Earlier builds have the fault.

`gate_out` does nothing when the window's gate is gone, so closing during a decode no longer ends with 0xC0000005.

### Scrolling, zoom start, small pictures and deleting for good

`transactions/xpv-winui-fluid.batch` follows `xpv-winui-smooth`. Where an earlier section says otherwise, this one holds.

#### Scrolling

Each tile used to be made with its ring, check mark, heart and stars, 32 tiles at once, in the middle of a scroll. Now `pick_over` makes these four parts for a tile when its photo is first selected, a favourite or rated, a sheet has 8 tiles, and `sheets_ahead` (timer `AHEAD_T`) makes the sheets that will be needed one at a time while nothing else happens. `list_heads` returns at once when no group header is in view and none is left to hide (`LS_HEADED`).

#### Start of a zoom

Windows does not pass a thread's priority on. Decoder threads made by a low-priority thread ran at normal priority and held back the window. `crew_like` gives each new thread the priority of its maker, and `detail_worker` runs below normal.

#### Small pictures of large photos

- At 1/8 size only the DC value of a block is used (`jf_dot`). `jf_pairs` makes a table of 2^`JF_PAIRB` entries for each component that passes several AC codes at once (`jf_pair`, `jf_skim`).
- A small picture made in the background is decoded on one thread and in one pass when the file is smaller than `JF_ONCE`: more photos at once instead of more threads for each. PNG uses `GENTLE_SHARE` in the same way.
- Decoder threads that wait for each other sleep (`WaitOnAddress`, `WakeByAddressAll`) and no longer spin.

#### Deleting for good

Windows prepares every file of a delete before it refuses the first one, about 40 s for 4,000. `pick_operations` now asks about one file first; the sink refuses this probe too, so it deletes nothing. If the Recycle Bin refuses that file, `pick_alike` marks the files beside it that have the same attributes, are at least as large and have a path at least as long, and the rest are asked about in the same way. `pick_purge_worker` waits up to a second for a file that something is reading, such as XPV's own small pictures (`pick_erase`).

| Name | Value | Meaning |
| --- | --- | --- |
| `AHEAD_T` | 30 | Timer that makes tiles ahead of a scroll |
| `LS_HEADED` | 408 | In the list's block: groups at the last layout of the headers |
| `GENTLE_SHARE` | 2 | Threads in the background: the processors divided by this |
| `JF_PAIRB`, `JF_PAIRS` | 11, 16384 | Bits looked up at once; bytes of one table |
| `JF_PAIR`, `JF_C_PAIRS` | 10813440, 240 | Place of the tables in the decoder's memory; of the table's address in a component |
| `JF_ONCE` | 16777216 | A larger file is decoded in parts in the background too |
| `PJ_PROBE` | 192 | In a job: 1 while one file is asked about |

### Address bar, Esc and the window's animations

`transactions/xpv-winui-return.batch` and `transactions/xpv-winui-address.batch` follow `xpv-winui-fluid`. Where an earlier section says otherwise, this one holds.

#### Esc and the window's animations

- `gallery_pick` sets `LS_PICKED`. While it is set, `key_esc` opens the gallery again instead of closing the window, also when XPV was started with a photo. Esc in the gallery goes back to that photo and clears it, so the next Esc closes.
- A waiting spare switches Windows' transitions off to stay unseen. `presented` switches them on again (`DwmSetWindowAttribute`, `DWMWA_TRANSITIONS_FORCEDISABLED`), so its window minimises, maximises and restores like any other.
- A window hides (`ShowWindow`) before its content is taken down, so Windows fades it with the photo in it.

#### Address bar

- `list_crumbs` runs when the folder shown changes. It makes the parts of the path (`nav_crumbs`), the title, which comes in from the side that the folder lies on (`nav_title`, `nav_way`), and asks for the folders inside. When the page is only opening, the parts wait for the timer `LS_T_CRUMBS`, so the photos come first.
- The disk is read on a worker only (`nav_ask`, with `brancher` for lists of folders and `nav_goer` for a typed address). Each kind of question has a counter at `LS_NAV_N`; `nav_ready` drops an answer that is not the newest, and another folder makes the answers about an address or a menu old.
- A typed address is untrusted. It is cut at 1,500 characters, made absolute with `GetFullPathNameW`, must then begin with a drive (network paths are rejected), and must exist. The path of a file stands for its folder. Names go into the page as text of the elements, never into its XAML.
- The bar at the bottom stands above the photos. `scroll_to` and `tile_focus` leave `LIST_ROOM` under the last row, and the bar gives way to the one of the selection.
- After a move with the address bar or a key the first photo in view takes the keyboard (`LS_MOVED`), unless the list would have to scroll for it. The pane keeps the keyboard when a folder is chosen there.
- `gallery_fill` scrolls straight to the place wanted in another folder (`LS_WANT`). It scrolled to the open photo first, and a layout in between could keep the list there.

| Name | Value | Meaning |
| --- | --- | --- |
| `LS_PICKED` | 960 | In the list's block: 1 when the photo was opened from the gallery |
| `LS_BUILT` | 968 | The page and folders that the address was made for |
| `LS_PARTS` | 976 | Parts of the path |
| `LS_EDITING` | 984 | 1 while the address is typed |
| `LS_CHIPS`, `LS_MENU` | 992, 1000 | Folders inside the shown one; folders in the open menu |
| `LS_MENU_K` | 1008 | The part of the path that the menu belongs to; `NAV_ROOTS` (99) for the house |
| `LS_NAV_N` | 1016 | Counters, 8 bytes for each kind: `NAV_CHIPS` 1, `NAV_MENU` 2, `NAV_GO` 3, `NAV_HINT` 4 |
| `LS_MOVED` | 1056 | 1 from a move with the address bar or a key until the photos of the new folder take the keyboard |
| `LS_ADDRESS` | 1064 | The typed address, up to 1,500 characters |
| `LS_C_TYPING`, `LS_C_ENTER`, `LS_C_ESC` | 416, 432, 448 | Cells of the address box's delegates |
| `LS_T_CRUMBS` | 24601 | Timer, 150 ms after the page opens |
| `CHIPS_MOST` | 60 | Folders shown as buttons; the rest are in a menu |
| `LIST_ROOM` | 88 | Room under the last row for the bar |

### Photos of the folders inside

`transactions/xpv-winui-scope.batch` follows `xpv-winui-address`. It takes away the button **Subfolders**, whose word did not say what it does.

- Beside the number of photos are two radio buttons, commands 12 and 13: **This folder only** (**Gallery folders only** in all photos) and **With folders inside**. `nav_chips` shows them (letter 23071) only when there are folders inside. `list_marks` sets them and their words. A list less than 720 pixels wide has the choice under **More** instead (`list_fit`).
- `list_spawn` makes the list's block when there is none yet (`list_of`), so the first list too heeds `GalleryFlat`. It showed the folders inside whatever was kept.

### A fresh flyout for each menu

`transactions/xpv-winui-menus.batch` follows `xpv-winui-scope`. In a `MenuFlyout` of WinUI 2.7.2 that was closed by a click on an item, the first click is lost each time it opens again. So the four buttons of the gallery's bar call `on_menu_fresh` (cell `LS_C_FRESH`, 464) on their click, which comes before the button opens its menu: it moves the items into a new flyout with the same placement and gives that to the button. The items keep their names, handlers and marks. The viewer's own menu is a `CommandBarFlyout` and does not have the fault.

### The window waits for WinUI's frame

`transactions/xpv-winui-veil.batch` follows `xpv-winui-menus`. `drawn` used to uncloak the window 16 ms after the photo was given to WinUI. When the photo was ready before WinUI had drawn anything, the window came up black. Now `frames_wait` follows `CompositionTarget.Rendering`: the second event after the photo means that the frame with the photo is drawn, and `on_frame` then takes its handler off and starts the 16 ms. `VEIL_MOST` still ends the wait in any case, and the old timer is used when the event cannot be had. The handler's block of 4096 bytes holds the delegate's counts at 0, the window at 24, the event token at 32, the number of events at 40 and the factory at 48; it stays until the process ends. The handler never reads the window's state block, so a window closed meanwhile does no harm.

### Leaving the settings

`transactions/xpv-winui-exit.batch` follows `xpv-winui-veil` and changes four functions.

- `dock_show` clears the mark "pointer over the photo bar" (state offset 1288) when it hides the bar. A bar that is out of hit testing gets no `PointerExited`, so after a click on its gear the mark stayed, and the wheel went on changing photos as it does over the bar.
- `invoke_wheel` zooms whenever `Ctrl` is held, over the bar too.
- `settings_close` leaves the page where it is when the settings lead back to the gallery (block offset 960). `outside` then takes it away and opens the gallery in the same turn of the message loop, so no frame shows the photo below. The page used to close first and the gallery came 1 ms later, while the page was already fading.

### Windows' opening animation

`transactions/xpv-winui-open.batch` follows `xpv-winui-exit`. Windows animates a window only when it is shown for the first time, and XPV's was shown while it was cloaked, so the animation ran unseen. Hiding and showing it again does not repeat it.

- `held`, called by `window_proc`, takes `SWP_SHOWWINDOW` (64) out of the flags of `WM_WINDOWPOSCHANGING` (at 32 in `WINDOWPOS`) until the photo is drawn. WinUI takes the window for shown and draws into it. This holds for a waiting spare too, whose photo therefore comes later than when the spare was shown cloaked: 147 instead of 69 ms.
- `appear` is the real first show, for `unveil` and `home_shown`: transitions on, cloak off, `ShowWindow`, `SetForegroundWindow`. `home_shown` leaves `VEILED` at 3 so that `held` lets go.
- A full screen gets no animation from Windows. It is shown cloaked as before, because its first frame was black more often when it was held. `window_back` marks it (state offset 336) before it sets the place.

## Setup

`XPV-<version>-setup-x64.exe` installs XPV for the current user, without administrator rights and without a connection. Four programs rooted at `graph/XPV.xax` make it:

| Batch in `tools` | Program |
| --- | --- |
| `xpv-setup.batch` | The setup, which does the work. The same file, without anything behind it, is `Uninstall.exe` |
| `xpv-setup-ui.batch` | The window of both, in WinUI 3 |
| `xpv-setup-probe.batch` | Exits 0 when the Windows App Runtime starts with the versions that `XPV.exe` asks for |
| `xpv-setup-pack.batch` | Joins the setup, XPV's files, the window, the probe and Microsoft's runtime installer. It exits 1 for a damaged `setup.json`, 2 for a missing file, 3 for a Microsoft file that is not the pinned one and 4 when it cannot write |

`setup.json` holds the version and the pins of Microsoft's files. Build the batches like the [icon programs](#icons), put `WindowsAppRuntimeInstall-x64.exe` and `Microsoft.WindowsAppRuntime.Bootstrap.dll` into `build`, and run `build\xpv-setup-pack.exe` from the repository root.

Behind the program lie the `ITEMS` (7) files, then a table of `ENTRY` (256) bytes for each: name, offset at 160, size at 168, SHA-256 at 176. The last 96 bytes are the mark `XPVSETUP`, the table's offset, the number of files, the version at 32 and the table's SHA-256 at 64. Every offset, size and name is checked before use and every file against its hash before it is written.

Opened by hand, the setup first makes sure of the runtime: it runs the probe in a folder of its own under `%TEMP%`, and only when that fails Microsoft's installer with `--quiet`. Then it opens the window, which starts the same setup again with `/quiet` for the work. When the window is closed without installing, a runtime that was added goes again, as far as Windows allows (below). With `/quiet` there is no window, and the setup:

1. Makes sure of the runtime in the same way.
2. Writes the new files beside the old ones as `.new`.
3. Ends a waiting spare with `XPV.exe /?endspare`. When a window is open it stops with 3; the setup's window then says so and tries again until XPV is closed.
4. Puts all files in place, or none: the old ones are kept as `.old` until all are there.
5. Writes the same **Open with** values as the [settings](#file-types), never a default app. An update leaves them off when they are off.
6. Adds the Start menu entry and the entry in Windows' installed apps. `RuntimeAdded` there names the packages of the runtime of which the user had none before: bit 0 main, 1 singleton, 2 and 3 the lifetime managers (DDLM) for x64 and x86, 4 framework.

`Uninstall.exe` puts Windows back to how it was before XPV, but for one shared package of Microsoft. It removes:

- XPV's files, Start menu entry and entry in the installed apps
- settings, favourites, small pictures and kept photos (`HKCU\Software\XPV`, `%LOCALAPPDATA%\XPV`)
- the **Open with** values, and for every file type the choice of XPV as default app, so that Windows' own default is back. An earlier choice of another app cannot be restored: Windows forgets it when XPV is chosen, and lets no program set one
- what Windows itself noted about XPV: recently used apps, notices about default apps, its name and its compatibility entry
- the packages in `RuntimeAdded`, version 2.7.2 only. Windows keeps them when an app from the Store needs them. It cannot tell this for other apps, which would ask for the runtime again

One thing stays: the framework package `Microsoft.WindowsAppRuntime.2` (x64 and x86). `Uninstall.exe` asks for its removal, and Windows refuses with 0x80073D02, "in use", even when no process has it loaded. `Remove-AppxPackage` gets the same answer (EXECUTED on Windows Server 2025, whose image already held the framework, 31 December 2026: as administrator and without, with the other packages gone and no longer provisioned, and for two minutes). It is shared, does not start anything and is used again by the next app that needs it.

When another copy of XPV, such as the portable one, has registered itself for photos, the third and fourth stay. A running program cannot delete itself, so `Uninstall.exe` moves to `%LOCALAPPDATA%\Temp`, and a `RunOnce` value deletes it at the next sign-in.

| Exit code | Meaning |
| --- | --- |
| 0, 1 | Done; refused by the user |
| 2 | The file is damaged |
| 3 | XPV is open |
| 4 | The runtime could not be installed or started |
| 5 | A file could not be written; nothing was changed |
| 6 | Windows is older than 11 |

WinUI cannot run before the runtime is there. Until then, and when it cannot be had, the setup uses Windows' own progress window and message boxes. The owner approved this on 31 December 2026, for the setup only.

### Portable copy

`XPV-<version>-portable-x64.zip` runs without the Windows App Runtime installed: the runtime's files lie beside `XPV.exe`. Two things differ from the installed copy:

- `tools/xpv-portable.batch`, rooted at `graph/XPV.xax`, takes the calls of the bootstrap DLL out of `ui_run`. Everything else is the same.
- `XPV.exe.manifest` lists the runtime's classes and the file each is in, taken from the `AppxManifest.xml` of Microsoft's framework package.

The workflow takes the files from the NuGet package pinned in `portable.json`, whose license allows it, and leaves out those for AI, search, widgets, notices, web pages and installation. The language folders and `Microsoft.UI.Xaml` must stay: without them WinUI starts, but the gallery puts its photos in one narrow column. Windows does not service these files, so a fix from Microsoft needs a new zip.

| Status | 31 December 2026, against the portable copy that needs the runtime |
| --- | --- |
| `MEASURED` | Zip 28.0 MB against 4.4 MB; 65 MB unpacked |
| `MEASURED` | Cold start to the photo 258 ms against 261 ms (median of 14, started from a shell, 24 MP JPEG); first start of a new copy 308 ms against 272 ms (6 runs); 173 MB private memory for both |
| `EXECUTED` | Photo, details, settings, menu, fullscreen and gallery: the same pixels as the other copy, no file from an installed runtime |
| `EXECUTED` | Windows Server 2022, which has no part of the runtime, and Windows Server 2025 with the runtime's libraries deleted: photo, details, settings and gallery open |
| `EXECUTED` | Windows 11 on ARM with the runtime's libraries deleted: the photo opens. Other pages `NOT RUN` there |
| `NOT RUN` | Windows 11 x64 without the runtime |

The published v1.0.0 zip was replaced by this one after the tag `v1.0.0` was made, so the tag holds the sources of the first zip. From v1.0.1 on, the tag holds the sources of both files.

### Workflow

`.github/workflows/build.yml` replays the transactions, builds XPV and compares it with `build/XPV.sha256`, runs the checks, makes the setup, the portable zip and `SHA256SUMS.txt`, and cancels, installs, updates, opens and removes XPV on a machine of GitHub, then opens the portable copy on one that has no part of the runtime. The first machine's image already holds the framework package, but not the helper packages, so the setup is not tested on a PC without any part of the runtime. It runs for pull requests, by hand and for tags `v*`; a tag also makes a draft release with the text of `CHANGELOG.md`. Its PowerShell steps are an exception to the rule against scripts, approved by the owner on 31 December 2026 for this file only. Both exceptions are to be looked at again when XAX can do these jobs.

### Benchmark

`benchmark/` holds a program that measures Time on any PC: from XPV's window appearing until the photo is visible in it; the time to start the program is not included. With it are three photos and [a guide for users](../benchmark/README.md). `tools/xpv-benchmark.batch`, rooted at `graph/XPV.xax`, is its source. It takes no code of XPV except `digits`.

```powershell
$xax = '..\XAX\compiler\bootstrap\windows\xaxc-windows-x86_64.exe'
$o = 'build\xpv-benchmark'
& $xax edit graph\XPV.xax tools\xpv-benchmark.batch "$o.xax"
& $xax verify "$o.xax" "$o.v"
& $xax resolve "$o.xax" "$o.s"
& $xax build "$o.s" benchmark\XPV-Benchmark.exe "$o.p"
(Get-FileHash benchmark\XPV-Benchmark.exe).Hash.ToLower()
```

The hashes of the program and the photos are in `benchmark/SHA256SUMS`.

- `bn_find` takes the `XPV.exe` named on the command line, else the one beside the program, else the installed one.
- `bn_ready` reads `KeepReady` and stops when it is on, because a waiting copy would be timed instead of a start. No setting is written.
- `bn_run` starts XPV with `CreateProcessW`. `bn_window` finds the window of that process by its class. XPV keeps it cloaked until the photo is drawn, and `IsWindowVisible` is true for a cloaked window, so `bn_shown` also wants `DWMWA_CLOAKED` to be 0. That moment starts the clock. `bn_seen` reads the screen's pixel in the middle of its client area until red is more than 80 above green and blue more than 30 above green: the pink square of the photos. That stops it. After 20 seconds the run counts as not seen.
- 1.5 seconds later it reads `GetProcessTimes` and `K32GetProcessMemoryInfo`, posts `WM_CLOSE` and waits. Only the process it started is ended when it does not close.
- `RUNS` is 20 and `PHOTOS` 3. The 95% value is the smallest time that at least 95% of the runs reach: the 19th of 20.
- A change to the photos, the counts or what is timed needs a new method version in the report.

Exit codes: 0 done, 1 a file is missing, 2 cancelled or **Keep XPV ready** is on, 3 XPV did not start, 4 stopped with `Esc`, 5 the result was not written.

## Checks

`tests/xpv-checks.batch` is rooted at the graph after `xpv-safe-decode` (`build/xpv-safe-decode.xax` in the build commands), and replaces its entry point with a check program for the decoder. That graph still has the 2^28 source limit. Without an argument it tests the fit, orientation and source-limit functions. With an image path it also decodes 600 deterministic mutations of that file (300 per pass, seed 2463534242) and looks for leaks. Exit code 0 is a pass.

| Exit bits | Failure |
| --- | --- |
| 0–7 | Fit |
| 8–15 | Orientation mapping |
| 16–25 | Source limit |
| 26 | Setup or file write |
| 27 | Failed decode returned a bitmap |
| 28 | Successful decode returned an invalid bitmap |
| 29 | Leak |
| 30 | Temporary file left behind |
| 31 | The unmodified image did not decode |

`tests/xpv-winui-zoom-checks.batch` is rooted at `graph/XPV.xax` and checks the zoom functions, the orientation mapping for all eight values, the 2^29 source limit, the decisions of the ready spare and the preview geometry. It takes no argument; exit 0 is a pass.

```powershell
& $xax edit graph\XPV.xax tests\xpv-winui-zoom-checks.batch build\XPV.checks.xax
& $xax verify build\XPV.checks.xax build\XPV.checks.verify
& $xax resolve build\XPV.checks.xax build\XPV.checks.snapshot
& $xax build build\XPV.checks.snapshot build\XPV.checks.exe build\XPV.checks.provenance
```

| Exit bit | Failure |
| --- | --- |
| 0 | Orientation mapping and WIC transform |
| 1, 2, 3 | Clamp; zoom about a point; visible source rectangle |
| 4, 5, 6 | Decoded size; screen length; zoom limits and wheel |
| 7, 8, 9 | `float` bits; keys; sign extension |
| 10, 11 | Source limit; fit |
| 12 | Detail already covers the view |
| 13 | Ready spare: the option value, a request's header, whether a successor is wanted |
| 14 | Preview geometry: source pixels per preview pixel and the reach before the left or top edge |

Bits above 7 do not fit in an 8-bit shell status: read the exit code with PowerShell's `$LASTEXITCODE`, not with `$?` in Git Bash.

`tests/xpv-jpeg-dc-checks.batch` is rooted at `graph/XPV.xax` and checks the preview decoder on hand-made streams, including 40000 deterministic mutations (seed 2463534242). It takes no argument and writes and removes `xpv-jpeg-check.tmp` in the current folder; exit 0 is a pass. Build it like the zoom checks.

| Exit bit | Failure |
| --- | --- |
| 0, 1, 2 | Pixels; sampling factors; restart intervals |
| 3, 4, 5 | Colour; EXIF orientation; rejected headers |
| 6, 7, 8 | Rejected entropy data; reading from a file; leaks |
| 9, 10 | Mutations; separate and repeated scans |
| 11, 12 | Cancellation; eligibility and 100 opens without a growing handle count or memory |

`tests/xpv-jpeg-eighth-checks.batch` is rooted at `graph/XPV.xax` and checks the decoder for large progressive JPEGs against libjpeg-turbo's 1/8, 1/4 and 1/2 pictures of made-up images, with 40000 deterministic mutations at each size (seeds 2463534242, 362436069 and 521288629). It takes about 45 seconds. Arguments, temporary file and build are those of the preview decoder checks.

| Exit bit | Failure |
| --- | --- |
| 0, 1, 2 | Pixels; files that must be refused; coverage of the screen |
| 3, 4 | Cancellation; leaks |
| 5, 6 | Mutations; 200 opens from a file without a growing handle count |
| 7, 8, 9 | At 1/4: pixels; files that must be refused; mutations |
| 10 | 1200 mutations decoded from memory by one thread and from a file by three: a different picture or decision, or a leak |
| 11, 12, 13 | At 1/2: pixels; files that must be refused; mutations |

`tests/xpv-format-checks.batch` is rooted at `graph/XPV.xax` and checks the QOI decoder and the icon choice on made-up files, with 4000 deterministic mutations (seed 362436069). It takes no argument and writes and removes `xpv-format-check.tmp` in the current folder; exit 0 is a pass.

`tests/xpv-format-more-checks.batch` does the same for TGA, PNM, PCX, DDS, Apple icons, raw files and JPEG 2000: 74 accepted and 54 refused files, 6000 mutations, a memory limit, a leak check and a picture decoded on several threads. Its file is `xpv-format-more-check.tmp`.

| Exit bit | Failure |
| --- | --- |
| 0, 1 | QOI pixels and bitmap header; files that must be refused, and the memory cap |
| 2, 3 | Icon and cursor choice; a picture larger than every buffer |
| 4, 5 | Mutations; 900 opens without a growing handle count or memory |

For `xpv-format-more-checks`:

| Exit bit | Failure |
| --- | --- |
| 0–5 | TGA; PNM; PCX; DDS; Apple icons; camera raw |
| 6, 7, 8 | Files that must be refused, and the memory limit; mutations; leaks |
| 9, 10 | JPEG 2000; rows shared between threads |

`tests/xpv-packed-checks.batch` does the same for TIFF, BigTIFF and GIF, with 37 accepted and 24 refused files. Its file is `xpv-packed-check.tmp`.

| Exit bit | Failure |
| --- | --- |
| 0, 1 | TIFF; GIF |
| 2, 3, 4 | Files that must be left to Windows; 6000 mutations; leaks |
| 5 | A strip shared between threads, and the same strip cut short |
| 6 | BigTIFF, by XPV and rewritten for Windows |

`tests/xpv-exr-checks.batch` does the same for OpenEXR, with 25 accepted and 16 refused files. Its file is `xpv-exr-check.tmp`.

`tests/xpv-heic-checks.batch` compares 8 HEIC files in full size and 4 in the size of a box with known hashes, and wants 6 refused. It then opens 2500 damaged files, and looks for lost handles and memory. Its file is `xpv-heic-check.tmp`. Bits: 1 pixels, 2 refused files, 4 damaged files, 8 leaks, 16 the size of a box.

`tests/xpv-webp-checks.batch` compares 13 lossy WebP files in full size with hashes of pixels that libwebp also gives, and 3 JPEG 2000 and 2 WebP files in the size of a box, and wants 6 refused. It then opens 2500 damaged files, and looks for lost handles and memory. Its file is `xpv-webp-check.tmp`. Bits: as for HEIC.

| Exit bit | Failure |
| --- | --- |
| 0, 1 | Pixels; files that must be refused |
| 2, 3 | 6000 mutations; leaks |

`tests/xpv-jxl-checks.batch` does the same for JPEG XL: 24 files in full size and 5 in the size of a box, 5 refused, 1200 damaged files. Its file is `xpv-jxl-check.tmp`. The expected pixels were compared with those of libjxl's `djxl`. Bits: as for HEIC.

`tests/xpv-png-checks.batch` calls the PNG decoder directly, so that its files can be smaller than `PNG_LEAST`, with 16 accepted and 26 refused files. Its file is `xpv-png-check.tmp`.

| Exit bit | Failure |
| --- | --- |
| 0, 1 | PNG pixels; files that must be left to Windows |
| 2, 3 | 1000 mutations; leaks, and 100 decodes of a damaged file by 15 threads |
| 4 | Through `native_stream`: a picture just above `PNG_LEAST` is decoded, one just below is not |

`tests/xpv-raster-checks.batch` does the same for PSD, HDR, PFM, SGI, Sun raster, IFF, WBMP and XBM, with 59 accepted and 41 refused files. Its file is `xpv-raster-check.tmp`.

| Exit bit | Failure |
| --- | --- |
| 0–6 | PSD and PSB; HDR; PFM; SGI; Sun raster; IFF; WBMP and XBM |
| 7, 8, 9 | Files that must be refused; 3000 mutations; leaks |
| 10 | A PFM file whose rows are shared between threads, and the same file cut short |

`tests/xpv-winui-touch-checks.batch` is rooted at `graph/XPV.xax` and checks the number conversions for touch and pen. Its exit bits are 0 for ordinary values, 1 for infinite, invalid and far too large ones, and 2 for scaling to 96, 120, 144 and 192 DPI.

`tests/xpv-browse-checks.batch` is rooted at `graph/XPV.xax` and checks the list of photos.

| Exit bit | Failure |
| --- | --- |
| 0, 1 | A photo extension refused; another name accepted |
| 2, 3 | Order wrong for a list of 1 to 39 names; a name lost or doubled |
| 4 | `img9` not before `img10` |
| 5 | Number to text |
| 6 | EXIF orientation after a turn |
| 7 | A usable new name refused, or an unusable one accepted |
| 8, 9 | Small picture: a pixel wrong for one of the EXIF orientations 0–9; wrong size or colour |
| 10, 11 | Fit of a quick picture; finding a cache entry |
| 12, 13 | Finding a photo decoded ahead; a picture too small for the screen taken as sharp |
| 14, 15 | A held key steps to a photo that is not ready, or never moves on; a photo decoded ahead is lost or kept |
| 16 | Number of decodes outside its limits, or not lowered for a huge photo |
| 17 | A quick step or a coarse picture for a huge photo decided wrongly |

`tests/xpv-settings-checks.batch` is rooted at `graph/XPV.xax` and checks the settings step without opening a window. Its registry is a hive file and its `LOCALAPPDATA` a folder, both in the working folder (exit 255 when that fails).

| Exit bit | Failure |
| --- | --- |
| 0, 1 | The default menu; a menu from a damaged text |
| 2, 3 | Zoom slider; its numbers |
| 4 | Generated XAML too long or with an unbalanced `<` |
| 7 | Place on the map, coordinates, map addresses, dates, list of gallery folders, names in XAML, line ends, the bar's default list or a tiny picture |
| 8, 9, 10 | A shortcut; the lists of both editors; their XAML and that of the shortcuts page |
| 11 | The gallery: a photo out of its place or shape, a row that is not as wide as the window, the wrong photo for a scroll place or an arrow key, a JPEG's size or orientation |
| 12 | A small picture for the disk: packed and unpacked with other colours, or not refused when damaged, cut off or too large |

Bit 0 is also set for bits 8 and up, because a shell keeps only the low byte.

`tests/xpv-colour-checks.batch` is rooted at `graph/XPV.xax` and converts made-up PNG, JPEG and TIFF headers with 64 bytes of pixels. Its file is `xpv-colour-check.tmp`.

| Exit bit | Failure |
| --- | --- |
| 0 | A picture without a profile changes on an sRGB screen |
| 1, 2, 3 | Adobe RGB; Display P3 from a profile and from cICP |
| 4 | One of nine damaged profiles is used |
| 5, 6 | 16 bits a channel; floats |
| 7 | Tone curve |
| 8, 9 | sRGB and Adobe RGB on a P3 screen |
| 11 | The numbers in the copy of a HEIC or AVIF file, or a changed byte beside them |
| 12 | Floats of a PQ file |

`tests/xpv-animation-checks.batch` is rooted at `graph/XPV.xax`, writes a small APNG and GIF to `xpv-animation-check.tmp` and decodes every frame twice.

| Exit bit | Failure |
| --- | --- |
| 0–3 | APNG: refused; header; pixels; delay |
| 4–7 | The same for GIF |
| 8 | An APNG cut before its last frame plays on |
| 9, 10 | PNG checksum; a frame that sticks out of the picture |

`tests/xpv-organize-checks.batch` is rooted at graph/XPV.xax and works on made-up files in its working folder, with its own registry hive and
`LOCALAPPDATA` there.

| Exit bit | Failure |
| --- | --- |
| 0 | Menu and bar letters (other look, flexible space, More), the saved list, what a narrow bar hides |
| 1 | Settings file: every value written and read back, undo, a cut or wrong file refused, size and UTF-8 limits |
| 2 | Disk cache: longest unused first, the limit, other files kept, link folders not used, switch off empties |
| 3 | Photo details store: kept answer, damaged record, changed time, wrong or cut store, switched off, cut JPEG |
| 4 | Sorting, grouping, filters, name search, favourites only |
| 5 | Rename pattern, real renames of made-up files, all back on a failure, a free name |
| 6 | Rename journal: each step, taken names, lines XPV did not write, a journal set aside |
| 7 | Favourites file: changes, damaged lines, a newer version, not ours, too large |
| 8 | Filmstrip layout over sides, sizes, windows; values out of range |
| 9 | Default keys, moving a shortcut, the favourite's letter 314 |
| 10 | Deleting: a file that is being read, and what the Recycle Bin refused |
| 11 | The private folder or registry could not be had; nothing ran |

Bit 0 is also set for bits 8 and up.

`tests/xpv-icons-checks.batch` is rooted at `graph/XPV.xax`, calls its `types_number`, `names_of`, `types_other` and `types_icon`, and reads `icons.json`, `assets/icons` and `build/XPV.Icons.dll`. It takes no argument and writes nothing.

| Exit bit (value) | Failure |
| --- | --- |
| 1 | `icons.json` is missing or damaged; nothing else is checked |
| 2 | Two endings with one number |
| 4 | A reserved number |
| 8 | An ID in `icons.json` differs from `types_number` |
| 16 | An ending that XPV registers is not in `icons.json` |
| 32 | The DLL is missing or damaged, or its groups are not exactly the registry's IDs |
| 64 | `assets/icons` differs from the registry or from the DLL |
| 128 | A group without the nine sizes, a missing or unused image, or a PNG size that differs from its entry |
| 256 | The DLL's SHA-256 is not the one in `icons.json` |
| 512 | `types_number` no longer gives its fixed test values |
| 1024 | `types_icon` does not name the icon as `XPV.Icons.dll,-ID` |

## Evidence, 2027-01-01, Windows' opening animation

`XPV.exe` SHA-256 `ad1a72c6…` built from graph `6c831a74…`, compiler XAX `8c1773c3` (release 0061, the latest `main`), Windows 11 build 26300, 3440 x 1440 at 165 Hz. Before is the build of `xpv-winui-exit`. A strip of the screen was recorded about every 7 ms. Made-up photo.

| Status | Result |
| --- | --- |
| `EXECUTED` | The window grows and fades in over about 240 ms with the photo in it, before in one step: with a photo, without one, at the place kept, maximised, and from a waiting copy. It has the foreground each time. |
| `EXECUTED` | Closed while it opens, a damaged JPEG and a file that is no picture: the same end and exit code as before. |
| `MEASURED` | Full screen, 36 starts each in turn: no animation; one black frame first in 4 with the build before, in 2 now. |
| `MEASURED` | `benchmark/XPV-Benchmark.exe`, 20 runs of each photo: Time 71.5, 79.0 and 76.3 ms for 12, 24 and 50 megapixels, the slowest run 129.7 ms; before 11.1, 10.5 and 9.9 ms. It counts the fade: the recordings show the photo in the first frame of the window. |
| `EXECUTED` | All 18 check programs rooted at the graph and the icon checks exit 0. The icon file is packed again byte for byte. The replay of all 79 transactions gives the same graph. The tests of [leaving the settings](#leaving-the-settings) pass again. |
| `MEASURED` | From the start of the program to the first change on the screen, served by a waiting spare, 16 starts each in turn: median 69 ms before (53 to 87), 147 ms now (87 to 178). |
| `NOT RUN` | Windows with animations switched off, a 60 Hz screen, a second monitor, another display scaling. The comparison with other viewers was not measured again. |

## Evidence, 2027-01-01, leaving the settings

`XPV.exe` SHA-256 `bc471b97…` built from graph `cbf363a3…`, compiler XAX `8c1773c3` (release 0061, the latest `main`), Windows 11 build 26300. Before is the build of `xpv-winui-veil`. Made-up photos unless the table says real; the real one was only read. Mouse and keys were sent to the window, the screen was recorded about every 30 ms.

| Status | Result |
| --- | --- |
| `EXECUTED` | Wheel after the settings were opened with the gear and closed, **Change photos with the mouse wheel** off: before, the photo changed with and without `Ctrl`; now both zoom. The same with one real photo, now only. |
| `EXECUTED` | With the setting on, the wheel changes photos and `Ctrl` zooms, before and after the settings. Over the photo bar the wheel still changes photos and `Ctrl` zooms; the bar stays while the pointer rests on it. |
| `EXECUTED` | From the settings back to the gallery: before, the photo was in the recording for about 0.2 s; now no recorded frame shows it. XPV started with and without a photo. |
| `EXECUTED` | Back with `Esc`, `Ctrl+,` and two quick `Esc`, and 12 times to the settings and back. |
| `EXECUTED` | All 18 check programs rooted at the graph and the icon checks exit 0. The icon file is packed again byte for byte. The replay of all 78 transactions gives the same graph. |
| `NOT RUN` | A touch screen, a second monitor, another display scaling, the setup and the portable copy themselves (only built). |

## Evidence, 2027-01-01, no black window before the photo

`XPV.exe` SHA-256 `bc39b9ad…` built from graph `ea335520…`. 3440 x 1440 at 165 Hz, window maximised, a new copy of a 12-megapixel JPEG each time, the screen recorded with Desktop Duplication. Old and new build in turn.

| Status | Result |
| --- | --- |
| `MEASURED` | 19 starts each. A black window before the photo: 19 of 19 with the old build, 6 of 19 with the new one, then for one or two frames. |
| `MEASURED` | From the window appearing until the photo is visible: median 20 and 17 ms in two rounds with the old build, 8 and 7 ms with the new one. From the start of the process until the photo is visible: 272 and 270 ms, and 277 and 283 ms. |
| `EXECUTED` | Starts with a photo in a plain and a maximised window, without a photo, with a damaged file and from a waiting copy, 3 or more each: the window appears and the program ends as before. |
| `EXECUTED` | All 18 check programs and the icon checks end with 0. The 77 transactions rebuild the same graph, and the icon file is the same. |
| `MEASURED` | `benchmark/XPV-Benchmark.exe`, 20 runs of each photo: Time 10.5, 12.0 and 8.9 ms for 12, 24 and 50 megapixels, the slowest run 22.4 ms. It refuses to start while a waiting copy is switched on. |
| `NOT RUN` | A screen at 60 Hz, a second PC. |

## Evidence, 2027-01-01, the gallery's menus

The same screen and compiler, `XPV.exe` SHA-256 `f77a7c00…` built from graph `6818da00…`. Clicks sent with 110 ms between down and up.

| Status | Result |
| --- | --- |
| `EXECUTED` | All 18 check programs and the icon check exit 0. The icon file is packed again byte for byte. The replay of all 76 transactions gives the same graph. |
| `EXECUTED` | 5 picks one after another in **Sort**: each taken by the first click; before, 4 of 5 needed a second. The same for a plain item in **Filter** and for **More** in a window 700 pixels wide, 3 picks. |
| `EXECUTED` | The viewer's menu, 4 picks: each taken by the first click. |
| `NOT RUN` | A touch screen, a pen. |

## Evidence, 2027-01-01, photos of the folders inside

One 2560x1440 screen at 100% scaling, compiler XAX `8c1773c3` (release 0061), `XPV.exe` SHA-256 `73ec5358…` built from graph `a1cde609…`. Made-up photos.

| Status | Result |
| --- | --- |
| `EXECUTED` | All 18 check programs and the icon check exit 0. The icon file is packed again byte for byte. The replay of all 75 transactions gives the same graph. |
| `EXECUTED` | Both choices in all photos, in a gallery folder, in folders below it and from a photo: the number of photos is right each time, also for the first list. A folder without folders inside does not show them. |
| `EXECUTED` | Windows 700, 820, 950 and 1,360 pixels wide, the choice under **More**; dark and light theme. |
| `FAILED` | After a click on an item of a menu of the gallery, that menu loses the first click each time it opens again; the second click works. The keyboard is not affected, and Esc does not cause it. It is the same in the build before `xpv-winui-return`, without XPV's click handlers and without the menu's animations. Repaired by the next step, `xpv-winui-menus`. |
| `NOT RUN` | A screen reader in use, a touch screen, another display scaling. |

## Evidence, 2026-12-31, address bar, Esc and the window's animations

One 2560x1440 screen at 100% scaling, compiler XAX `8c1773c3` (release 0061), `XPV.exe` SHA-256 `6403549a…` built from graph `a78395d8…`. Before is the build of `xpv-winui-fluid`. Made-up photos unless the table says real; those were only read. The two `MEASURED` rows, the narrow widths and the real folders are from builds a few small fixes earlier.

| Status | Result |
| --- | --- |
| `EXECUTED` | All 18 check programs and the icon check exit 0. The icon file is packed again byte for byte. The replay of all 74 transactions gives the same graph. |
| `EXECUTED` | Esc in a photo opened from the gallery goes back to the gallery, with XPV started with and without a photo. |
| `EXECUTED` | Parts of the path, their menus, the menu of drives, folders as buttons, Back, Forward and Up, typed, quoted, relative and wrong addresses, one of 900 characters, a network path (refused), suggestions by keyboard and mouse, 75 folders in one, five times photo and back. |
| `EXECUTED` | Windows 520 to 1,360 pixels wide; dark and light theme. |
| `EXECUTED` | The earlier gallery scripts on both builds: the same counts, order, filters and scroll positions. One of them presses **Up** in all photos, which is now switched off there. |
| `EXECUTED` | `D:\` and the owner's pictures folder opened by address (real, only read). |
| `MEASURED` | A window served by a waiting spare: minimise, restore, maximise and close each change over several frames in 200–790 ms. Before, Windows did not animate them and closing went black first. |
| `MEASURED` | From `G` to the first change of the window: median 136 ms before, 142 ms now (12 presses each). |
| `FAILED` | Once a click on a photo in the gallery did nothing, while other programs were being built. 9 more tries, 4 of them under load, did not show it again; the cause is not known. |
| `FAILED` | In 1 of 9 runs of one script the window took more than 6 s to close, while other programs were being built. 18 closes timed under the same load took 324–513 ms, and 338–449 ms with the build before. |
| `NOT RUN` | A screen reader in use, a touch screen, another display scaling, a second monitor, a network drive, the workflow on GitHub. |

## Evidence, 2026-12-31, setup

Windows 11 Pro 26300, 96 dpi, dark theme. `XPV.exe` and its graph are unchanged. XAX `8c1773c3a58044fc9983ddf8b97d9d372159f319`. Setup `5f0133b317bef3babba9c3338b8e494e0c68ef4e6c61ff4db6e5b8e2e8baab87`, `xpv-setup.exe` `235f40f0eb4d705682c1340c289421b85c5ad347b1e24e7d88f76302298044c4`, `xpv-setup-ui.exe` `6cb82d42db2c72afd9697f6d04811ddb9d6781954bd3ef0d0d1ab4e783eaaded`.

| Check | Result |
| --- | --- |
| Quiet: install, update with a window open (3) and with a spare, **Open with** turned off before an update, a locked file (5), four kinds of damage (2), uninstall | EXECUTED, pass |
| After the uninstall: files, settings, small pictures, default app choice with Windows' write lock, recent apps, notices and app entry gone; the choice of another app kept; the registry keys compared with before | EXECUTED, pass. One time stamp of Windows itself differs |
| By the window's buttons: cancel, install and open, update while XPV is open and cancel, the same and close XPV, keep, uninstall | EXECUTED, pass |
| Runtime cannot be installed (a stand-in for Microsoft's installer) | EXECUTED, exit 4, nothing left |
| Real installation and removal of the runtime, and XPV on a machine without it | By the workflow, on GitHub's Windows Server 2025; see its log |
| Light theme, high contrast, other scales, Narrator, Windows 11 without the runtime | NOT RUN |

The registry of these runs is the private copy that Windows gives to programs started from a packaged app; the workflow uses the real one.

## Evidence, 2026-12-31, scrolling, zoom start and deleting for good

One 2560x1440 screen at 100% scaling, compiler XAX `8c1773c3` (release 0061), `XPV.exe` SHA-256 `b358241f…` built from graph `1307dded…`. Before is the build of `xpv-winui-smooth`. Made-up photos unless the table says real; those were only read.

| Status | Result |
| --- | --- |
| `EXECUTED` | All 18 check programs and the icon check exit 0. The icon file is packed again byte for byte. The replay of all 72 transactions gives the same graph. |
| `EXECUTED` | New organize check 10: a file that is being read is deleted once it is free, and what the Recycle Bin refuses is found. No broken variant was made for it. |
| `EXECUTED` | 700 photos decoded by the old and the new build are the same. |
| `EXECUTED` | 469 random picks, each left again after 0–400 ms, in made-up, damaged and real photos, and 31 closes 0–400 ms after a pick: no crash, exit code 0. |
| `EXECUTED` | Two folders of 3,000 and 500 photos changed 30 times, 60 ms apart: the longest answer took 15 ms, and every tile in view was back in its place. |
| `EXECUTED` | Four photos opened from the gallery after another one: the earlier photo is never seen in the middle of the window. |
| `EXECUTED` | Wheel over the filmstrip, back and forth, up to 40 turns: no empty small picture, longest answer 20 ms. |
| `EXECUTED` | Without the runtime `XPV.exe` ends with exit code 2 and no message (tried with a copy that asks for a version that does not exist). |
| `MEASURED` | Times below. |
| `FAILED` | Of 42 starts 10 show a dark middle for a moment before the photo: about 20 ms where it was timed, 164 ms once while other tests ran. The build before does so too. The window itself never moves or changes size. |
| `NOT RUN` | A second monitor, HDR switched on, another display scaling, a touchpad or high-resolution wheel, files that are not in the file cache. |

| Case | Before | Now |
| --- | --- | --- |
| Scrolling 4,000 photos, 99th percentile of the time between frames | 44 ms | 6 ms |
| Longest pause while zooming a 104-megapixel JPEG | 63–347 ms | 13–14 ms |
| 40 large JPEG photos, start until all small pictures are on disk | 1.7–1.8 s | 1.1–1.2 s |
| 10 large HEIC photos, the same | 1.7–1.8 s | 1.7 s |
| 16 large PNG photos, the same | 11.7 s to over 15 s | 1.7–1.8 s |
| Question before 4,000 photos are deleted for good | 34–39 s | 0.15–0.23 s |

## Evidence, 2026-12-31, gallery tools, settings page, filmstrip, flight and opening

XAX `8c1773c3` (the pin; newer commits were not looked for, by the owner's decision), Windows 11 build 26300, 3440x1440 at 100% scaling, 165 Hz. `xpv-winui-organize`, `-preferences`, `-strip`, `-flight` and `-smooth` follow the graph of `xpv-winui-tiles`, which is "Before". File operations were tested on made-up photos only; the owner's photos were read only and compared by numbers.

On the installed build:

- EXECUTED: all 18 check programs of XPV and the icon check, exit 0; the icon generator gives the same `XPV.Icons.dll`.
- EXECUTED: the installed `XPV.exe` is the one that was tested, and replaying the 71 transactions gives `graph/XPV.xax`, byte for byte.
- EXECUTED: photos opened from the gallery, stepped, zoomed and closed at random: 1,314 rounds in 15 runs (mixed formats, damaged files, made-up and the owner's photos). No crash, every run ended with 0. A sixteenth run hit the test's time limit before its end was recorded; its seed passed when run again.
- EXECUTED: closed 0 to 400 ms after a pick, 36 times: always 0.
- EXECUTED: flight on opening, going back and leaving; only a fade when the tile is out of view.
- EXECUTED: a part of the live tests: selection, stars, favourites, filters, filmstrip clicks and waking, two gallery list tests.

On the build before the last fix (a stopped JPEG decode was decoded again by Windows' codec), not run again:

- EXECUTED: the whole live suite: copy, move, rename, undo and delete, every settings category, `F` given to another command, sorting, grouping, search, all four sides of the filmstrip. Another 1,641 random rounds.
- EXECUTED: with Windows' animation effects taken as off (a test build), nothing flies.
- EXECUTED: 21 made-up JPEGs with restart markers, whose size is not a multiple of the marker spacing, open; "Before" crashed on such files. No automatic check covers this.

| MEASURED | Before | Now |
| --- | --- | --- |
| Gallery click to sharp, made-up photos, first time; again, median (longest) | 101 (202); 108 (198) ms | 15 (18); 13 (23) ms |
| The same, the owner's photos | 128 (392); 39 (115) ms | 30 (157); 17 (22) ms |
| Time a coarse picture shows first, the owner's photos, first time | 121 (364) ms | 2 (25) ms |
| Click until the gallery is gone, the owner's photos, first time | 11 (52) ms | 23 (155) ms |
| Cold start, median of 24 | 277 ms | 275 ms |
| Arrow key held, largest folder, 3 runs: processor time | 11.6–16.6 s | 11.0–12.2 s |
| The same, peak commit | 442–456 MB | 435–453 MB |
| Arrow key held, second folder: processor time; peak commit | 19.1–27.6 s; 603–721 MB | 17.5–18.0 s; 563–632 MB |
| Zoom, 104 MP, 17 notches, until settled (build before the last fix) | 198–646 ms | 194–597 ms |
| **Slower:** scrolling 4,000 made-up photos for 25 s, slowest 1% of answers, 2 runs | 4.9; 11.1 ms | 28.3; 23.4 ms |
| The same, answers over 50 ms of about 650; longest | 0; 22 ms | 1–2; 55 ms |
| The same, small pictures made in that time | 4000 | 3664–3718 |
| `XPV.exe` | 4.5 MB | 5.4 MB |

- Limits: the target of 100 ms for a small picture is met for progressive JPEGs below 100 MP only, and only for the decode; baseline JPEG, HEIC and large PNG take 0.1–2 s. Only JPEG decodes can be stopped early. Fast zooming still has pauses of 0.1–0.4 s at its start, as before. With 4,000 selected files the first one moves after about 11 s, and the question before deleting for good comes after about 40 s. One of the owner's photos was not sharp within 6 s, before and now.
- NOT RUN: Windows' own animation switch, touch, a screen reader by ear, moves to a second disk, scales other than 100%, real cloud-only and encrypted files, low memory.

## Evidence, 2026-12-30, tiles, colour card and kept pages

XAX `8c1773c3` (the pin; newer commits were not looked for, by the owner's decision), Windows 11 build 26300. `xpv-winui-tiles` is rooted at the graph of `xpv-winui-regions`, which is "Before". The photos are the owner's, read only, compared by numbers; the large PNG and TIFF files are made up.

- EXECUTED: all 17 check programs, exit 0. The PNG check now names the changed function.
- EXECUTED: the installed `XPV.exe` is the one that was tested, and replaying the 66 transactions gives `graph/XPV.xax`, byte for byte.
- EXECUTED: PNGs of 32, 64, 90 and 120 megapixels equal Pillow's pixels. 120 damaged copies of the 64 megapixel one: refused or decoded, no crash.
- EXECUTED: 1,232 TIFF regions equal the whole decode, reduced; 3,000 damaged TIFFs were refused or decoded.
- EXECUTED: colour card: 28 made-up files, 1,000 damaged profiles, and the texts of 8 photos in the window. HDR screens, managed colour and a second monitor were NOT RUN.
- EXECUTED: a kept page gives the same picture as the decoder in the middle 256 × 256 pixels of the window, for 6 photos, one of them turned by EXIF. Six kinds of damaged kept pages (cut, wrong size, zero, longer) were not shown.
- EXECUTED: with the switch off no file is written. With a limit of 40 MB, 6 of 20 kept pages were left and no small picture was removed.
- EXECUTED: 275 random steps, zooms, turns and moves in a folder of huge photos: no crash, no hang, handles stable.

| MEASURED | Before | Now |
| --- | --- | --- |
| Opened again, start to final picture, 304 and 463 MP JPEG | 1118; 1128 ms | 694; 684 ms |
| The same, the largest PNG | 1760 ms | 705 ms |
| Three zoom steps above the fitted size, until sharp, 304 and 463 MP | 230–331 ms | 84–125 ms |
| 120 MP PNG, zoom to 100% | 2323 ms | 934 ms |
| The same, peak commit | 2379 MB | 1800 MB |
| PNG decoder alone, 64; 90; 120 MP | 1116; 1978; 2158 ms | 376; 629; 777 ms |
| The same, private memory | 606; 950; 1069 MB | 902; 1495; 1628 MB |
| 100 MP TIFF, zoom to 100% | 585 ms | 205–240 ms |
| Five folders with large HEIC photos, peak commit when opened | | 287–392 MB; one 789 MB |
| Arrow key held, two folders, peak commit | 351; 559 MB | 406; 626 MB |

- Not done: a GPU surface of XPV's own. Zoom to 100% is sharp after 65–140 ms and most of that is decoding, so it would gain little. SIMD needs XAX issue 551 (BLOCKED); the pixel cases of the checks are the reference for it. There is no single scheduler: read-ahead shares one memory gate, and one detail job runs at a time.
- Limits: PNG still decodes whole.

## Evidence, 2026-12-30, regions of huge photos and no process left behind

XAX `8c1773c3` (the pin; newer commits were not looked for, by the owner's decision), Windows 11 build 26300, 3440x1440 at 100% scaling. `xpv-winui-regions` is rooted at the graph of `xpv-winui-steady`, which is "Before". The photos are the owner's, read only, compared by numbers.

- EXECUTED: all 17 check programs, exit 0. Two JPEG XL photos that `xpv-jxl-checks` expected to be refused are now pixel cases; they equal libjxl's within 1 of 255. The case of a missing `KeepReady` in `xpv-winui-zoom-checks` follows the new default.
- EXECUTED: the installed `XPV.exe` is the one that was tested, and replaying the 65 transactions gives `graph/XPV.xax`, byte for byte.
- EXECUTED: 977 progressive JPEGs and 59 PNGs equal the reference decoders' pixels; 3 AVIFs differ by at most 1.
- EXECUTED: 540 random JPEG regions equal libjpeg's; HEIC regions and pages equal libavcodec's planes, reduced.
- EXECUTED: damaged files, 3,900 JPEG and 13,000 HEIC, with the decoders alone: no crash after 11 found on the way were fixed. The HEIC runs were made before the change of the size rule, and 600 more after it.
- EXECUTED: about 400 random steps, zooms, turns and moves in three folders with photos of up to 463 megapixels, with the build before the size rule: no crash, no hang, handles stable.
- EXECUTED: closed 60 to 1300 ms after the window came, with a 463 megapixel photo opening: gone after 44 to 69 ms, exit 0, nothing left.
- EXECUTED: without a choice in the settings no process is left. Switched on, one waits, shows the next photo, and ends after its time (tested with 4 s in place of 30 minutes). Battery saver and short memory were NOT RUN.

| MEASURED | Before | Now |
| --- | --- | --- |
| 304 MP progressive, first zoom to 100%, until sharp | 1691 ms | 97–137 ms |
| The same photo, peak commit when opened; in the whole session | 1985; 2090 MB | 353; 769 MB |
| 463 MP; 495 MP JPEG, zoom to 100% | | 79–93; 65 ms |
| HEIC 205 and 261 MP, decoder alone | refused; Windows 3.6–11.6 s | 0.67; 0.70 s |
| HEIC 169–261 MP, zoom to 100% | 1063 ms (190 MP) | 63–96 ms |
| Arrow key held, two folders with huge photos, peak commit | 5200; 2241 MB | 559; 376 MB |
| The same, longest wait for an answer | 269; 23 ms | 32; 4 ms |
| Just above the fitted size, until sharp | | 0.25–0.7 s |
| 24 MP progressive JPEG, cold: pixels ready; WinUI ready; photo on screen | | 154; 360; 390 ms |

- Limits: the cold start is WinUI's; the targets of 50 ms warm and 100 ms cold are not met. Large PNG and TIFF files still decode whole for a zoom. One folder of large HEIC photos peaked at 1.2 GB when opened.

## Evidence, 2026-12-29, steady browsing, memory, detail and start

XAX `8c1773c3` (release 0061, latest `main` that day), Windows 11 build 26300, 3440x1440 at 100% scaling. `xpv-winui-steady` is rooted at the graph of `xpv-winui-svg`. All pictures were made for the test. "Before" is the build with `xpv-winui-svg`.

- EXECUTED: 16 of the 17 check programs, exit 0. The browsing check was changed to the new rules and now also tests `whole_part` and `g_place`. **FAILED: `xpv-jxl-checks`, exit 2.** Two of its files were expected to be refused and are decoded since `xpv-winui-codecs-more`; the pictures have not been compared with libjxl yet.
- EXECUTED: the installed `XPV.exe` is the one that was tested.
- EXECUTED: replaying the 64 transactions of the README gives `graph/XPV.xax`, byte for byte.
- EXECUTED: at 100% every compared pixel of a 24 MP PNG equals the source. Sharp squares, a photo with EXIF orientation 6 and a turned one were looked at.
- EXECUTED: the window opened at the place it was left, maximized and in full screen when started cold; moved and maximized from the spare; a place outside all screens was not used.

| MEASURED | Before | Now |
| --- | --- | --- |
| Step back or forward to a photo just seen, 24 MP, until sharp | 338–369 ms | 25–62 ms |
| Right key held, median between photos | 63 ms | 61 ms |
| The same, peak working set | 660–693 MB | 447–480 MB |
| Peak commit while browsing | 1.7–2.7 GB | 1.2–1.3 GB |
| Zoom step after the first, until sharp, 24 MP JPEG; PNG | 800; 884 ms | 138–161; 150–166 ms |
| First zoom to 100%, 24 MP JPEG; PNG | 455; 744 ms | 397; 652 ms |
| Mean step between neighbouring pixels of the fitted photo (higher is sharper) | 5.07 | 7.44 |
| Small black window at the start | 230 ms | None |
| Photo on screen, cold, 24 MP JPEG | 349 ms | 348 ms |
| Longest wait for an answer in a folder of 3000, scrolling; changing folders | 36; 98 ms | 35; 89 ms |

- Limits: changing folders fast without small pictures on disk peaked at 2.1 GB commit and 712 MB working set, more than before (1.2 GB). The first 100% view of a photo is far from 50 ms.
- The same day the owner's own folder was used, read only: 2010 pictures in 23 folders, 1437 of the 1939 JPEGs progressive, median 45 megapixels, largest 523.
- EXECUTED: 3 of its 226 baseline JPEGs up to 60 megapixels ended the decoder with 0xC0000005 before the change of `jf_decode_part`, and with it the app when their folder was open. Now none does, and all 226 equal libjpeg's pixels.
- EXECUTED: the folder's PNG and AVIF files and its 977 progressive JPEGs up to 64 megapixels went through the decoders without a crash; their pixels were not compared. Two HEIC files of 205 and 261 megapixels are refused by XPV's own decoder and take 4 to 8 s.
- EXECUTED: at 800% the middle of eight photos, 2 to 523 megapixels, JPEG and PNG, equals the enlarged source pixels. Before, they were smoothed.
- EXECUTED: six folders scrolled through and about 90 photos stepped through with a zoom at every twelfth, without an end of the app.
- EXECUTED: replaying the transactions gives the installed graph.

| MEASURED in the owner's folders | Before | Now |
| --- | --- | --- |
| Back to a photo just seen, until sharp, quick presses | More than 1500 ms | 27–51 ms |
| Holding an arrow key, peak working set, four folders | 3.8–4.9 GB | 1.6–3.0 GB |
| The same, longest wait for an answer | 39–361 ms | 27–976 ms; 50 ms or less in two of four folders |
| 60 to 100 MP progressive JPEG, wheel to 800%, until sharp after the last notch | 0.1–1.5 s | 0.2 s |
| 181 MP; 304 MP progressive | 2.2; 2.0 s | 1.2; 2.0 s |

- NOT RUN: a second monitor, another DPI, HDR colour of HEIC and AVIF on screen, high-resolution wheels and touchpads.

## Evidence, 2026-12-27, one file for the icons

XAX `8c1773c3` (release 0061), Windows 11 build 26300. `xpv-winui-icons` is rooted at the graph of `xpv-winui-small`.

- EXECUTED: the 17 check programs, exit 0 each. The installed `XPV.exe` is the one that was tested.
- EXECUTED: `SHDefExtractIconW` gave the same picture from `XPV.Icons.dll` as from the single `.ico` file for all 299 endings at 16, 48 and 256 pixels.
- EXECUTED: after the icons were packed smaller, `SHDefExtractIconW` opened all 299 at all nine sizes; compared with the pictures before, the largest difference is 34 of 255 (edges) and the largest root mean square 6.1.
- EXECUTED in the running app: values of the older single files are replaced when the settings open; switching off removes every value and key of XPV and leaves another app's icon alone; switching on writes the new ones.
- MEASURED: 6,545,408 bytes in place of 299 files with 6,406,440 bytes.
- NOT RUN: a high-contrast desktop, a second user account.

## Evidence, 2026-12-26, small pictures on disk

Same PC and compiler as below, whose commit is still the head of XAX `main`. Times on screen come from the installed executable, with the build before it as the comparison, on a quiet PC. Photos are made up, 280 of about 12 megapixels unless another number is given. A script started XPV.

| Status | Result |
| --- | --- |
| `EXECUTED` | The seventeen check programs rooted at the graph exit 0. `xpv-settings-checks` now packs and unpacks a small picture and refuses one that is damaged, cut off or too large. The 58 transactions give the same graph again. |
| `EXECUTED` | Sixteen files: the fifteen without transparency are kept, the transparent PNG is not. The gallery from the disk and the one from the photos look the same; pixels differ only at hard edges, as JPEG does. |
| `EXECUTED` | Five kept files damaged in five ways (cut off, zeros, 3 bytes, wrong contents, 600 KB): the gallery is right and the files are written again. A photo with a new time of change gets a new file. |
| `EXECUTED` | The switch in the settings: off deletes the files and the folder and none come back at the next start; on keeps them again. The first test build crashed here, because it gave back a reference to the switch that it had not taken. |
| `EXECUTED` | The clean-up, with a test build whose limit was 1 MB: 977 KB became 733 KB. |
| `MEASURED` | On a thread, with other programs using most of the processor: found on disk 2.7 ms (median of 928), decoded 61 ms (286), written afterwards 3.8 ms. All 280 photos were ready 172 to 181 ms after the first was asked for. |
| `MEASURED` | XPV opened without a photo from the spare, all photos on screen at rest, 10 times each: before 296 to 313 ms and once 515, now 190 to 233 ms and once 357. The window itself appears as before, after 119 to 233 ms, mostly near 140. 100 ms is still missed. |
| `MEASURED` | Gallery opened from a photo, at rest: before 329 to 361 ms (3 times), now 259 to 344 (17 times). |
| `MEASURED` | 5000 photos, `Page Down` held three times: private memory at the end 339 MB before and 374 MB now, 868 and 1049 handles. It does not grow from one round to the next. |
| `MEASURED` | 280 made-up photos need 2.5 MB on disk. Real photos have more detail and need more. |
| `NOT RUN` | An encrypted (EFS) photo and one that is only in the cloud, a change of the screen's profile, a full disk, a folder at the real limit of 500 MB. |

## Evidence, 2026-12-26, gallery home, whole photos and navigation pane

Same PC as below, compiler XAX `8c1773c3`, which is the head of its `main`. The final numbers for photos and the 5000-photo folder come from the installed executable, the others from builds a few steps before it. Photos are made up. Times are read from frames recorded every 18 to 30 ms, from the start of the process or the key press. A script started XPV, not File Explorer, so the opening times are not comparable with those of other sections.

| Status | Result |
| --- | --- |
| `EXECUTED` | The seventeen check programs rooted at the graph exit 0. `xpv-settings-checks` now checks the gallery's layout for 1000 shapes at 11 widths in both views, the photo found from a scroll place and by the arrow keys, the size and orientation in a JPEG header, folder numbers, and the gallery's XAML. It found two mistakes before release: turned JPEGs had the wrong shape, and wide windows cropped the last photo of a row. The checks of the old grid and its list of numbers are gone with them. |
| `EXECUTED` | Opened without a photo, cold and from the spare: a click opens a photo, `Esc` returns to the gallery and then closes XPV with 0. Folder tree to the third level, choosing and removing a folder, an empty folder, the folder picker, squares and whole photos, slider, `Ctrl` + wheel, arrows, `Home`, `End`, `Page Down` held, a window 820 pixels wide, settings and back, 30 quick changes of folder. |
| `EXECUTED` | Photos with orientation 1, 3, 6 and 8 and PNG files have their right shape. |
| `EXECUTED` | Details form opened, cancelled and saved, frames looked at: both fade over into the cards while the panel changes its height. |
| `MEASURED` | XPV opened without a photo, 280 photos of about 12 megapixels, 5 times from the spare: window with pane and places after 135 to 164 ms, all photos on screen at rest after 297 to 328. Before the last changes to small pictures it was 408 to 425. Without a spare, one run: window after about 260 ms, black until about 385. All of it misses 100 ms. |
| `MEASURED` | Gallery opened from a photo, 40 photos, before and after, one run each: first change after 202 to 222 and 186 ms, photos at rest after 811 and 285. Opened again: 114 to 130 and 125, 700 and 238. |
| `MEASURED` | One thread needs 15 ms to hear from Windows that it has no thumbnail and 19 to 22 ms to decode a 12-megapixel JPEG small. |
| `MEASURED` | A folder of 5000 photos, one run each, before and after: first change after 148 and 275 ms, private memory at its end 192 and 327 MB. |
| `MEASURED` | First picture of a 12-megapixel JPEG, 6 times each, before and after: 129 to 182 and 146 to 170 ms cold, 86 to 100 and 91 to 104 from the spare. |
| `MEASURED` | A waiting spare, before and after: 40 and 58 MB private memory, 637 and 706 handles, 203 and 281 ms of processor time to get ready. |
| `EXECUTED` | The 57 transactions of `README.md` give the same graph again. |
| `NOT RUN` | Light theme and high contrast, touch, Narrator, other scale factors, a slow disk, a folder with more than 5000 photos. |

## Evidence, 2026-12-26, editors, shortcuts, file types and motion

Same PC as below, compiler XAX `8c1773c3`, which is the head of its `main`. Live tests ran on the installed build or on the same source built a step before it. Photos are made up.

| Status | Result |
| --- | --- |
| `EXECUTED` | The seventeen check programs rooted at the graph exit 0. `xpv-settings-checks` is extended by the key table, the menu and bar texts and the 20 zoom key cases that `xpv-winui-zoom-checks` held for `g_key`, which is gone; one wrong expectation makes it fail. The 56 transactions give the same graph again. |
| `EXECUTED` | Settings, gallery and shortcuts opened and closed with frames captured during the change; closed and opened again during the fade, 21 times in a row. |
| `EXECUTED` | Both editors: remove, add, dividers, drag, `Alt+Shift+Down`, restore, an empty menu and bar, damaged registry texts. Every new command except the desktop background and the lock screen. |
| `EXECUTED` | Shortcuts: change, take over, refused keys, clear, `Esc`, restore, restart with saved keys, a remapped key held for 2.5 s. |
| `EXECUTED` | Details edited in the panel: all 18 fields of a JPEG read back through Windows, PNG and TIFF, decoded pixels unchanged; wrong date and ISO speed; cancel by button, `Esc`, close and another photo; letters, arrows, `Delete` and `F5` typed without running a command. |
| `EXECUTED` | File types switched on and off: registry before and after compared, nothing but XPV's own values added and all of them removed. The button opens Windows' settings. |
| `MEASURED` | Opening a 12-megapixel JPEG, medians of 7, old and new build: 159 and 162 ms cold, 77 and 74 ms from the spare. |
| `MEASURED` | Private memory after 3, 14 and 25 rounds of settings and gallery: 163, 147, 155 MB. |
| `NOT RUN` | Setting the desktop background or lock screen, moves between drives, touch and pen in the form, a read-only photo, editing HEIC, Narrator, high contrast. The icons in File Explorer itself: they were looked at as pictures, and the registration was made in a private copy of the registry. |

## Evidence, 2026-12-26, photo info panel

Same PC as below, compiler XAX `8c1773c3`, on a build with the same bytes as the installed one or on one a few steps before it. Photos and places are made up.

| Status | Result |
| --- | --- |
| `EXECUTED` | The seventeen check programs rooted at the graph exit 0, with `xpv-settings-checks` extended by records, shapes, ages, colours and the chart. The 54 transactions give the same graph again. |
| `EXECUTED` | All 31 values of one photo clicked one after another and compared with the clipboard, five colours among them; **Copy all**; the close button. |
| `EXECUTED` | Dark, light and dark again with the panel and map open. The wheel scrolls the panel and does not change the photo. A window of 760 by 620 pixels. |
| `EXECUTED` | JPEG, BMP, GIF, PNG, WebP, a PNG that is clear all over and a broken JPEG. |
| `MEASURED` | Private memory with the panel open: 100 MB at first, 113 after 80 changes of photo, 115 after 160. |
| `NOT RUN` | **Show in folder** from the panel (the menu's command, tested before), high contrast themes, touch, pen, Narrator itself. |

An earlier test build wrote a copied colour past the end of the window's memory and ended with code 0xC0000374. The installed one does not, and ends with 0. Another replaced the settings page's `row_xaml` by a new function of the same name; `xpv-settings-checks` found it, and the installed build opens the settings and the gallery.

## Evidence, 2026-12-26, dark map and copying one detail

Same PC as below, compiler XAX `8c1773c3`, on a build with the same bytes as the installed one or on one a few steps before it. Photos and places are made up.

| Status | Result |
| --- | --- |
| `EXECUTED` | The seventeen check programs rooted at the graph exit 0, with `xpv-settings-checks` extended by the dark colours and the values of the card. The 53 transactions give the same graph again. |
| `EXECUTED` | Map: dark, light after a change of theme in Windows with the card open, and dark again after it was put back. |
| `EXECUTED` | Copying: 20 values of two photos clicked one after another and compared with the clipboard, among them a title with `<Button/>` and `{Binding}`, a name with `&` and Japanese letters, and a comment of more than 255 letters. **Copy all**. Going to a photo with fewer details and back, 20 times fast. |
| `NOT RUN` | High contrast themes, touch, pen, Narrator itself (the buttons have their values as names). |

## Evidence, 2026-12-26, smooth gallery, gallery folders, photo bar, details and map

Same PC as below, compiler XAX `8c1773c3`. The live tests ran on a build with the same bytes as the installed one, or on one a few steps before it. All photos and places are made up. Test folders: 5000 12-megapixel JPEGs with a built-in thumbnail and 5000 without.

| Status | Result |
| --- | --- |
| `EXECUTED` | The seventeen check programs rooted at the graph exit 0, with `xpv-settings-checks` extended. The 52 transactions give the same graph again. |
| `MEASURED` | Share of the gallery that is blank while it moves, recorded at 72 to 82 frames a second. Before: 67 to 71 % while flicking, 99 % with `Page Down` held, 29 % on the way back. After, with built-in thumbnails and the folder filled: 3 % in all three, which is the space between tiles. With recording started right after opening: 6 to 8 % on average, up to 92 % in the first moments. |
| `MEASURED` | Filling 5000 photos: about 2.2 s with built-in thumbnails and 17 s without. 184 to 227 MB. Photos without one can be blank until then. |
| `MEASURED` | Opening a photo, medians of 8 through File Explorer, before and after: small BMP 146 and 146 ms cold, 51 and 52 from the spare; 12-megapixel JPEG 145 and 140, 80 and 81. |
| `EXECUTED` | Photo bar: moved by keys, saved, made again after the settings close with its filmstrip filled, buttons work, restored, 560 pixels wide. |
| `EXECUTED` | Gallery folders: Pictures there at first and removed, a folder added with Windows' picker, the same folder not added twice, all and single views, a subfolder, an empty folder, a name with `&`, `Esc` back to the photo's folder, a photo opened from all folders, delete, undo and rename there. |
| `EXECUTED` | Details: seven fields changed, cleared and read back by another program; JPEG pixels the same; PNG and HEIC titles saved. A wrong date is explained on the page. A write-protected JPEG and a BMP are refused and stay as they were. Selected text, **Copy all** and a photo without a place. |
| `EXECUTED` | Map of two known places, north-east and south-west: the marker is on them. A third place with the name `XPV/1.0` in the request. At 89.5 degrees north the message appears. Dark and light theme, changed in Windows and put back. |
| `NOT RUN` | The **Google Maps** button in a browser (its address is checked by the check program); a PC without internet; files that are only in the cloud; touch, pen and a screen reader. |

## Evidence, 2026-12-26, gallery, 10-bit HEIC and changes of theme

Same PC as below, compiler XAX `8c1773c3`, installed executable unless marked *. Test folders: 6000 small JPEGs, and 41 files of all formats.

| Status | Result |
| --- | --- |
| `EXECUTED` | The seventeen check programs rooted at the graph exit 0. `xpv-settings-checks` is extended for the gallery and `xpv-colour-checks` for HEIC and AVIF. The 50 transactions give the same graph again. |
| `EXECUTED` | Ten HEIC files made with x265 (10 bits in 4:2:0, 4:2:2 and 4:4:4; 8 bits in 4:4:4; sRGB, BT.709, P3 by numbers and by profile, PQ, HLG; full and limited range) on screen against 16-bit PNGs of the same colours: within 6 of 255, 11 for 8 bits, away from the edges between colours. PQ is within 3. Before, a PQ gray of 180 came out as 252 and an HLG gray of 136 as 75, and P3 was off by up to 23. Zoomed parts and copied pictures agree too. |
| `EXECUTED` | Seven AVIF files in 8 and 10 bits, sRGB, P3, PQ and HLG, the same way: within 9. Two 10-bit files stored as RGB are wrong, because Windows' codec mixes up their channels with or without XPV. |
| `EXECUTED` | Theme and accent changed in Windows while XPV was open, with the dock, the gallery and the settings page showing, and while a spare was waiting: all of them and the title bar follow at once. The owner allowed it, and the old values were put back. |
| `EXECUTED` | A test build that is told the screen is in HDR mode * gives sRGB values: within 2 of the computed ones for sRGB and P3; within 3 for PQ, 8 in one of eight colours. |
| `MEASURED` | 12-megapixel 10-bit HEIC, medians of 3, before and after: P3 504 and 456 ms cold, 445 and 428 from the spare. PQ 1178 and 1101 after; before it had the wrong colours. 8-bit HEIC and AVIF have not changed. |
| `BLOCKED` | HDR switched on: Windows reports that this screen does not support it. |
| `EXECUTED` | The gallery opens from the dock, the menu and `G`, in a window and in full screen, and closes with `Esc`, `G` and the back button. A click, `Enter` and `Space` open the right photo. All 41 files get a picture. Dark, and light with a test build *. Every window closed with exit 0. |
| `EXECUTED` | Widths of 480, 600, 700, 820, 960 and 1200 pixels: columns laid out again, no dock button cut off. |
| `MEASURED` | 6000 photos: opens in 88 to 107 ms. After 400 wheel steps 152 to 157 MB, highest 215; after opening and closing it 25 times 152 to 155 MB, 837 to 840 handles. No processor time at rest. |
| `MEASURED` | Opening a photo, medians of 5 through File Explorer, before and after this step: small BMP 145 and 145 ms cold, 53 and 52 from the spare; 12-megapixel JPEG 145 and 145, 81 and 81. |
| `NOT RUN` | Touch and pen, because this PC has none; a second monitor; a screen reader; HEIC files straight from a camera. |

## Evidence, 2026-12-26, colour, lossless WebP, JPEG XL and opening times

Same PC as below, compiler XAX `8c1773c3`, installed executable unless marked *.

| Status | Result |
| --- | --- |
| `EXECUTED` | All seventeen check programs rooted at the graph exit 0. `xpv-colour-checks` and `xpv-jxl-checks` are new. |
| `EXECUTED` | Colours on screen * against computed values for this panel, which is close to P3, not sRGB: JPEG, PNG, TIFF, WebP and AVIF in sRGB, Adobe RGB and P3 are within 2 of 255, a P3 JPEG within 6. A PQ ramp from 0 to 10000 nits is within 1 and neutral. |
| `EXECUTED` | JPEG XL on screen: JPEGs in Adobe RGB and P3 repacked as JPEG XL, and a lossless P3 file, show the same colours as the originals. |
| `EXECUTED` | 239 of 243 JPEG XL files * open and match `djxl`; the other 4 use refused features. At half size 25 of 239 files, nearly all noise or hard gradients, differ from the mean of the full picture by more than 1 on average or 24 at most; photos by about 0.3. |
| `EXECUTED` | Damaged files * without a crash: 98,531 JPEG XL and 28,918 more for its colours, about 172,000 lossless WebP, 100,000 PCX, 102,000 QOI, 7200 for colour profiles. |
| `EXECUTED` | Light and dark theme and the accent colour on the dock, details, menu and settings *. The light theme was asked for by a test build, not by changing Windows. |
| `EXECUTED` | The 48 transactions give the same graph again. `xpv-checks` exits 0 without an argument and with the four fixtures. |
| `EXECUTED` | Settings page, both colour switches, menu, details and dock by mouse and keyboard; every window closes with exit 0. |
| `MEASURED` | Holding an arrow key for 5 s in the four folders: longest stay of one photo 250 to 288 ms, of which about 260 is the pause before a key repeats. 110 to 200 MB of memory at the end. |
| `MEASURED` | Converting a 2560 by 1600 picture * 5.5 to 6.7 ms. |
| `MEASURED` | JPEG XL, 12 megapixels *: lossy to half size 147 ms, lossless 251 ms (effort 1) and 713 ms (effort 7). |
| `MEASURED` | Opening times in the [table](formats.md#support-and-speed): medians of 3, started through File Explorer, read from the screen. |
| `MEASURED` | A program started from the development app opened XPV 100 ms later than File Explorer did, and in some ways of starting the photo stayed black for 4 to 6 seconds. A debugger showed the AMD graphics driver reading the registry while WinUI made its device. The build before this work does the same, and nothing of it shows when File Explorer starts XPV. That the development app's own registry layer is the cause is likely but not proven. |
| `NOT RUN` | A second monitor, HDR switched on, a display change, 10-bit HEIC, CMYK and table profiles on screen, a gray profile in JPEG XL, a change of theme or accent while XPV runs. |

## Evidence, 2026-12-26, settings, menu, photo bar and fast scrolling

Same PC as below, compiler XAX `8c1773c3`, installed executable. The folders hold 105 or more photos each, many of 100 to 400 megapixels.

| Status | Result |
| --- | --- |
| `EXECUTED` | The fifteen check programs rooted at the graph exit 0. `xpv-settings-checks` is new. Ten of twelve broken variants of the functions fail it; the other two differ only in values the program never uses. |
| `EXECUTED` | Settings page by mouse and keyboard: open, close, every switch, four backgrounds, slideshow time, menu order by dragging and by keys, restoring the menu. Every window closes with exit 0. |
| `EXECUTED` | An earlier build ended with an access violation after the page was opened a few times. A debugger watch showed that a delegate's reference count overwrote the address of the state. Fixed by giving each delegate its own place. |
| `EXECUTED` | Slider by dragging and at its end, **More**, the "Set as" submenu, **Rotate right** and **Settings** from the menu, wheel that changes photos, background after a start from the spare, icon in the title bar cold and from the spare. |
| `MEASURED` | Holding an arrow key for 5 s, longest stay of one photo, before and after: Landscape 621 and 260 ms, its Triple Monitor folder 611 and 260–283, Portrait up to 867 and 259–341, its Triple Monitor folder not measured and 322. About 260 ms is the pause before a key repeats. |
| `MEASURED` | First picture of a 12-megapixel JPEG before and after, 5 times each in turn: 273 and 277 ms without the spare, 237 and 241 with it. Both are far slower than when File Explorer starts XPV; see [opening times](#evidence-2026-12-26-colour-lossless-webp-jpeg-xl-and-opening-times). The step itself adds nothing measurable. |
| `NOT RUN` | Other DPI, screen reader on the new page, high contrast, memory of the page over a long time. |

## Evidence, 2026-12-26, WebP, JPEG 2000 and row formats

Same PC as below, compiler XAX `8c1773c3`, installed executable unless marked *. "Before" is the build without `xpv-winui-webp`. The 12-megapixel pictures hold noise, so they are harder than most photos.

| Status | Result |
| --- | --- |
| `EXECUTED` | All fifteen check programs exit 0. `xpv-webp-checks` is new. The 43 transactions give the same graph again. |
| `EXECUTED` | 73 lossy WebP files * match libwebp 1.6.0 (Pillow) in every pixel: 32 sizes, qualities and methods, and 41 files rewritten with other filters, sharpness, filter changes, quantizers, segments and 1 to 8 partitions. The 12-megapixel picture matches too. |
| `EXECUTED` | 247 small JPEG 2000, PCX, HDR, IFF, WBMP, XBM and DDS files * give the same pixels as before at full size; 25 are refused as before. |
| `EXECUTED` | Damaged files *: 441,687 before the last change of the WebP bit reader and 185,384 WebP and JPEG 2000 files after it, without a crash or hang. An earlier build crashed on two: a wide WebP file cut short, and JPEG 2000 without its finest resolutions. Both are repaired, and the JPEG 2000 one is in the check program. |
| `EXECUTED` | HEIC (30 files *) and PNG, TIFF and OpenEXR (204 files *) give the same results as before. |
| `MEASURED` | JPEG 2000 without its finest resolutions against the mean of the full picture *, 12 megapixels: about 1 of 255 on average, at most 52 at sharp edges. |
| `MEASURED` | First picture, medians of 5 in ms, WebP after of 12: table below. WebP, PCX, QOI and JPEG 2000 still miss 100 ms with the spare. |
| `MEASURED` | Decoding and scaling the lossy WebP picture to 1804 pixels *: 52 ms. About 40 of them are one thread that reads the coefficients, which cannot be shared. In the program it takes longer; why is not known. |
| `NOT RUN` | WebP and JPEG 2000 files from cameras and other programs, camera raw timing with this build, other processors, files outside the file cache. |

| 12 megapixels | With the spare, before | After | Without, before | After |
| --- | --- | --- | --- | --- |
| WebP lossy | 287 | 116 (96–125) | 311 | 154 (146–164) |
| JPEG 2000 lossless | 594 | 220 | 758 | 265 |
| JPEG 2000 lossy | 393 | 181 | 458 | 228 |
| JPEG 2000 lossy, tiles | 338 | 176 | 417 | 206 |
| Radiance HDR | 129 | 93 | 155 | 145 |
| Amiga IFF | 137 | 88 | 152 | 153 |
| WBMP | 128 | 68 | 158 | 148 |
| XBM | 116 | 83 | 146 | 140 |
| DDS BC7 | 129 | 76 | 160 | 160 |
| PCX | 140 | 134 | 161 | 149 |

## Evidence, 2026-12-26, faster PNG, TIFF and OpenEXR

Same PC as below, compiler XAX `8c1773c3`, installed executable unless marked *. "Before" is the build without `xpv-winui-few`. The 12-megapixel pictures hold noise, so they are harder than most photos.

| Status | Result |
| --- | --- |
| `EXECUTED` | All fourteen check programs exit 0. The PNG checks were made again, because parameters moved. |
| `EXECUTED` | 204 small TIFF, PNG and OpenEXR files *: in the 158 that give a scaled picture, no value is more than 2.1 of 255 from the exact mean. 40 with alpha give the full picture instead. 6 PNG files go to Windows, as before. |
| `EXECUTED` | 47271 damaged TIFF, PNG and OpenEXR files * give no crash or hang. |
| `EXECUTED` | The 30 HEIC files * give the same result as before: 29 as the reference decoder, one refused on purpose. |
| `MEASURED` | First picture with the spare, median of 7: TIFF LZW 94 ms (89–99), OpenEXR ZIP 101 (101–103) and PIZ 101 (97–110), PNG 104 (100–111), HEIC 92 (84–99), JPEG 81 (77–82). OpenEXR and PNG miss 100 ms by 1 to 4 ms. |
| `MEASURED` | Without the spare, before and after in turn, median of 8: PNG 183 and 175 ms, TIFF 170 and 158, OpenEXR ZIP 217 and 165, HEIC 175 and 162. A second run of 7, only after: 168, 156, 161 and 153. All miss 150 ms. |
| `MEASURED` | Decoding and scaling to 1804 pixels *: PNG 52 ms, TIFF 45, OpenEXR ZIP 53, HEIC 44. |
| `NOT RUN` | Other processors, files outside the file cache, little memory. |

## Evidence, 2026-12-26, spare that has drawn once

Same PC as below, compiler XAX `8c1773c3`, installed executable.

| Status | Result |
| --- | --- |
| `EXECUTED` | All fourteen check programs exit 0. |
| `EXECUTED` | 50 cycles with closes from 0 to 400 ms: all served by the spare, all exit 0, one process afterwards. Three photos at once give three windows. After a killed spare the next photo opens by itself. `/?endspare` leaves no process. |
| `EXECUTED` | The spare never had the focus: when it started, when another window was closed or minimised, and after its own photo was closed. With only one of the two window styles it did take the focus. |
| `EXECUTED` | Window size, styles, taskbar button, title, arrow key, Escape and the message for a damaged file are the same as before, cold and from the spare. A waiting spare has no taskbar button. |
| `MEASURED` | First picture with the spare, median of 5, before and after: small BMP 72 and 49 ms, 12-megapixel JPEG 97 and 77, 12-megapixel HEIC 110 and 92 (89–97). The next photo had the shape of the last one; with another shape it is about 10 ms slower. |
| `MEASURED` | Without the spare nothing changes: 138, 136 and 162 ms. HEIC still misses 150 ms. |
| `MEASURED` | A waiting spare: 42 MB private bytes (1 more than before), 634 handles, no CPU time in 8 s. |
| `NOT RUN` | Several monitors, Task View, remote desktop. |

## Evidence, 2026-12-26, HEIC

Same PC as below, compiler XAX `8c1773c3`, installed executable unless marked *. The test pictures were coded with x265 and compared with FFmpeg's HEVC decoder. Both were used for testing only and are not part of XPV.

| Status | Result |
| --- | --- |
| `EXECUTED` | All fourteen check programs exit 0. |
| `EXECUTED` | 29 made-up files * equal the reference decoder in every pixel: grids, turned and cropped pictures, block sizes 16 to 64, transform skip, edge smoothing, sample offsets, several quantizers. One file with several slices for each tile is refused on purpose and goes to Windows. |
| `EXECUTED` | At half size * the same 29 files differ from the mean of 4 pixels of the reference by 0.36 of 255 or less on average. The scaler differs from an exact area mean by 0.49 on average and 3 at most. |
| `EXECUTED` | A file that names the BT.601 matrix, as phones do, differs from its original by 0.98 on average *. Windows' decoder gives 4.06, because it always uses BT.709. XPV follows the file, so such photos have other colours than before. |
| `EXECUTED` | Damaged files *: the first 53141 found two crashes, from a header with more tiles than the picture needs. After the fix another 90311 give no crash or hang. |
| `EXECUTED` | Seven broken variants * all make the HEIC checks fail. |
| `EXECUTED` | Turning a HEIC and a BMP on screen by four quarter turns. |
| `MEASURED` | First picture, 12 megapixels, median of 7: 110 ms (105–119) with the spare and 159 ms (153–174) without. Earlier the same day 439 and 449. Both miss the target. |
| `MEASURED` | Decoding and scaling to 1804 pixels *: 41 ms for 12 megapixels, 145 ms for a 45-megapixel photo. |
| `NOT RUN` | Photos straight from an iPhone, 10-bit files, sequences, other processors, little memory. |

## Evidence, 2026-12-26, OpenEXR

Same PC as below, compiler XAX `8c1773c3`, installed executable unless marked *. The files were made with the official OpenEXR library 3.5.5, which was used for testing only and is not part of XPV.

| Status | Result |
| --- | --- |
| `EXECUTED` | All thirteen check programs exit 0. |
| `EXECUTED` | 168 files * with each of the 8 compressions, halves and floats, lines and tiles, alpha, gray, layers, extra channels, two parts and a shifted data window are within 1 of 255 of the library's values. |
| `EXECUTED` | 1500 damaged files * give no crash or hang: 368 opened, 1132 refused. |
| `EXECUTED` | 7 of 12 broken variants make the OpenEXR checks fail. One changes nothing for a valid file. The other four are not noticed: a block a few times too large, short runs of absent codes, a wrong tile number, and a second layer beside the plain colours. |
| `MEASURED` | 24 megapixels of noisy halves, decoder and writing the result *: ZIP 175 ms, PIZ 293 ms, PXR24 469 ms, B44 142 ms. |
| `MEASURED` | First picture, 12 megapixels, median of 3: ZIP 197 ms with the spare and 209 without, PIZ 228 and 222. Both miss the target. |
| `NOT RUN` | Files from other programs, files of several gigabytes. |

## Evidence, 2026-12-26, JPEGs at half size

Same PC as below, compiler XAX `8c1773c3`. The checks used the installed executable; the times are from a test program that calls the graph's decoder. The photos are the owner's.

| Status | Result |
| --- | --- |
| `EXECUTED` | All twelve check programs exit 0. |
| `EXECUTED` | 137 photos give the same picture as before in every pixel. |
| `MEASURED` | 46 of them now use the 1/2 path, median 20 megapixels. Decoding takes 128 ms instead of 208, 90 % are done in 202 ms instead of 334. Processor time is about the same, 219 instead of 226 ms. The other sizes did not change. |
| `EXECUTED` | 7 of 9 broken variants make the checks fail. One is harmless below the width limit of 16384, one loosens a range that no sample reaches. |
| `NOT RUN` | First picture timing from the start of the program. |

## Evidence, 2026-12-26, holding an arrow key

Same PC as below (8 cores, 16 logical processors, 40 GB), compiler XAX `8c1773c3`, installed executable.

| Status | Result |
| --- | --- |
| `EXECUTED` | All twelve check programs exit 0. |
| `MEASURED` | Filmstrip while a key is held, both directions: 9 to 11 of 11 places filled, and fewer only at the real ends of the list. Before: 3 of 11. |
| `MEASURED` | Pace on this PC is unchanged, as expected with 8 decodes: 63 and 64 pictures in 4 s, median gap 47 and 48 ms, 61 s of processor time, at most 1044 MB. Before: 61 and 62 pictures, 48 ms, 58 s, 1043 MB. |
| `EXECUTED` | Closing at 8 moments while browsing: exit 0 every time. |
| `EXECUTED` | 10 broken variants of the new code: 6 make the browse checks fail. 3 change only limits that this PC does not reach, and one that forgets to free photos is not noticed. |
| `MEASURED` | One thread instead of three for photos further ahead was tried and left out: 137 photos took 18 to 24 % longer in three rounds. |
| `NOT RUN` | Other processors, a PC with little free memory. |

## Evidence, 2026-12-26, BigTIFF

Same PC as below, compiler XAX `8c1773c3`, installed executable unless marked *. The files were made with Pillow and a small generator.

| Status | Result |
| --- | --- |
| `EXECUTED` | All twelve check programs exit 0. |
| `EXECUTED` | 100 files *, both byte orders: 78 are decoded by XPV and match in every pixel. 22 get a classic directory (16 bits, turned, JPEG, fax, CMYK, bilevel) and Windows' codec then gives the pixels of the original. |
| `EXECUTED` | Strips more than 5 GB into a sparse file *, plain and Deflate, match in every pixel. A turned picture of that size is refused. |
| `EXECUTED` | 1500 damaged files * give no crash or hang: 1080 opened, 420 refused. |
| `EXECUTED` | 7 of 8 broken variants of the new code make the packed checks fail. The one that leaves out the padding of values with an odd size is not noticed, because no sample has such a value. |
| `NOT RUN` | Files from real programs, opening one on screen, first picture timing. |

## Evidence, 2026-12-26, sharp pictures while browsing

Same PC as below (16 logical processors, 2560 by 1440), compiler XAX `8c1773c3`, installed executable, the PC in normal use. The folder holds 137 progressive JPEG files, median 37 megapixels, largest 476.

| Status | Result |
| --- | --- |
| `EXECUTED` | All twelve check programs exit 0, read as full 32-bit codes. Earlier runs were read through a shell that keeps only the lowest 8 bits, so bits 8 and up went unseen; all programs were run again. The thirty-five transactions replay to the same graph. All 10 broken variants of the new code make the browse checks fail. |
| `MEASURED` | Centre of the picture while a key is held for 3 s, compared with the same photo at rest: 41 of 42 pictures within 1 of 255. The build before: 1 of 62. |
| `MEASURED` | Pictures shown while a key is held for 4 s: 53 to 65, median gap 47 to 51 ms, 90th percentile 79 to 98, longest 453. The build before: 75 to 81 coarse ones. With the filmstrip visible 46 and 46, median gap 62 and 48 ms. |
| `MEASURED` | Single steps: median 30 to 35 ms, 90th percentile 48 to 49; the build before 33 and 40. |
| `MEASURED` | Private memory up to 1.1 GB while a key is held, 145 to 207 MB after. Processor time 58 to 69 s for holding both ways, about 8 s before. |
| `EXECUTED` | 8 closes while browsing and 40 closes right after opening exit 0. |
| `NOT RUN` | Less than 3 GiB of free memory, processors with fewer cores, slow or network drives, folders of slow formats, start-up and first picture timing. |

## Evidence, 2026-12-26, animation

Same PC as below, compiler XAX `8c1773c3`, final executable unless marked *, the PC in normal use. The files were made with Pillow and with a small generator.

| Status | Result |
| --- | --- |
| `EXECUTED` | All twelve check programs exit 0. The thirty-four transactions replay to the same graph. All 17 broken variants of the frame code make the animation checks fail. |
| `EXECUTED` | Three GIF, two WebP and five APNG files of 400 by 300 with every kind of disposal and blending, a hidden first picture and split data: every captured frame but those of one APNG is within 1 of 255 of a reference, in the right order. That one was compared only with Pillow, which blends its half-transparent text differently. |
| `EXECUTED` | 1350 damaged GIF, WebP and APNG files * give no crash. A file with two repeats stops on its last frame and uses no more processor time. Zooming and resizing while playing. 45 steps through the folder while playing leave 854 handles, 891 before. |
| `EXECUTED` | Closing 150 to 470 ms after opening: 40 of 40 end with 0. The build before crashed in 6 of 40, because the dock was still wired up after the window had let go of its content. |
| `MEASURED` | Frames change within about 25 ms of their time, and the error does not add up. 1920 by 1080 at 25 frames per second: GIF 39%, WebP 54 to 78%, APNG 19 to 45% of one processor, about 105 MB private memory. |
| `NOT RUN` | Files from other programs, animated AVIF and HEIF sequences, a PC without the WebP extension, minimizing while playing, start-up and first picture timing. |

## Evidence, 2026-12-26, fast browsing, filmstrip and motion

Same PC as below, compiler XAX `8c1773c3`, final executable, the PC in normal use. Folder of 137 progressive JPEGs of 16 to 476 megapixels, 716 MB, in the file cache. Right and then left held for 4 s each. The key repeats about every 47 ms.

| Status | Result |
| --- | --- |
| `EXECUTED` | All eleven check programs exit 0. The thirty-three transactions replay to the same graph. All 13 broken variants of the small picture, fit and cache code make the browse checks fail. |
| `EXECUTED` | Clicks on thumbnails, zoom button, details, delete and undo, 10 files with and without a Windows thumbnail. Eight closes right after 4 to 32 quick steps end with 0. |
| `MEASURED` | Pictures shown while holding: before 9 and 11, median gap 329 and 319 ms; now 76 and 78, median gap 47 ms. The filmstrip visible: 76 and 79, 47 ms. |
| `MEASURED` | The same starting about 0.4 s after the window opened: 73 and 76 pictures, 47 ms. 60 baseline JPEGs of 13.5 megapixels: a picture at each repeat to the end of the folder. |
| `MEASURED` | The window answers within 7 ms at most, median 0.3 to 0.4 ms. |
| `MEASURED` | One step at a time, key to first change on screen, 24 steps: before 33 ms median, 40 ms 90th percentile; now 35 and 49 ms. |
| `NOT RUN` | Start-up and first picture timing of this build. The look of the motion was judged from single captures, not from a recording. Folders on slow or network disks. |

## Evidence, 2026-12-25, eight more formats

Same PC as below. * marks a test build that holds the same decoders.

| Status | Result |
| --- | --- |
| `EXECUTED` | All eleven check programs exit 0. The thirty-two transactions replay to the same graph. All 20 broken variants of the new decoders make the new checks fail. |
| `EXECUTED` | 233 made-up files * match a reference decoder: HDR and PFM within 1 of 255, the others in every pixel. 1600 damaged files * give no crash, hang or handle leak. |
| `EXECUTED` | On screen PSB, PFM, SGI, Sun raster and Amiga files match the PNG of the same picture in every pixel, WBMP and XBM match each other. PSD was partly covered by another window; its decoded pixels * match. HDR differs by up to 21 in dark channels beside a bright one, because the format gives the three colours one exponent. |
| `MEASURED` | Decoding a 12-megapixel picture *, the processor about half busy with another program: Sun raster 85 ms, SGI 114, WBMP 120, PSD plain 116 and run-length 155, PFM 168 (625 on one thread), XBM 186, HDR 199, Amiga 24 bit 264 (1348 before eight pixels at a time). |
| `NOT RUN` | Startup and first-picture timing, for the same reason. Files from Photoshop or other programs: all samples were made for the tests. |

## Evidence, 2026-12-25, sharing and keyboard focus

Same PC as below.

| Status | Result |
| --- | --- |
| `EXECUTED` | All ten check programs exit 0. The thirty-one transactions replay to the same graph. |
| `EXECUTED` | **Share** three times in one window, the last after moving to another photo: the share window shows the right name, size and thumbnail. XPV closes with 0 while the share window is open. |
| `EXECUTED` | Fixed: about 300 ms after a photo window was closed, the waiting spare took the keyboard focus from the program in use. This happened in 4 of 4 closes before and in none of 4 now. Keys still work in a window opened from the spare. |
| `EXECUTED` | **Set as desktop background** and **Set as lock screen** with a made-up picture; both took effect. The owner's own pictures were put back and compared. |
| `NOT RUN` | Startup timing: another program kept the processor about half busy. Sending a shared file to another program or person. **Edit**, **Print**, **Open with** and **Show in File Explorer**. |

## Evidence, 2026-12-25, filmstrip, details, rename, copy and lock screen

Same PC as below.

| Status | Result |
| --- | --- |
| `EXECUTED` | All ten check programs exit 0. The thirty transactions replay to the same graph. Six broken variants of the file name rule make the browse check fail. |
| `EXECUTED` | Filmstrip with 31 files: thumbnails right at the start, middle and end, a damaged file shows an icon, a click opens the photo. 60 photos in a row took private memory from 74 to 96 MB and handles from 786 to 789. |
| `EXECUTED` | Details of a made-up photo with camera data, before and after a rename. |
| `EXECUTED` | Rename through Windows' dialog. A taken name and another folder are refused and change nothing. Browsing goes on from the same place. |
| `EXECUTED` | **Copy** of a photo with EXIF orientation 6 gives an upright 2000 by 3000 picture with all four corners right, and 3000 by 2000 after a turn. The file is on the clipboard too. |
| `EXECUTED` | Again on this build: delete, undo, slideshow, the 48 rotation readings, and 110 closes while the dock is made, none failed. |
| `NOT RUN` | **Set as lock screen** and **Set as desktop background**, because they change the owner's settings (run later, see above). **Edit**, **Print**, **Open with** and **Show in File Explorer**. Copying a photo above `COPY_MOST` pixels. |

`MEASURED`, time to the photo in ms, median of 3, two runs each in the order before, now, now, before. "Before" is the build without browsing, dock, commands and everything after them:

| Photo | Without the spare, before | now | With the spare, before | now |
| --- | --- | --- | --- | --- |
| JPEG, 6 megapixels | 138, 133 | 139, 135 | 78, 76 | 76, 77 |
| PNG, 6 megapixels | 131, 128 | 127, 128 | 98, 99 | 93, 96 |
| Progressive JPEG, 13.5 megapixels, sharp picture | 164, 153 | 148, 148 | 149, 250 | 244, 245 |

## Evidence, 2026-12-25, rotation and saving a copy

Same PC as below.

| Status | Result |
| --- | --- |
| `EXECUTED` | All ten check programs exit 0. The twenty-eight transactions replay to the same graph. |
| `EXECUTED` | Eight made-up pictures with four coloured corners (PNG, BMP, baseline and large progressive JPEG with EXIF orientations 1, 6 and 7): right at first, after each of three turns right and one left, and at 100%. 48 readings, none wrong. |
| `EXECUTED` | **Save a copy** through Windows' dialog gives a file with the same bytes. This ran on the build just before the fix below. |
| `EXECUTED` | Fixed: closing the window while the dock was being made could end XPV with `0xC000001D`, because Windows gives a DPI of 0 for a window that is gone. Of 110 closes at that moment, 14 failed with `xpv-winui-commands` and none now. |
| `NOT RUN` | Rotating HEIC, AVIF and camera raw files. **Save a copy** onto the photo itself or to a full or read-only drive. |

`MEASURED`, time to the photo in ms, median of 3, two runs each in the order before, now, now, before. "Before" is the build without browsing, dock, commands and rotation:

| Photo | Without the spare, before | now | With the spare, before | now |
| --- | --- | --- | --- | --- |
| JPEG, 6 megapixels | 145, 136 | 140, 139 | 81, 76 | 76, 77 |
| PNG, 6 megapixels | 133, 128 | 127, 127 | 98, 93 | 91, 94 |
| Progressive JPEG, 13.5 megapixels, sharp picture | 157, 158 | 149, 156 | 248, 242 | 247, 245 |

## Evidence, 2026-12-25, browsing, dock and commands

Same PC as below. Made-up pictures were used, in a folder of nine photos (one of them damaged) and some other files.

| Status | Result |
| --- | --- |
| `EXECUTED` | All ten check programs exit 0. The twenty-seven transactions replay to the same graph. |
| `EXECUTED` | Eight broken variants of the list code: 6 make the check fail. Two are equivalent, as they only change how long an unknown extension may be. |
| `EXECUTED` | Browsing with the keys gives File Explorer's order, stops at both ends and shows the right pictures. The damaged photo shows its message. |
| `EXECUTED` | 60 fast changes: private memory 88 to 95 MB, handles 756 to 759. |
| `EXECUTED` | The dock appears when the mouse moves, and the wheel over it changes photos. The accessibility tree holds every button by name. |
| `EXECUTED` | Delete, **Undo**, two deletes in a row and deleting the last photo. The file stays until the time for **Undo** is over. |
| `EXECUTED` | Slideshow start, next photo and stop; right-click menu, **Copy**, **Copy as path** and **Properties**. The window closes with 0 after each. |
| `NOT RUN` | **Set as desktop background**, **Edit**, **Print**, **Open with** and **Show in File Explorer**, which change settings or open other apps. Delete on a removable drive. Folders with more than 131072 photos. Buttons with touch or a pen. |

`MEASURED`, time to the photo in ms, median of 3, two runs each in the order before, now, now, before:

| Photo | Without the spare, before | now | With the spare, before | now |
| --- | --- | --- | --- | --- |
| JPEG, 6 megapixels | 141, 133 | 138, 145 | 76, 74 | 78, 74 |
| PNG, 6 megapixels | 129, 123 | 126, 124 | 97, 96 | 96, 95 |
| Progressive JPEG, 13.5 megapixels, sharp picture | 157, 151 | 156, 150 | 244, 152 | 241, 145 |

"Before" is the build without these three transactions. The time to open a photo is unchanged.

## Evidence, 2026-12-25, large progressive JPEGs on three threads

Same PC as below. "Before" is the build without `xpv-winui-jpeg-threads`.

| Status | Result |
| --- | --- |
| `EXECUTED` | All nine check programs exit 0. The twenty-four transactions replay to the same graph. |
| `EXECUTED` | All 211 real photos that qualify, and 142 damaged copies, give the same decision and the same bytes as before. |
| `EXECUTED` | 11 broken variants of the thread code: 8 make the checks fail. One is equivalent. Two leave out checks for a file that changes or disappears between two opens, which no test covers. |
| `EXECUTED` | On screen, six photos match the build before in every pixel, twice. |
| `NOT RUN` | Photos not in the file cache, fewer than 16 processors, a thread that cannot be created. |

`MEASURED`, two runs each, in ms:

| Photo | Decoder before | Decoder now |
| --- | --- | --- |
| 1/4, eight photos of 22 to 133 megapixels, median of 5 | 157–443 | 98–288 |
| 1/8, eight photos of 89 to 259 megapixels, median of 5 | 126–284 | 60–131 |

| Photo on screen | Sharp picture before | Sharp picture now |
| --- | --- | --- |
| 1/4, four photos by file size | 223, 214; 429, 446; 513, 527; 778, 781 | 188, 160; 204, 202; 423, 433; 569, 575 |
| 1/8, two photos | 169, 173; 401, 395 | 135, 132; 156, 156 |

Peak memory grew by at most 6 MB. The time until the first, softer picture is not affected.

## Evidence, 2026-12-25, PNG

One 2560x1440 screen at 100% scaling, 16 logical processors, compiler XAX `8c1773c3` (release 0061). "Before" is the build without `xpv-winui-png`.

| Status | Result |
| --- | --- |
| `EXECUTED` | All nine check programs exit 0. The twenty-three transactions replay to the same graph. |
| `EXECUTED` | 26 broken variants of the decoder: 24 make the new checks fail. One lets threads end while others still read their values; it crashes in 32 of 600 runs of its own and in some runs of the checks, the real decoder in none of 600. One weakens the test for a block start; the retry makes up for it, so only time is lost. |
| `EXECUTED` | 48 made-up files, two pictures of 12 megapixels and five of 24 to 48 megapixels match Pillow in every pixel. 15 of the 16 accepted check files match Windows' codec; the other has a wrong checksum, for which Windows leaves the last rows black. |
| `EXECUTED` | 8,000 damaged files outside the check program: no crash and no hang. |
| `EXECUTED` | On screen, 13 files match the build before in every pixel: RGB, RGBA, gray, gray with alpha, palette with and without alpha, upright, light, 16-bit, transparent colour, fast compression, cut and damaged. |
| `EXECUTED` | Two 12-megapixel files decode with one, two and sixteen processors. Window states, spare, option and 30 closes behave as before. |
| `MEASURED` | Decoding 12 megapixels peaks at about 350 MB of committed memory. |
| `NOT RUN` | PNG files from cameras, phones or other encoders than zlib and Pillow, and a PNG not in the file cache. |

First picture, `MEASURED` on the final build with the PC quiet, in ms. Each cell holds the medians of two rounds of 3; the builds took turns. Both files have 12 megapixels; the noisy one imitates a photo with sensor noise.

| Sample | Spare before | Spare now | Cold before | Cold now |
| --- | --- | --- | --- | --- |
| PNG, light | 160, 162 | 126, 119 | 149, 150 | 150, 143 |
| PNG, noisy | 208, 214 | 152, 150 | 211, 230 | 164, 175 |

So PNG still misses 100 ms with the spare, and the noisy one 150 ms without it. The light file is left to Windows without the spare; an earlier build that decoded it there took about 158 ms. One cold start of the build before took 1,121 ms and does not change its median.

## Evidence, 2026-12-25, TIFF and GIF

One 2560x1440 screen at 100% scaling, 16 logical processors, compiler XAX `8c1773c3` (release 0061). "Before" is the build without `xpv-winui-tiff-gif`.

| Status | Result |
| --- | --- |
| `EXECUTED` | All eight check programs exit 0. The twenty-two transactions replay to the same graph. 27 broken variants of the decoders each make the new checks fail. |
| `EXECUTED` | 76 made-up files and 7 pictures of 12 megapixels match Pillow in every pixel. 31 small files were also compared with Windows' codec: all match. The first comparison had shown that row differences must be ignored for uncompressed and PackBits files. |
| `EXECUTED` | 14,000 damaged files outside the check program: no crash and no hang. |
| `EXECUTED` | On screen, 10 files match the build before in every pixel, among them transparent, interlaced and offset GIF, tiles, inverted gray, alpha, a turned TIFF and a cut GIF. A cut TIFF shows the same error with both. |
| `EXECUTED` | Four large files look the same with 1, 2 and 16 processors. Eleven camera raw files open; nine match earlier pictures, and the other two match the build before when repeated. |
| `EXECUTED` | Window states, spare, option and 30 closes behave as before. |
| `NOT RUN` | TIFF files from real scanners or cameras' own software, and a GIF or TIFF not in the file cache. |

First picture, `MEASURED`, medians of 3 in ms. All are 12 megapixels; the noisy ones imitate a photo with sensor noise.

| Sample | Spare before | Spare now | Cold before | Cold now |
| --- | --- | --- | --- | --- |
| TIFF LZW | 166 | 96 | 152 | 149 |
| TIFF uncompressed | 95 | 83 | 134 | 143 |
| GIF | 104 | 92 | 137 | 138 |
| TIFF LZW, noisy | 209 | 104 | 202 | 154 |
| TIFF Deflate, noisy | 182 | 133 | 175 | 172 |
| GIF, noisy | 130 | 107 | 142 | 151 |
| PNG, not changed | 155 | 153 | 146 | 147 |

Without the spare, uncompressed TIFF and noisy GIF were 9 ms slower in this run. Their ranges overlap (133–147 and 137–156, 134–142 and 141–155).

## Evidence, 2026-12-25, touch, pen, screen readers and items not run before

One 2560x1440 screen at 100% scaling without touch, 16 logical processors, compiler XAX `8c1773c3` (release 0061). Touch and pen input was made with `CreateSyntheticPointerDevice`. Rows marked * ran on the build before this change, whose decoders are the same.

| Status | Result |
| --- | --- |
| `EXECUTED` | All seven check programs exit 0. The twenty-one transactions replay to the same graph. Five broken variants of the conversions make the touch checks fail. |
| `EXECUTED` | Before the change, a double tap worked but a finger or pen drag and a pinch did nothing, and UI Automation gave the photo an empty name. |
| `EXECUTED` | A finger drag of 451 by 271 pixels moves the photo by 449 by 269, a pen drag by 448 by 268. Spreading two fingers to 6.0 times their distance zooms by 5.92, about their centre. A double tap zooms and returns exactly to the first picture. |
| `EXECUTED` | UI Automation shows one image named like the file, at fit and zoomed, with and without the spare. |
| `EXECUTED` | Wheel, left drag and double click give the same pixels as the build before. Window states, spare, option and 30 closes behave as before. |
| `MEASURED` | First picture, medians of 6, before and after: baseline JPEG 82 and 80 ms with the spare, 131 and 133 ms without; progressive 50 and 50, 135 and 131 ms. |
| `EXECUTED` | A PNG, a QOI, two JPEG and a JPEG 2000 file look the same with one, two and sixteen processors. |
| `EXECUTED` | Public samples from a Canon EOS Kiss F and EOS R6 Mark III, Sony ILCE-7M5, Panasonic DC-FZ83, Olympus SP550UZ, Pentax K-r, Leica M8, DJI FC4382, Samsung EK-GN120, Fujifilm X-T30 III and Nikon D2Xs open and close with exit 0. The Leica file shows only a 320x240 picture and the DJI file only a 960x720 one. |
| `EXECUTED` | The live thumbnail that Alt+Tab and Task View use shows the photo. |
| `EXECUTED` | A cursor file matches its PNG exactly *, and animated WebP and PNG files show their first frame exactly *, an animated GIF within the difference of its palette *, and an animated AVIF opens on its first frame *. |
| `EXECUTED` | `WM_POWERBROADCAST` for suspend and resume is answered and the window stays. `WM_QUERYENDSESSION` returns 1 *. |
| `MEASURED` | Files dropped from the file cache, medians of 5, cached and dropped, with the spare *: JPEG 80 and 83 ms, progressive 49 and 51, PNG 154 and 163, PPM 81 and 85, BC7 113 and 115, QOI 100 and 102, uncompressed TIFF 96 and 126, lossy JPEG 2000 399 and 423. Without the spare the medians differ by -31 to 11 ms. This drops the photo only, not XPV or Windows. |
| `NOT RUN` | A second monitor and a real touch screen or pen, because this PC has none. A real scaling, theme or power change and sign-out, because the owner's settings are not to be changed. Narrator itself, JPEG 2000 files from real cameras or scanners, a cold start after a reboot. |

## Evidence, 2026-12-25, fullscreen

| Status | Result |
| --- | --- |
| `EXECUTED` | A 108-megapixel PNG, with real key input, from a cold start and from the spare. `F11` during `Opening`, then `Esc` after the photo appeared: the previous build leaves an 816x639 window, this one the 1820x1392 window that the photo gets without fullscreen. A window moved and resized during `Opening` returns to where the user put it. |
| `EXECUTED` | Ten repeats of a held `F11` leave the previous build windowed and this one fullscreen. Six repeats of a held `Esc` in fullscreen closed the previous build's window; this one only leaves fullscreen. Holding `+` still zooms. |
| `EXECUTED` | The four check programs rooted at the graph exit 0. Cold and spare windows match in the window states tested, the spare option works, and 30 closes exit 0. |

## Evidence, 2026-12-25, formats

One 2560x1440 screen at 100% scaling, compiler XAX `8c1773c3` (release 0061). "Previous" is the build without `xpv-winui-formats`. The rows marked * ran before the last change, which passes PNG icon entries on unchanged; the others ran on the final executable.

| Status | Result |
| --- | --- |
| `EXECUTED` | All five check programs exit 0. All 16 broken variants of the QOI and icon code make the format checks fail. |
| `EXECUTED` | The 10 QOI reference pictures match their PNG versions. * 360 made-up pictures come back exactly, 360 cut files are refused, and 360 damaged files give no crash or leak. |
| `EXECUTED` | 28 samples of the formats that open were shown and closed with exit 0. The first time * those with a reference matched it within 2 of 255, except AVIF. On the final executable all 28 look the same but for about 30 pixels, by 3 at most. In the sample examined these are the rounded window corners. |
| `EXECUTED` | * A 24-megapixel QOI file and the same picture as PNG and BMP match in every pixel at fit, fullscreen and zoom. |
| `EXECUTED` | An icon whose entries are PNGs without alpha opens; the previous build shows the error message. |
| `EXECUTED` | The AVIF codec gives the same colours with both builds. Pure magenta in a BT.601 file has green 41 instead of 1, as decoding it with BT.709 predicts. |
| `EXECUTED` | Damaged and oversized QOI files, TGA, JPEG 2000, DDS and JPEG XL show the error message. An icon whose largest entry is cut shows Windows' choice instead. |
| `EXECUTED` | 12 photos against the previous build *: 10 match in every pixel. Two differed once and then matched in six of six repeats each on the final executable. Another window on top is the likely cause; it was seen to spoil a later capture. |
| `EXECUTED` | 60 closes, 50 cycles (39 MB, 621 handles, all served by the spare), three photos at once, a killed spare and the spare option behave as before. |
| `EXECUTED` | One window of the previous build took more than 6 s to close, once, while other programs loaded the PC. It did not happen again and the cause is unknown. |
| `MEASURED` | First picture of the previous and this build *, medians of 8: small photo cold 146 and 150 ms, spare 51 and 52; medium 156 and 161, 69 and 72; large 154 and 154, 88 and 88. The differences are within the spread. |
| `MEASURED` | First picture by format, medians of 7 on a quiet PC: the table in [formats](formats.md#support-and-speed), ranges below. |
| `MEASURED` | * A 24-megapixel QOI file peaks at 158 MB of commit, the same picture as PNG at 69 MB, because the whole picture is decoded first. |
| `NOT RUN` | CUR files on screen, animated AVIF, JPEG XL with Microsoft's extension, other raw cameras, an uncached file, a second monitor, other display scaling. |

| Sample | Spare, ms (range) | Cold, ms (range) |
| --- | --- | --- |
| AVIF | 186 (182–190) | 182 (179–198) |
| BMP | 86 (82–89) | 137 (134–140) |
| GIF | 102 (101–107) | 131 (123–136) |
| ICO, 256x256 | 43 (36–44) | 120 (120–123) |
| JPEG baseline | 83 (80–85) | 135 (123–135) |
| PNG | 157 (151–159) | 149 (145–156) |
| QOI | 106 (102–107) | 133 (129–143) |
| WebP lossy | 226 (221–237) | 237 (233–241) |
| WebP lossless | 256 (252–262) | 267 (262–276) |
| TIFF LZW | 165 (160–167) | 156 (152–164) |
| JPEG progressive | 52 (50–58) | 131 (128–141) |
| TIFF uncompressed | 99 (96–106) | 131 (128–141) |
| HEIC sample | 179 (169–184) | 175 (173–187) |
| NEF sample | 396 (391–404) | 403 (401–412) |
| RAF sample | 578 (574–583) | 589 (582–603) |

`native_stream` and the JPEG decoders do not test their 1 MiB allocation themselves. If Windows cannot commit that much memory, XAX's `heap.view` stops the process at that point, before the memory is used.

## Evidence, 2026-12-25, progressive JPEGs at 1/4

One 2560x1440 screen at 100% scaling, compiler XAX `8960ccc8` (release 0060-2). "Previous" is the build that does this only at 1/8. Times run from launch to the last change on screen, including the 150 ms fade.

| Status | Result |
| --- | --- |
| `EXECUTED` | All 184 qualifying photos of 452 (22 to 226 MP) were compared on screen with the previous build. 182 matched in every pixel the first time. Two differed in about 7,000 colour values once and then matched in four of four repeats each. The captures read the screen, so another window on top is the likely cause, but no image of the difference was kept. |
| `EXECUTED` | The 1/4 pictures of 346 of the 348 progressive 4:2:0 photos equal libjpeg-turbo's byte for byte. The other two, of 476 MP, are refused at 1/4 and use 1/8. |
| `EXECUTED` | 20 made-up photos match as well: sizes just below and above the limit, all EXIF orientations 2 to 8, 4:4:4, 4:2:2, baseline, an Adobe marker, and files cut or overwritten. |
| `EXECUTED` | 4,200 damaged files against the Windows codec at 1/4: 753 were accepted and gave the Windows pixels, 3,447 were refused. |
| `EXECUTED` | The check program exits 0 with 159 cases. 13 of 14 broken variants of the 1/4 code make it fail; in the other, a later condition still refuses the file. |
| `EXECUTED` | 30 closes from 0 to 1305 ms and 50 cycles exit 0 with a steady handle count. Cold and spare windows match in six states. Zoom, `F11` and resize match the previous build. The fade has the same steps as before. |
| `MEASURED` | 46 photos (every fourth of the 184 by size), single runs, last change / CPU / peak commit, medians. Below 50 MP (9): 635 ms, 734 ms, 156 MB before; 489 ms, 594 ms, 114 MB now. 50 to 90 MP (28): 828 ms, 891 ms, 241 MB; 561 ms, 680 ms, 169 MB. Above 90 MP (9): 1,565 ms, 1,594 ms, 452 MB; 968 ms, 1,125 ms, 302 MB. |
| `MEASURED` | All 184 photos, single runs: 32% sooner, 27% less CPU time and 31% less peak commit (medians). None took longer. Two used about 60 ms more CPU time. |
| `MEASURED` | First picture, medians of alternating runs, previous and this build: 100.7 MP cold 199 and 189 ms, spare 115 and 111 ms; 8.7 MP cold 155 and 153 ms, spare 52 and 51 ms. The differences are within the spread of the runs. |
| `MEASURED` | Three qualifying photos damaged on purpose took 0.16 to 0.67 s longer than before, single runs, because Windows starts only once the damage is found. |
| `NOT RUN` | A second monitor, other display scaling, an uncached file, a screen other than 2560x1440. |

## Evidence, 2026-12-25, very large progressive JPEGs

One 2560x1440 screen at 100% scaling, compiler XAX `8960ccc8` (release 0060-2). "Previous" is the build with the cross-fade. Pixels are captures of the whole photo area of the window after the last change.

| Status | Result |
| --- | --- |
| `EXECUTED` | All 27 qualifying photos of 452 (89 to 476 MP) show the same window and pixels as the previous build. The 1/8 pictures of all 348 progressive 4:2:0 photos equal libjpeg-turbo's byte for byte. |
| `EXECUTED` | 21 made-up photos with thin lines and text match as well: all EXIF orientations 2 to 8, sizes that are not multiples of 8 or 16, sizes just below and above the limit, 4:4:4, 4:2:2, baseline, an Adobe marker, and files cut or overwritten in the middle. |
| `EXECUTED` | 4,200 damaged files against the Windows codec: 2,225 were accepted and gave the Windows pixels, 1,975 were refused. None was accepted that Windows refuses. |
| `EXECUTED` | The check program exits 0. 19 of 22 broken variants of the decoder make it fail. The others are two rounding constants off by one, too small to show in the test images, and one condition that another check already implies. |
| `EXECUTED` | 30 closes from 0 to 1305 ms on a 100.7 MP and on a 476 MP photo exit 0. Fullscreen and resizing match the previous build, and so does zooming in; the few values that differ by 1 also differ between two runs of the previous build. |
| `MEASURED` | Launch to the end of the last change on screen, including the 150 ms fade, 476 MP, three runs: 3,973 to 4,276 ms before, 669 to 743 ms now. CPU time 4.1 to 4.4 s and 0.8 to 0.9 s, peak commit 1,429 and 302 MB. |
| `MEASURED` | The same, single runs: 342 MP 2,079 and 514 ms, 1,050 and 231 MB; 259 MP 1,851 and 499 ms, 821 and 205 MB; 89 MP 827 and 150 ms, 311 and 84 MB. |
| `MEASURED` | First picture, medians of 8 alternating runs, previous and this build: 216 MP cold 188 and 165 ms, spare 174 and 157 ms; 100.7 MP cold 172 and 173, spare 109 and 107; 8.7 MP cold 159 and 162, spare 53 and 56. The differences are within the spread of the runs. |
| `MEASURED` | A 104 MP photo damaged halfway took up to 239 ms longer than before, single runs. |
| `NOT RUN` | A second monitor, other display scaling, an uncached file, a screen other than 2560x1440. |

## Evidence, 2026-12-25, cross-fade

One 2560x1440 screen at 100% scaling, compiler XAX `8960ccc8` (release 0060-2). Changes on screen were read from captures of the XPV window. "Change" is the mean absolute difference per colour channel, 0 to 255, between one captured frame and the next, compared with the previous build, which switches in one step.

| Status | Result |
| --- | --- |
| `EXECUTED` | All three check programs exit 0. A wrong expectation for the preview geometry makes the zoom checks exit 16384. |
| `EXECUTED` | Preview to full picture, largest single change, fade / one step: a 100-megapixel photo 0.33 / 1.55, a second photo 0.35 / 1.63 (600x600 areas, about 6 ms a frame), over about 120 ms in some 20 frames. Served by a waiting spare: 0.33 and 0.37. Whole windows of five photos, at coarser capture rates, also changed in smaller steps wherever the preview faded. |
| `EXECUTED` | A new detail after zooming, largest single change, fade / one step: 0.80 / 3.08 and 0.36 / 1.57 on the 100-megapixel photo, 0.50 / 2.34 and 0.33 / 0.88 on the second. |
| `EXECUTED` | The preview and the full picture register to within 0.5 screen pixel at all four corners for a line pattern, the 100-megapixel photo and a rotated progressive one. The previous build's stretched preview was off by about 4 pixels on the line pattern. |
| `EXECUTED` | A preview that was painted only briefly or not at all (a small photo and the line pattern on this machine) is replaced in one step. A test build that reports animation effects as off replaces the preview and every detail in one step. |
| `EXECUTED` | Zoom and pan sent during the preview, and zoom, pan, `F11`, resize, maximise, the menu and minimise sent after it, end as with the one-step swap, pixel for pixel. A resize sent during the preview sometimes ends 1 level of 255 off in 223 pixels. A key sent before the picture has focus is ignored by both builds. |
| `EXECUTED` | 31 closes from 0 to 1.5 s after the window appeared, for a cold start and served by a spare, 40 closes on first sight and 20 during a 3-second fade of a test build all exit 0. 50 serve-and-close cycles showed the right photo every time, with stable handle counts and memory. Cold and spare windows matched for five photos, except once in one pixel by 2 levels, which two repeats did not show. |
| `NOT RUN` | Timing, Windows' animation setting actually turned off, a refused transition, a second monitor or a scale other than 100%, touch and pen. |

One 2560x1440 screen at 100% scaling, dark app theme, compiler XAX `ae718dfc`.

| Status | Result |
| --- | --- |
| `EXECUTED` | Both check programs, re-rooted, exit 0. A wrong expectation for any of the three new decisions makes the zoom checks exit 8192. |
| `EXECUTED` | Cold and spare windows were the same in window state and pixel for pixel through open, maximise, restore, `F11`, `Esc`, resize, wheel, drag, minimise and the menu, for five photos, for a test build at DPI 192 and for one with the other theme's title bar. |
| `EXECUTED` | No window of a waiting spare was visible from its start on, and it had no taskbar entry; a served window had the same taskbar icon as a cold one. Frames captured while the window appeared showed none brighter than both the screen before and the final one. |
| `EXECUTED` | Launched from a foreground window, the spare's window came to the front and `Esc` closed it without a click, as for a cold start; a launcher without that right gets a window behind it in both cases. |
| `EXECUTED` | A second photo while one was open, three launches at once, two windows closed together, a launch without a photo, damaged files, an `Opening` window with `F11`, `Esc` and close, a spare that was killed, suspended, failed to start or ended after taking a request, another copy's spare, 16 refused requests, `WM_CLOSE`, a simulated end of session and the Restart Manager. Never more than one spare waited. |
| `EXECUTED` | 50 cycles of serve, close and next spare: the right photo every time and one process afterwards; the waiting spare had 624 handles and 40.7 to 40.8 MB private bytes at cycles 1, 25 and 50. |
| `EXECUTED` | 40 served windows closed as soon as they appeared, among them during a slow decode: exit 0 every time and one spare afterwards. The earlier closes of a cold start behave as before. |
| `EXECUTED` | The menu by right click, `Shift+F10` and the Menu key; UI Automation reads the item's name and toggle state. A test build whose write fails shows the message. The value written by an app started outside this session's package was read back from the real `HKCU` by a process outside it, then removed. |
| `EXECUTED` | Cold start ignores a launcher's request for a maximised or minimised window, so the spare need not treat it differently. |
| `MEASURED` | Picture on screen, median of 10 rotating runs, mains power, CPU load 21 to 27%, previous build cold / this build cold / spare: 216 / 216 / 40 ms (small), 228 / 238 / 62 ms (medium), 228 / 228 / 77 ms (large). The spare's largest single value was 95 ms. |
| `MEASURED` | A waiting spare used 0 ms of CPU time over 62 seconds. |
| `NOT RUN` | Alt+Tab and Task View as pictures; a real theme, scale or display change, sleep, sign-out or shutdown; `WM_DPICHANGED` sent from outside (Windows refuses it with error 1159); an elevated process; a second user session; a screen reader. |

## Evidence, 2026-12-25, window icon and title bar

Windows on this machine was set to the dark app theme (`AppsUseLightTheme` 0) and 100% scaling.

| Status | Result |
| --- | --- |
| `EXECUTED` | Before: no window icon, title bar pixel 243 over black content. After: 16 and 32 pixel icons, title bar pixel 32. Both check programs, re-rooted, exit 0. |
| `EXECUTED` | Fixtures, damaged files, 12 closes, 60 early closes and closes during a slow decode behave as before. `WM_SETTINGCHANGE` sent to the app's own window puts an outside change of the attribute back. |
| `EXECUTED` | A test build reading the other theme gives the light title bar; one at DPI 192 gives 32 and 64 pixel icons; one that sends itself `WM_DPICHANGED` for DPI 144 gets 24 and 48. |
| `MEASURED` | Median of 16 alternating runs, warm file cache, CPU load 23 to 66%: picture visible 253.5 and 249.5 ms (small photo, before and after), 261.0 and 254.3 ms (medium). This script's figures are not comparable to the other sections'. |
| `NOT RUN` | A real theme or scale change, a second monitor, the icon as seen in the taskbar and Alt+Tab. |

## Evidence, 2026-12-25, startup

Same machine, busy with other work, warm file cache.

| Status | Result |
| --- | --- |
| `EXECUTED` | The transaction chain replays and builds. Both check programs, re-rooted, exit 0. |
| `EXECUTED` | Minimise, restore and close show 9 to 21 in-between frames as in the previous build, also on a window opened on a slow photo; a build that never clears the attribute shows none or one. |
| `EXECUTED` | F11, Alt+Enter and Esc, F11 and Esc on an `Opening` window, damaged files, a file that fails after its preview, 40 closes on first sight and 60 early closes behave as before. Handle, GDI and USER counts are unchanged. |
| `MEASURED` | Median of 14, picture visible and at rest, 32x48 photo 182 and 279 to 149 and 149 ms, 50 MP photo 181 and 283 to 157 and 157 ms. |
| `MEASURED` | App, median of 6, first picture against the previous build: 100.7 MP 455 to 342 ms, 50 MP 396 to 342 ms, 476 MP 411 to 291 ms. Final picture, CPU time and memory are within the spread. |
| `NOT RUN` | A failing `DwmSetWindowAttribute` (its result is unused), cold start, a second monitor or a scale other than 100%, Windows with animations turned off. |

## Evidence, 2026-12-25, faster preview decoder

Same machine, busy with other work.

| Status | Result |
| --- | --- |
| `EXECUTED` | The preview checks and the regenerated zoom checks exit 0. Scratch mutants of the bit reader, both code tables, the clamp table, the restart chunks and the thinning make the preview checks fail. One that drops the cancel read while composing does not. |
| `EXECUTED` | The old and new decoders gave the same result for 134376 streams made from six hand-made ones by truncation, byte changes and random mutation, 38529 of them accepted. |
| `EXECUTED` | Over 360 photos both accept the same 261. 257 pictures are identical and 4, thinned by 2, equal every second pixel of the old ones. |
| `EXECUTED` | Damaged files, zoom during the preview, 100 opens and closes before, during and after the preview behave as in the previous build. |
| `MEASURED` | Decoder alone, wall time of the process, median of 7: 100.7 MP 235 to 46 ms, 50 MP 160 to 22 ms, 476 MP 1524 to 101 ms. |
| `MEASURED` | App, median of 6, first and final picture against the build before the preview had its own thread: 100.7 MP 344/1566 to 276/1249 ms, 50 MP 275/682 to 244/472 ms, 476 MP 1757/6360 to 279/4517 ms. |

## Evidence, 2026-12-25, preview on its own thread

Same machine. Performance was not measured.

| Status | Result |
| --- | --- |
| `EXECUTED` | The preview checks and the regenerated zoom checks exit 0. Scratch mutants that ignore the cancel word, read past the frame header when checking eligibility or keep the file open make the preview checks fail. |
| `EXECUTED` | Scratch builds that delay one thread produced each order in the table above, for an upright and a rotated 54-megapixel progressive photo. A baseline JPEG and a PNG started no preview thread. |
| `EXECUTED` | Closes every 50 ms from 0 to 1500 ms, in the normal build and with either thread delayed, and 100 early and first-sight closes, exited with 0. Over 100 opens the handle count stayed at 630–632 (progressive) and 625–627 (baseline). |
| `EXECUTED` | Files damaged after the DC scans end with the same exit code as in the previous build. Zoom at 100% and zoom during the preview match the previous build pixel for pixel. |
| `EXECUTED` | A rotated progressive photo differs from the build without the preview by at most 1 of 255 after a preview was shown, as in the previous build, and not at all when it was not. |
| `NOT RUN` | Performance, a second monitor or a scale other than 100%, touch and pen. |

## Evidence, 2026-12-25, first-pass preview

Same machine. Performance was not measured.

| Status | Result |
| --- | --- |
| `EXECUTED` | The preview checks and the regenerated zoom checks exit 0. Scratch mutants of the decoder make the preview checks fail. |
| `EXECUTED` | Against Pillow's decode of the same DC scans: gray, 4:4:4 and 4:1:1 match exactly; 4:2:2, 4:2:0 and 4:4:0 differ by at most 6 (chroma upsampling), for sizes that are not multiples of 8 or 16 and with restart markers. 87 real photos differ by a mean of at most 0.38. Of 360 photos, the 261 progressive ones get a preview and the 92 baseline and 7 PNG ones do not. |
| `EXECUTED` | A scratch build confirms the preview is on screen before the final picture, at the same window size and title, for all eight orientations, and not for a baseline JPEG or a PNG. |
| `EXECUTED` | Zoom and pan during the preview of a 150-megapixel photo end pixel-identical to the previous build. 54 closes before, during and after the preview exited with 0. Files damaged after the DC scans end with the same exit code as in the previous build, also when the preview was already shown. |
| `NOT RUN` | Performance, a second monitor or a scale other than 100%, touch and pen. |

## Evidence, 2026-12-24, WinUI zoom

Same machine. Memory is the process private bytes, a count, not a timing. Performance was not measured.

| Status | Result |
| --- | --- |
| `EXECUTED` | At 100% the client equals the source pixels exactly for TIFF with all eight orientations, PNG and BMP, after panning, at the corners and after returning from fit. |
| `EXECUTED` | At 100% and after five pans, 476-megapixel progressive, 460-megapixel baseline and 225-megapixel progressive JPEGs differ from Pillow's decode by a mean of 0.00. Peak private bytes: 1445 MB, 143 MB and 803 MB. |
| `EXECUTED` | A crafted 23170×23170 4:4:4 progressive JPEG is shown and zoomed with a 3187 MB peak; 23171×23171 is rejected with `0x88982F51`. |
| `EXECUTED` | 200 zoom and pan cycles left handles, GDI and USER objects and private bytes no higher. Closing 0 to 2.5 s after `Ctrl+1` on the large progressive photos exited with 0. |
| `EXECUTED` | With decodes counted in a scratch build on the 476-megapixel progressive photo: 40-pixel pans, zoom to 125% and back, and leaving fullscreen started none; a pan beyond the margin, 80%, back to 100%, fullscreen and fit then 100% each started one. Every view at 100% matched the source pixels exactly. Peak private bytes: 1463 MB; a skipped pan stayed at about 73 MB. |
| `NOT RUN` | Performance, a second monitor or a scale other than 100%, touch and pen. |

A crafted progressive JPEG within the WinUI limit can make the Windows codec commit about 3.1 GB, and each new detail decode of it does so again.

## Evidence, 2026-12-23

Windows 11 build 26300, Ryzen 9 5900HS, 40 GB RAM, 3440×1440, XAX `e1920f9b5898ff4da6e574c735a54e2585ae8ee9`. Artifact hashes are in `build/XPV.sha256`. The times are informal medians with a warm file cache.

| Status | Result |
| --- | --- |
| `EXECUTED` | A 768-byte progressive JPEG claiming 65,000×65,000 pixels is rejected with a 6 MB peak commit. The previous build committed 25 GB. |
| `EXECUTED` | 58 closes at different points of a slow decode all exited with 0. The slowest took 40 ms in that run and 82 ms in a separate one. |
| `EXECUTED` | The check program exits 0 alone and on all four fixtures. |
| `EXECUTED` | The four fixtures and all eight EXIF orientations match reference decodes. |
| `MEASURED` | A 200-megapixel progressive JPEG shows its window after 189 ms and the photo after 6.2 s. Previously the window took 6.2 s. |
| `MEASURED` | A 600×400 JPEG shows its window and photo after 37 ms. |
| `NOT RUN` | Fuzzing beyond the four fixtures, HEIF, AVIF, WebP and RAW files, multiple monitors, Explorer drag-and-drop, and the performance qualification in the family contract. |

Known limitation: a progressive JPEG within the pixel limit can make the Windows codec commit several gigabytes for a moment (3187 MB at 23170×23170 in 4:4:4). Real photos of 476 megapixels need 1.4 GB in the same way, so XPV cannot refuse such files by size without refusing those photos.

## Evidence, 2026-12-25, JPEG 2000 and threads

One 2560x1440 screen at 100% scaling, 16 logical processors, compiler XAX `8c1773c3` (release 0061), final executable unless marked *.

| Status | Result |
| --- | --- |
| `EXECUTED` | All six check programs exit 0. The twenty transactions replay to the same graph. All 37 broken variants * of the decoders and their threads make the new checks fail. |
| `EXECUTED` | 41 made-up JPEG 2000 files match OpenJPEG: the 35 lossless ones in every pixel, the lossy ones within 1 of 255. 32 combinations of code-block styles come back exactly. |
| `EXECUTED` | The earlier 86 TGA, PNM, PCX, DDS and Apple icon files give the same result as before the threads. Five 12-megapixel files decoded 25 times * give the same bytes every time. |
| `EXECUTED` | 16,000 damaged JPEG 2000 files, 46,000 more * and 12,000 damaged files * of the other formats give no crash. An earlier build did crash on some: a component without samples in a tile was read past its end. The check program found it; that file is now one of its cases. |
| `EXECUTED` | On screen 12-megapixel lossless JPEG 2000, TGA, PPM, PCX, RGBA DDS and QOI files, and Apple icons with a PNG or JPEG 2000 entry, match the PNG in every pixel. A cut JPEG 2000 file shows the error message. |
| `EXECUTED` | Window states, spare, option and 30 closes behave as before. |
| `MEASURED` | Peak commit of the decoder alone: 302 MB for 12 megapixels lossy, 322 MB in 256-pixel tiles, 1598 MB for a tiled file of 500 MB. |
| `MEASURED` | First picture, median ms (range) of 7 runs on a quiet PC: table below. |
| `NOT RUN` | JPEG 2000 files from cameras, scanners or cinema, processors with few threads, files that are not in the file cache. |

| 12-megapixel sample | Spare | Cold |
| --- | --- | --- |
| TGA raw, run-length | 84 (82–89), 101 (99–105) | 144 (137–150), 138 (132–147) |
| PPM | 82 (80–84) | 142 (130–164) |
| PCX | 121 (117–125) | 141 (136–145) |
| QOI | 101 (98–104) | 136 (130–141) |
| DDS RGBA, BC1, BC7 | 87 (84–93), 87 (85–90), 114 (112–117) | 143 (134–147), 144 (134–151), 152 (147–157) |
| JPEG 2000 lossless, lossy | 446 (436–495), 396 (388–405) | 465 (456–467), 414 (406–442) |
| JPEG 2000 lossy, 256-pixel tiles | 303 (293–314) | 330 (312–346) |

## Evidence, 2026-12-25, more formats

One 2560x1440 screen at 100% scaling, compiler XAX `8c1773c3` (release 0061), final executable unless marked *.

| Status | Result |
| --- | --- |
| `EXECUTED` | All six check programs exit 0. All 21 broken variants of the new decoders make the new checks fail. |
| `EXECUTED` | 85 made-up TGA, PNM, PCX, DDS and Apple icon files match a reference decoder in every pixel, the PNG inside one more is passed on unchanged. 31,200 damaged files * give no crash. |
| `EXECUTED` | On screen a 12-megapixel TGA (raw and run-length), PPM, PCX and RGBA DDS match the PNG of the same picture in every pixel. BC1 is lossy; its difference was not judged beyond the average, 2.8 of 255. |
| `EXECUTED` | Of 12 raw files, 8 show their large JPEG. The D40 one matches that JPEG shown by itself in its centre colour, and turned by 90 degrees when its orientation tag says so. |
| `EXECUTED` | Window states, spare, option and 30 closes behave as before. |
| `MEASURED` | First picture, median ms (range), on a quiet PC: table below. |
| `NOT RUN` | Apple icons on screen, other raw cameras, files that are not in the file cache. |

| Sample | Spare | Cold |
| --- | --- | --- |
| TGA raw, run-length | 106 (101–107), 115 (111–117) | 144 (135–146), 137 (132–144) |
| PPM | 101 (100–105) | 132 (129–139) |
| PCX | 124 (124–125) | 141 (135–146) |
| DDS RGBA, BC1, BC7 | 103 (101–105), 118 (115–119), 220 (217–220) | 139 (132–142), 136 (134–150), 221 (214–224) |
| NEF 6 MP *, 24 MP * | 83 (83–85), 94 (92–95) | 138 (131–143), 133 (127–137) |
| CR2 *, CR3 * | 127 (124–129), 103 (100–106) | 140 (131–140), 134 (132–135) |
| PEF *, DNG * | 116 (112–119), 116 (114–118) | 132 (132–138), 133 (132–136) |
| RAF *, ORF * | 97 (96–100), 95 (94–95) | 139 (134–139), 133 (127–138) |
