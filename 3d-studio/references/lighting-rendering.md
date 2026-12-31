# Lighting, Rendering, and Image Formation

## Objective
Create coherent illumination, believable shadows and reflections, atmospheric depth, and a stable final image.

## Lighting design
Begin with the motivation: sun, sky, practical lamps, screens, fire, vehicles, studio softboxes, or architectural fixtures. Establish key direction, fill level, edge/rim separation, and background illumination. Use physically meaningful intensity and falloff where possible.

## Environment lighting
Use HDRI / image-based lighting for realistic environmental illumination and reflection information. Rotate and expose the environment intentionally. An HDRI is not a replacement for motivated local lights. Use a sun/directional light where a clear solar direction is needed.

## Global illumination
Prefer path-traced or high-quality GI where available for offline work. For real-time, choose supported solutions such as Lumen, baked GI, probes, lightmaps, or screen-space methods with awareness of their limitations. Indirect light should respect occlusion, colour bleeding, and scene scale.

## Shadows
Use adequate shadow resolution and filtering. Large light sources create softer shadows; small sources create sharper shadows. Add contact shadows carefully. Avoid detached, excessively dark, noisy, or inconsistent shadows. Check bias/acne and temporal stability.

## Reflections
Choose the best supported method:
- Path-traced/ray-traced reflections for high accuracy.
- Planar reflections for important flat mirrors/water.
- Reflection captures/probes for stable real-time environment reflections.
- SSR as a limited screen-space supplement, not complete scene truth.
- Environment maps for distant or static reflected surroundings.

Tune reflection roughness, Fresnel, IOR, and material properties. Test objects moving outside the camera view; screen-space methods may lose them.

## Ambient occlusion
Use AO to reinforce small-scale contact and creases. Keep it subtle. AO is not a substitute for GI, shadowing, or correct geometry.

## Volumetrics and atmosphere
Use fog density, height fog, volumetric scattering, volumetric clouds, and light shafts only when atmosphere supports the scene. Be mindful of depth, scale, anisotropy, shadowing, and temporal noise. Light beams need participating media; transparent cones are usually a weak substitute.

## Emission and bloom
Emission represents light-emitting surfaces. Bloom is a post-process response around bright pixels. Keep bloom threshold and intensity restrained. If a source should illuminate nearby objects, ensure the renderer provides emissive GI or add a motivated light.

## Rendering quality
For offline rendering, increase samples/adaptive sampling, use denoising carefully, and inspect fine detail for smearing. For animation, use stable sampling and temporal consistency. Set resolution and output colour space intentionally. Use render passes/AOVs where compositing control is valuable.

## Colour management
Use a filmic or scene-referred workflow such as ACES/AgX where supported. Set exposure and white balance before creative grading. Preserve highlight roll-off and shadow detail. Avoid clipping, crushed blacks, and over-saturated emissive colours.

## Caustics and transmission
Use caustics for focused light through/around glass or water when visible and worthwhile. Use physically plausible refraction, absorption, thickness, and IOR for transparent objects.

## Common failures
- Lighting every surface evenly.
- HDRI-only lighting with no compositional control.
- Excessive AO or bloom.
- Reflection methods that omit off-screen objects.
- Fog that washes out the entire scene.
- Inconsistent colour management.
- Flickering shadows, GI, or volumetrics.

## Review checklist
Check light motivation, exposure, contact, shadow softness, indirect bounce, reflections, volumetrics, colour transform, noise, and frame-to-frame stability.
## Additional lighting and rendering techniques
- **Light linking:** selectively control which lights affect which objects when supported.
- **AOV/light groups:** isolate lighting contributions for compositing.
- **IES profiles:** reproduce measured fixture distributions for architectural and product lighting.
- **Gobo/cookie projection:** create patterned light from windows, foliage, blinds, and practical fixtures.
- **Area-light shaping:** control source size, shape, and orientation for soft reflections and shadows.
- **Shadow catcher:** integrate CG subjects into photographed plates.
- **Deep shadows/deep compositing:** retain volumetric depth information in advanced compositing pipelines.
- **Multiple importance sampling:** improve sampling efficiency for complex light transport where renderer exposes it.
- **Denoising guides:** use albedo/normal guides where supported and inspect for detail loss.
- **Adaptive sampling:** allocate samples to noisy regions rather than uniformly oversampling.
- **Temporal accumulation:** improve real-time image quality, while monitoring ghosting and history rejection.
- **Radiance probes / irradiance volumes:** approximate indirect lighting for moving real-time scenes.
- **Screen-space GI:** useful but limited by screen visibility and temporal stability.
- **Distance fields:** support AO, soft shadows, and tracing in some real-time engines.
- **Virtual texturing:** stream large texture sets where supported.
- **Foveated rendering:** allocate detail by gaze/region on supported XR systems.

## Camera exposure
Treat exposure as part of the image pipeline. Use shutter, aperture, and ISO concepts where the engine models them. Maintain plausible exposure between shots and avoid compensating for poor light placement with extreme exposure.
