# Native photo-processing graph

[`photo-core-checks.xax`](../graph/photo-core-checks.xax) is the canonical store. The transaction chain starts from XAX's small `pe-icon-none.xax` fixture, recorded in the [toolchain pin](../xax-toolchain.json). The final transaction replaces the fixture entry. The function names below are aliases in the [color](../transactions/color.batch) and [geometry](../transactions/geometry.batch) workspace transactions. Use persistent CIDs to identify functions across graph revisions. The editor's `F` handles are valid only at the root that supplied them.

| Function | Function CID |
| --- | --- |
| `grayscale` | `7cd9ebebe84e4c0205a388b03802c6fab8825998ef1c2f2acf0b3cf20eccd91b` |
| `sepia` | `10ab048c0a615bafec3647b52d8e1cf00caea8da825a53aa095c728f78bba8a7` |
| `adjust_brightness_contrast` | `669e05d2e93d20065c18bae21b5c2f55d872b505cb231021fb29c7cd4733e3ca` |
| `decoded_bytes_rgba8` | `cb7844cb68a20bdb7f97f2a3cde8fe083cfdf4cebacc92f9a75781fb634f41ea` |
| `exif_source_coordinate` | `cfc31d5152a930539852a74d39ec11e264a7a782b944c6d4ed452218bf2492df` |
| `crop_fits` | `67d3011c74e31a616748ffce6802b412d853883d26f3011406555de867d679bd` |

## Pixel operations

The pixel argument and result are `bits32`. From the low byte to the high byte the channels are R, G, B and A. Pass straight-alpha SDR values. The transforms preserve the alpha byte.

- `grayscale(pixel)` writes `floor((77R + 150G + 29B) / 256)` to each color channel.
- `sepia(pixel)` applies the integer matrix with rows `(393, 769, 189)`, `(349, 686, 168)` and `(272, 534, 131)`. Each row's sum is divided by 1000, rounded down, and clamped to 255.
- `adjust_brightness_contrast(pixel, factor, bias)` applies `clamp(floor((channel − 128) × factor / 256) + 128 + bias − 255, 0, 255)` to RGB. `factor` ranges from 0 to 512 and uses unsigned Q8.8. `bias` ranges from 0 to 510 and encodes a brightness offset of −255 to 255. The neutral pair is `(256, 255)`. The kernel returns its input unchanged if either parameter exceeds its range.

## Image geometry

Packed pairs are `bits64`, with the first value in the low 32 bits and the second in the high 32 bits. Dimensions must be in `1…2,147,483,647`. Coordinates are zero-based.

- `decoded_bytes_rgba8(width, height, limit)` returns the tight `width × height × 4` allocation size, or zero on invalid dimensions or when the size exceeds `limit`. The dimension bound makes the product fit in 64 bits. An adapter using WIC must separately constrain the stride and buffer size to the API's limits and pass its own allocation budget.
- `exif_source_coordinate(orientation, width, height, outputXY)` maps an oriented output point to its source image. Orientations 5 through 8 swap the axes. Invalid orientations, dimensions or coordinates return `0xffffffffffffffff`. The caller owns the policy for absent metadata, normally orientation 1.
- `crop_fits(imageSize, originXY, cropSize)` returns a `bits1` indicating whether the nonempty crop lies entirely within the image. Origin plus crop size is calculated in 64 bits.

## Embedded test entry

The [test transaction](../tests/core-checks.batch) replaces the upstream fixture's entry with a test driver. It checks channel order, alpha, neutral adjustments, clipping, sepia, rounding, invalid controls, exact byte budgets, maximum dimensions, all EXIF transforms, and crop edges. The cases are authored and semantically verified. They are `NOT RUN` at runtime.

The eventual process exit code is a bitmask. Zero indicates all 45 cases passed. Bits `1`, `2`, `4` and `8` identify failures in color, decoded size, EXIF mapping and crop bounds, respectively. The test entry uses the upstream fixture's `ExitProcess` contract. The pixel and geometry kernels have no platform effects.
