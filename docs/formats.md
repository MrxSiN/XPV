# Formats

[Overview](../README.md) · [Guide](guide.md) · [Benchmarks](benchmarks.md)

XPV opens JPEG, PNG, BMP, GIF, TIFF, WebP, ICO, CUR, QOI, TGA, PCX, PNM, ICNS, DDS, JPEG 2000, PSD, HDR, OpenEXR, PFM, SGI, Sun raster, Amiga IFF, WBMP, XBM and JPEG XL files, camera raw files that hold a large JPEG, HEIC, and AVIF and other camera raw files when Windows has the codec. A photo that is slow to decode shows an "Opening" window that can be closed at any time. Photos are converted from their colour profile (sRGB, Adobe RGB, Display P3 and others) to that of the screen they are on, and HDR photos are fitted to its brightness. There is no HDR output. [Colour in detail](xpv.md#colour)

## Support and speed

| Format | Opens | Within 100 ms with the spare | Within 150 ms without | Notes |
| --- | --- | --- | --- | --- |
| JPEG | ✓ | ✓ baseline 76 ms, ✓ progressive 35 ms | ✓ baseline 140 ms, ✓ progressive 148 ms |  |
| PNG | ✓ | ✗ 102 ms | ✗ 164 ms | APNG plays |
| BMP | ✓ | ✓ 72 ms | ✓ 140 ms |  |
| GIF | ✓ | ✓ 75 ms | ✓ 140 ms | Plays |
| TIFF | ✓ | ✓ uncompressed 57 ms, ✓ LZW 88 ms, ✓ Deflate 80 ms, ✓ BigTIFF 88 ms | ✓ uncompressed 140 ms, ✓ LZW 144 ms, ✓ Deflate 147 ms, ✗ BigTIFF 152 ms | First page only. BigTIFF opens |
| WebP | ✓ | ✓ lossy 94 ms, ✗ lossless 251 ms | ✓ lossy 146 ms, ✗ lossless 250 ms | Plays. Windows' codec opens animated and turned files |
| ICO, CUR | ✓ | ✓ ICO 29 ms, ✓ CUR 31 ms | ✓ ICO 121 ms, ✓ CUR 121 ms | Largest image |
| QOI | ✓ | ✗ 102 ms | ✓ 140 ms |  |
| TGA | ✓ | ✓ raw 62 ms, ✓ run-length 74 ms | ✓ raw 145 ms, ✓ run-length 134 ms |  |
| PCX | ✓ | ✓ 78 ms | ✓ 146 ms |  |
| PNM, PAM | ✓ | ✓ 64 ms | ✓ 140 ms |  |
| PSD, PSB | partly | ✓ raw 90 ms, ✓ run-length 92 ms | ✓ raw 146 ms, ✓ run-length 139 ms | The merged picture; no Lab, 32-bit or zip-compressed files |
| Radiance HDR | partly | ✓ 92 ms | ✓ 141 ms | Bright parts are fitted to the screen |
| OpenEXR | partly | ✓ ZIP 97 ms, ✓ PIZ 96 ms | ✗ ZIP 158 ms, ✗ PIZ 152 ms | Not DWAA, DWAB, HTJ2K or Zstandard. Float and transparent files are cut off at white |
| PFM | ✓ | ✓ 94 ms | ✗ 158 ms | Bright parts are fitted to the screen |
| SGI | ✓ | ✓ 93 ms | ✓ 138 ms |  |
| Sun raster | ✓ | ✓ 85 ms | ✓ 138 ms |  |
| Amiga IFF | ✓ | ✓ 83 ms | ✓ 144 ms |  |
| WBMP | ✓ | ✓ 79 ms | ✗ 158 ms | Black and white |
| XBM | ✓ | ✓ 78 ms | ✓ 146 ms | Black and white |
| ICNS | partly | ✓ 48 ms | ✓ 127 ms | Largest PNG, JPEG 2000 or run-length entry |
| DDS | partly | ✓ RGBA 63 ms, ✓ BC1 59 ms, ✓ BC7 71 ms | ✓ RGBA 146 ms, ✓ BC1 140 ms, ✗ BC7 152 ms | No BC6H, signed or floating-point formats |
| AVIF | partly | ✗ 180 ms | ✗ 202 ms | Needs Windows' AV1 codec. No transparency |
| HEIC | partly | ✓ 87 ms | ✓ 145 ms | 10-bit and unusual files need Windows' HEVC codec and take 0.4 to 1.2 s |
| Camera raw with a large JPEG inside | ✓ | ✓ NEF 83 and 94 ms, ✓ RAF 97 ms, ✓ ORF 95 ms, ✗ CR3 103 ms, ✗ PEF and DNG 116 ms, ✗ CR2 127 ms | ✓ 132 to 140 ms | Shows the camera's own JPEG |
| Other camera raw | partly | ✗ 578 ms | ✗ 589 ms | Needs Windows' raw codec. The first ARW and RW2 samples and one RAF are of this kind. A Leica M8 and a DJI DNG show only a small picture |
| JPEG 2000 | partly | ✗ lossless 207 ms, ✗ lossy 200 ms, ✗ lossy in tiles 156 ms | ✗ lossless 292 ms, ✗ lossy 231 ms, ✗ lossy in tiles 213 ms | No high-throughput (HTJ2K) files, regions of interest or more than 4 components |
| JPEG XL | partly | ✗ lossless 728 ms, ✗ lossy 189 ms | ✗ lossless 880 ms, ✗ lossy 218 ms | No patches, splines, noise, layers, upsampling, CMYK or floating point |

The times run from launch to the picture on screen, medians of 3 to 9 on one PC, started through File Explorer; camera raw was measured earlier, another way. All rows but the icons, HEIC and camera raw use the same noisy 12-megapixel picture, which is harder than most photos. A larger photo takes longer, and times differ by several ms from run to run. [All details and limits](../formats.json)
