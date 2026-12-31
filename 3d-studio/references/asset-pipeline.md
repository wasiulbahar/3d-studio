# Asset Pipeline, Formats, and Project Organisation

## Purpose
Manage models, textures, HDRIs, fonts, audio, caches, simulations, and exports reliably.

## Asset discovery
Inspect existing project assets before sourcing or creating replacements. Identify missing, duplicated, unused, oversized, or incompatible assets.

## Common formats
Choose based on required features:
- glTF/GLB: common real-time delivery with PBR materials, hierarchy, animation.
- FBX: common interchange for rigs and animation, with compatibility checks.
- USD/USDZ: scene interchange and layered workflows where supported.
- OBJ: basic geometry; limited material/animation capability.
- Alembic: cached geometry/animation.
- EXR: high-dynamic-range render and compositing.
- PNG/TIFF/JPEG: texture and image outputs according to alpha/bit-depth needs.
- WAV/AIFF: uncompressed audio interchange.

Do not assume all formats preserve all material, rig, or simulation features.

## Texture and colour management
Track texture resolution, bit depth, colour space, channel packing, normal convention, tiling, and compression. Colour textures are typically sRGB; data maps such as roughness, metallic, AO, and normals should be treated as linear data.

## Asset optimisation
Use appropriate compression, mipmaps, texture atlases, mesh compression, LODs, instancing, and streaming. Preserve hero asset quality. Avoid over-compressing normal maps or masks.

## Naming and folders
Use predictable names and separate source assets, working files, caches, renders, exports, and documentation. Avoid ambiguous names such as final_final2.

## Licensing and provenance
Use assets with suitable permissions. Track source, author, licence, attribution requirements, and modifications. Do not imply an asset is free to use without checking its licence. Do not bypass access controls or remove attribution.

## Import/export validation
After transfer, verify scale, axes, transforms, normals, UVs, materials, animation, skeleton mapping, texture paths, and colour management. Check for missing dependencies and unsupported features.
