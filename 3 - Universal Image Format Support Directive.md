# XPV — Universal Image Format Support Directive

Read `../Shared/01 - Family Architecture and Development Contract.md` and `../Shared/02 - Performance and Evidence Contract.md` together with this prompt. The shared contracts are mandatory; project-specific requirements add constraints, not exceptions. If a conflict remains, use the stricter compatible requirement and escalate incompatible requirements to the owner.

## Primary objective

Develop XPV into an ultra-fast, lightweight, universal image viewer for Windows, implemented entirely in XAX.

Broad image format support must never compromise the application's native architecture, startup performance, memory footprint, image correctness or responsiveness.

## Mandatory language requirements

- All production application logic and internally implemented codecs must be authored in XAX.
- No C#, .NET, C++, Rust or foreign-language application fallbacks.
- No managed runtime, JIT compilation or garbage collection.
- Official operating-system APIs may be accessed through verified XAX ABI bindings.
- Third-party production codec dependencies require explicit project-owner approval.
- Missing XAX capabilities must be resolved upstream or reported as blockers.

## Target file extensions

### Mainstream formats

.jpg .jpeg .jpe .jfif .jif .jfi .png .apng .bmp .dib .rle .gif .webp .tif .tiff .btf .tf8 .bigtiff .heic .heics .heif .heifs .hif .avif .avifs .jxl .svg .svgz .qoi .ico .icon .cur .ani .icns

### Advanced compression formats

.jp2 .j2k .j2c .jpc .jpf .jpx .jpm .jph .jhc .jxr .hdp .wdp .jls .jng .mng .bpg .flif .avci .avcs .fpx .pcd .wbmp .wbm .djvu .djv .iw44 .wsq .jxs

### Camera RAW formats

.3fr .ari .arw .bay .bmq .cap .cr2 .cr3 .crw .cs1 .dc2 .dcr .dcs .dng .drf .eip .erf .fff .gpr .ia .iiq .k25 .kc2 .kdc .mdc .mef .mos .mrw .nef .nrw .orf .ori .pef .ptx .pxn .qtk .raf .raw .rdc .rw1 .rw2 .rwl .rwz .sr2 .srf .srw .sti .x3f

### HDR and professional raster formats

.exr .hdr .rgbe .xyze .pfm .dpx .cin .pxr .pixar

### Layered and vector graphics

.psd .psb .ai .xcf .kra .pdn .psp .pspimage .cpt .cdr .cmx .afphoto .afdesign .afpub .clip .lip .ora .procreate .awd .skba .sai .sai2 .mdp .b3d .pdf .eps .epsf .epsi .ps .emf .emz .wmf .wmz .cgm .hpgl .hgl .plt

### Legacy image formats

.tga .targa .vda .icb .vst .pcx .dcx .pbm .pgm .ppm .pnm .pam .sgi .rgb .rgba .bw .ras .sun .rast .iff .ilbm .lbm .xbm .xpm .xwd .pict .pct .pic .qtif .qti .mac .pntg .img .ximg .miff .mif .cut .pix .urt .sfw .pwp .wbc .wbz .wb1 .art .aai .avs .mtv .rla .rlb .sct .ct .ei .eidi .mbm .sff .g3 .g4 .fax .cal .cals .mil .cam .fli .flc .sif

### GPU textures

.dds .ktx .ktx2 .basis .astc .pvr .pkm .tim .tm2 .blp .vtf .wal .lmp .wad .tpl .bti .bntx .utx .txd

### Scientific and specialist formats

.dcm .dicom .dic .ima .acr .fits .fit .fts .xisf .gtif .ecw .sid .vic .vicar .qub .lbl .bil .bip .bsq .ntf .nitf .nsf .nii .nii.gz .mha .mhd .nrrd .nhdr .ics .ids .lif .czi .oib .oif .vsi .nd2 .ome.tif .ome.tiff .svs .ndpi .mrxs .scn .mrc .dm3 .dm4

### Raw pixel formats

.raw .rgb .rgba .bgra .bgr .gray .grey .gry .yuv .uyvy .yuy2 .nv12 .i420 .yv12 .cmyk .cmyka .bayer .alpha .bin

## Codec architecture

Implement independent, modular XAX codecs using a common verified interface.

Initialize codecs lazily. Do not initialize unused codecs during startup.

Use binary file signatures and validated container structures rather than trusting extensions.

Support format aliases without duplicating decoder implementations.

Provide separate capabilities for:

- Header and metadata inspection.
- Embedded thumbnail extraction.
- Fast preview decoding.
- Full-quality decoding.
- Scaled decoding.
- Region decoding.
- Animation and multi-image sequences.
- HDR and color management.
- Cancellation and resource accounting.

## Compatibility verification

Maintain a machine-readable format capability registry containing:

- Format identifier.
- Supported extensions.
- Binary signatures.
- Supported format versions.
- Supported bit depths.
- Compression variants.
- Animation support.
- Multipage support.
- Metadata support.
- Transparency support.
- HDR support.
- Preview extraction support.
- Full decoding support.
- Known limitations.
- Test fixtures and expected outputs.
- Benchmark results.

Do not claim a format is supported merely because its filename extension is recognized.

For proprietary or undocumented formats, distinguish embedded-preview support from full decoding. Report licensing, specification and technical blockers explicitly.

## Performance requirements

Optimize each codec for minimum latency, bounded memory, SIMD execution, reduced data movement, incremental decoding and native GPU presentation.

Compare codecs against the fastest equivalent established implementations using identical output quality and reproducible workloads.

No periodic idle polling, temporary decoded-pixel files, unnecessary full-frame copies or unbounded allocations.

New codecs must not materially regress startup time or existing format performance.

## Reliability requirements

Treat every image file as untrusted input.

Require checked arithmetic, strict allocation limits, malformed-file testing, fuzz testing, cancellation checkpoints and verified resource ownership.

Validate every codec against independent reference images and established implementations.

## Completion requirements

XPV must remain a complete native XAX application throughout development.

Preserve reproducible semantic graph transactions, verified compiler revisions, correctness fixtures and benchmark evidence.

Prioritize correctness and performance over inflated format-support counts.

## Delivery order and format correctness

Treat the extension inventory as a long-term candidate registry, not an assertion of current support or an exhaustive list of every historical format. Prioritize JPEG, PNG/APNG, BMP, GIF, WebP, TIFF, HEIF/HEIC, AVIF, JPEG XL and QOI. Next cover camera RAW/HDR, vector and layered previews, legacy formats, textures and specialist containers. Ambiguous extensions must be resolved by validated signatures and internal structure, not extension alone. Headerless formats require explicit dimensions, stride, channel order, bit depth and endianness.

Verify all eight EXIF orientations; progressive/baseline/lossless JPEG variants where specified; CMYK/YCCK; animation timing, disposal and compositing; multipage images; 8/10/12/16-bit and floating-point data where defined; alpha and premultiplication; ICC, EXIF, IPTC and XMP metadata; HDR transfer functions, gain maps, color conversion and tone mapping. RAW embedded preview and actual sensor decoding are distinct capabilities. Layered/document/game/scientific formats may expose preview, page, slice or texture extraction only; document the scope. Never execute scripts or external references in SVG/document formats. No clinical diagnostic claims.

Use libjpeg-turbo, libspng/libpng, libdeflate, libwebp, libavif/dav1d, libheif, libjxl, OpenJPEG/OpenJPH, CharLS, libtiff, LibRaw/RawSpeed, OpenEXR, resvg and other appropriate mature implementations as benchmark/correctness references, not automatic production dependencies. Lazy-load optional codec modules; measure core and full codec-pack distributions separately.

References to verify during implementation: https://imagemagick.org/formats/ ; https://www.irfanview.com/main_formats.htm ; https://www.libraw.org/ ; https://jpeg.org/ .
