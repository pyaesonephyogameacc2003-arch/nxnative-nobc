# BOTW full ASTC 4x4 conversion foundation

## Status

Planning and validation only. This document does not claim that the runtime supports full ASTC coverage. The existing no-BC path still transcodes BC1/BC2/BC3 to ASTC 4x4 and expands BC4/BC5/BC6H/BC7 to uncompressed formats; 3D textures remain outside the ASTC path.

Do not change the production texture-format dispatch or advertise "Pure ASTC" until every required format has passed the gates below.

## Existing implementation facts

- `nvn_bc2astc.c` accepts NVN formats `0x41..0x48` only (BC1/2/3, including sRGB).
- `nvn_bcdec.c` decodes BC4/5 to R8/RG8, BC7 to RGBA8, and BC6H to RGBA16Float.
- `nvn_bcdec.h` explicitly identifies BC6H/BC7 and 3D textures as CPU decode paths on devices without BC support.
- `bc2astc_msl.h` and `t_bc2astc_gpu.m` validate the existing BC1/2/3 GPU transcoder against the C reference.
- `t_bc2astc.c` validates the existing BC1/2/3 output using astcenc as an ASTC decoder. It is not an ASTC encoder integration.

## Proposed conversion architecture

Use a pinned, licensed ASTC encoder as an offline build/asset-preparation dependency, not as a per-frame or per-texture runtime CPU encoder. Evaluate ARM's astcenc first and pin an exact release/commit plus license and build flags before integrating it.

The offline converter must consume the exact deswizzled texture payload and NVN format metadata, then emit ASTC 4x4 blocks plus a manifest containing source format, dimensions, mip/layer/face count, colour space, ASTC profile, block dimensions, byte offsets, and a content hash. Runtime loading must reject mismatched or incomplete manifests and retain the current decode fallback until all validation gates pass.

### Format mapping

| NVN format | Source interpretation | ASTC target candidate | Required checks |
|---|---|---|---|
| BC4 UNORM / SNORM (0x49/0x4a) | One channel | ASTC 4x4 LDR, R replicated or channel-swizzled per shader expectations | Preserve signedness, swizzle, alpha/data semantics |
| BC5 UNORM / SNORM (0x4b/0x4c) | Two channels | ASTC 4x4 LDR, RG mapping | Preserve signedness and shader channel interpretation; test normal maps |
| BC6H S / U (0x4f/0x50) | HDR RGB | ASTC 4x4 HDR profile | Preserve HDR range, signed/unsigned interpretation, half-float reference error |
| BC7 / BC7 sRGB (0x4d/0x4e) | LDR RGBA | ASTC 4x4 LDR / sRGB | Preserve alpha modes, transfer function and edge blocks |
| 3D textures | Volume data | Separate investigation | Verify Metal/iOS ASTC 3D support and actual texture dimensions before choosing a format |

Do not assume a 2D ASTC 4x4 encoder can represent 3D texture storage. If the device/API cannot sample ASTC 3D for the required deployment target, those textures need a separately documented fallback or the "Pure ASTC" target must explicitly exclude them.

## Required validation gates

1. **Format corpus:** capture representative real BOTW textures for every BC format, including signed/unsigned, sRGB, alpha edge cases, normal maps, HDR extremes, all mip levels and array/cube/3D cases.
2. **Reference correctness:** decode source BC with the existing bcdec path; decode generated ASTC with astcenc; compare channel-aware error, PSNR/SSIM and alpha/HDR-specific metrics. Establish per-class thresholds before accepting output.
3. **Round-trip and integrity:** verify dimensions, mip/layer counts, block counts, row pitches, offsets, hashes and partial edge blocks.
4. **Runtime integration:** only after offline tests pass, add a manifest-gated loader path. Keep existing BC decode as fallback and add telemetry identifying any texture that falls back.
5. **Device validation:** build and run on iPhone 15 A16; verify Metal format availability, upload correctness, representative scenes, frame stability, memory footprint and no visual corruption.
6. **Game coverage:** scan the complete BOTW texture inventory. The build must fail the "full ASTC" check if any supported 2D BC texture or required volume texture is unconverted or silently falls back.
7. **Packaging:** measure peak disk use before the BOTW build. Splitting the final RomFS into five archives is a post-build packaging step and does not reduce peak extraction/build disk use.

## Safety rules for implementation

- Never reinterpret decoded RGBA bytes as ASTC blocks or synthesize placeholder blocks for real textures.
- Never route BC6H HDR data into an LDR ASTC profile.
- Never remove the current fallback until the full corpus and device tests pass.
- Keep this work on the feature branch; do not modify the `no-bc` baseline directly.
- Keep `prod.keys` out of the repository and logs. Use a GitHub Actions secret only.
