# WIC decoder contracts

The [canonical XAX graph](../graph/photo-wic-checks.xax) contains the WIC implementation and native test entry. The implementation is authored in the [WIC transaction](../transactions/wic.batch). The foreign declarations use Win64 imports and COM slots from Windows SDK 10.0.26100 `wincodec.h`.

The [file and worker-client graph](../graph/photo-wic-file-checks.xax) extends this baseline with metadata and path acquisition. In that graph `wic_decode_stream_rgba8` has CID `1b838ac5bad5b90e030711ef6c8b4472dc8ff22bc6ec848b97c1731288456e86` and `wic_decode_path_rgba8` has CID `8173016df310ccf139a6530a22792cf095a2f9a8e3cc1427c6934b0558abc0e9`.

| Function | Function CID |
| --- | --- |
| `wic_decode_stream_rgba8` | `3fbdf39861c5e285ca86ed2fed63328be400841b2329d0ed1af5f1124ca4e4f4` |
| `wic_copy_rgba8_tile` | `e4b3ea192ab208433d3da5a5329679991219fc8fc64c3e571d847135734524fc` |
| `wic_close_rgba8` | `f7b443a576f9b74919fcebdd9daa197a0abbae6105df54f07bcdb82fe00f1e73` |

The caller initializes COM on the calling thread, passes the initialized mutable 4096-byte view as a pointer, owner token and memory effect, and receives that view back with the HRESULT. Keep COM calls on that apartment. The view must be exclusively available for the call. The caller obtains the stream from the file or activation layer and owns its reference. Decode expects a seekable `IStream` positioned at the start of the image.

## Decode

`wic_decode_stream_rgba8(stream, frameIndex, byteBudget, resultView)` opens the platform-selected decoder, retrieves the zero-based frame, and checks its dimensions and decoded size. It converts the frame to straight RGBA8 and creates an `IWICBitmap` with `WICBitmapCacheOnLoad`. The bitmap has its own pixel storage when the call returns. The decoder releases the converted source, frame, decoder and factory in reverse order. [Microsoft bitmap cache modes](https://learn.microsoft.com/en-us/windows/win32/api/wincodec/nf-wincodec-iwicimagingfactory-createbitmapfromsource)

| Offset | Type | Output |
| --- | --- | --- |
| 0 | `bits64` | One owned `IWICBitmap` interface reference |
| 8 | `bits32` | Width in pixels |
| 12 | `bits32` | Height in pixels |
| 16 | `bits32` | Tight RGBA stride in bytes |
| 20 | `bits32` | Tight RGBA length in bytes |

All fields are little-endian. Bytes outside the public result fields are scratch space. Initialize the handle field to zero for a new result. On a failed decode into an empty result, the public fields are zero. A result that already owns a bitmap returns `E_INVALIDARG` and preserves its contents. The function propagates failed HRESULTs, rejects null streams or a zero budget with `E_INVALIDARG`, and uses `WINCODEC_ERR_IMAGESIZEOUTOFRANGE` for invalid dimensions or a decoded size above the caller's budget or the 32-bit WIC transfer limit. Optional formats depend on installed WIC codecs.

The byte budget limits the tight decoded RGBA payload. Codec-internal metadata, conversion temporaries and allocator overhead sit outside that value. The [background worker](background-decoding.md) moves decode and serialization off the UI thread. ICC profile conversion, HDR, animation timing and cancellation remain to be integrated.

## File streams and metadata

`wic_decode_path_rgba8(frameIndex, byteBudget, resultView)` accepts a UTF-16LE path from byte 256, with at most 1919 code units plus the terminator. It scans the bounded view before opening an existing read-only stream with write sharing denied, then releases that stream after decode. The activation layer supplies the selected path and path policy. [SHCreateStreamOnFileEx](https://learn.microsoft.com/en-us/windows/win32/api/shlwapi/nf-shlwapi-shcreatestreamonfileex)

Both decoder functions in the extended graph publish EXIF orientation at offset 24, frame count at 28 and the WIC container GUID at 32–47. The WIC decoder supplies the frame count and container. A frame query reader checks JPEG and TIFF orientation queries for `VT_UI2` values from 1 through 8, clears each `PROPVARIANT`, and releases the reader. Missing or unsupported orientation metadata defaults to 1. Pixels remain in source orientation. Apply the recorded orientation using `exif_source_coordinate` when displaying the image. Read metadata while the descriptor owns its bitmap. [Microsoft WIC metadata queries](https://learn.microsoft.com/en-us/windows/desktop/wic/-wic-native-image-format-metadata-queries)

## Read pixels and close

`wic_copy_rgba8_tile(bitmap, originXY, extentWH, tileView)` borrows a bitmap returned by the decoder. Pass a separate initialized writable view. Packed pairs hold the first value in the low 32 bits. The function checks the rectangle against the bitmap dimensions and the 4080-byte output capacity, builds the SDK `WICRect` in bytes 0–15, and copies tightly packed RGBA pixels starting at byte 16. A failed call leaves pixel contents unspecified. The caller can cover a large bitmap by choosing successive nonempty rectangles that fit this capacity. [Microsoft CopyPixels contract](https://learn.microsoft.com/en-us/windows/win32/api/wincodec/nf-wincodec-iwicbitmapsource-copypixels)

`wic_close_rgba8(resultView)` clears the first 24 bytes and releases its owned bitmap. A second call on the cleared view succeeds. Copying the descriptor duplicates the pointer value without acquiring a new COM reference. Treat the descriptor as the single owner and keep it live for the duration of each tile read.

## Verification

Run [`verify.ps1`](../verify.ps1) to replay and verify the native graph without compiling. The WIC test entry preserves the four existing core test groups and sets exit bit `16` on a WIC test failure. It uses an 83-byte PNG embedded into a memory stream, checks invalid and successful decode paths, releases the stream before reading tile pixels, verifies both rows byte for byte, and closes the owned bitmap twice. [PNG fixture](../tests/fixtures/rgba-2x2.png) · [Test transaction](../tests/wic-checks.batch)

The WIC and WIC-file check executables built with XAX seed 0059 and exited 0 on Windows 11 Pro x64 build 26300. The file checks exercise path acquisition, frame index validation, TIFF orientation and PNG orientation fallback. [Runtime log](../out/photosx-tests/native-com/runtime.log) · [File test transaction](../tests/wic-file-checks.batch)
