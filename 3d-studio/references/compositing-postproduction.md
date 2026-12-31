# Compositing, Colour Pipeline, and Post-Production

## Purpose
Combine render elements into a polished final image while preserving physical plausibility and visual intent.

## Colour pipeline
Use a consistent scene-linear workflow where supported. Define working space, display transform, output colour space, bit depth, and delivery format. Apply exposure and white balance before creative grading. Avoid double tone mapping or applying gamma twice.

## Render passes / AOVs
Use separate passes when they provide real control:
- Beauty / combined.
- Diffuse, specular, transmission, emission.
- Direct and indirect lighting.
- Shadow and AO.
- Depth/Z.
- Normal and position.
- Motion vectors.
- Cryptomatte/object masks.
- Volume and utility passes.

Do not generate unnecessary passes that complicate the workflow without benefit.

## Compositing operations
Use restrained exposure, contrast, curves, colour balance, masks, glows, defocus, atmospheric depth, lens effects, and local corrections. Keep effects tied to scene depth and light sources where possible.

## Depth and motion effects
Use depth of field and fog with correct depth interpretation. Motion blur should match shutter/exposure and motion vectors. Check for edge artefacts, alpha fringes, and disocclusion errors.

## Finishing
- Bloom/glare: threshold bright sources; protect highlight detail.
- Grain: subtle, consistent, and appropriate to output.
- Vignette: only when composition benefits.
- Chromatic aberration: restrained and lens-motivated.
- Sharpening: avoid halos and noise amplification.
- Denoising: inspect texture and fine edges for smearing.
- Upscaling: preserve detail and avoid temporal instability.

## Alpha and transparency
Check premultiplication, straight versus premultiplied alpha, edge contamination, sorting, and colour-space handling.

## Delivery
Verify dimensions, frame rate, frame range, codec, bitrate, bit depth, colour profile, audio sync, and alpha requirements. Provide a high-quality master and a practical preview when appropriate.

## Common failures
- Overprocessed images.
- Clipped highlights and crushed shadows.
- Double tone mapping.
- Denoising that removes texture.
- Incorrect alpha edges.
- Inconsistent grading between shots.
