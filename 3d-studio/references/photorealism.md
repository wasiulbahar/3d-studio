# Photorealism and Look Development

## Objective
Create materials and surfaces that respond plausibly to light and match the scale, age, condition, and physical identity of their real-world counterparts.

## PBR foundations
Use a consistent physically based workflow. In a metallic-roughness workflow, define:
- Base colour / albedo: intrinsic diffuse colour, not baked lighting.
- Metallic: conductor versus dielectric behaviour; most materials are either near 0 or near 1, with limited exceptions.
- Roughness: microfacet spread; use texture variation rather than a single uniform value.
- Normal: tangent/object-space detail according to the renderer's expected convention.
- Height/displacement: actual or shader-based relief.
- AO: restrained contact/occlusion contribution, not a substitute for real GI.
- Emission: physically plausible bright surfaces, with bloom handled separately.
- Transmission/IOR: glass, liquids, and translucent materials.
- Clearcoat: coated paint, lacquer, polished finishes.
- Subsurface: skin, wax, foliage, milk, marble, and other participating materials.

Do not confuse metalness with reflectivity. Dielectrics also reflect light; their reflection is generally governed by Fresnel and index of refraction.

## Texture strategy
Use a layered approach:
1. Macro variation: broad colour, wear, dirt, weathering, and age.
2. Meso detail: scratches, pores, grain, dents, seams, and stains.
3. Micro detail: fine roughness and normal variation.

Use appropriate texture scale. A scratch should not be the size of a road marking; wood grain should follow plausible grain direction; concrete pores should be subtle at typical camera distances.

## Procedural methods
Use Perlin/Simplex, Voronoi/cellular, fBM, domain warping, gradients, curvature masks, object-space coordinates, triplanar projection, and layered noise where appropriate.
- Break repetition with rotated/scaled layers and controlled random seeds.
- Use masks for dirt accumulation, edge wear, water exposure, and material transitions.
- Avoid uncorrelated noise that looks like visual static.
- Use object/world/triplanar mapping where UVs are impractical, but inspect seams and stretching.

## Material-specific guidance
- **Metal:** correct metallic response, environment reflections, anisotropy for brushed surfaces, fine scratches, edge wear, oxidation only where plausible.
- **Painted metal:** dielectric paint layer over metal, clearcoat where appropriate, orange peel or fine imperfections at restrained scale.
- **Concrete/stone:** broad tonal variation, pores, chips, stains, roughness variation, subtle displacement.
- **Wood:** grain direction, end grain, knots, layered finish, wear at contact edges.
- **Glass:** IOR, Fresnel, thickness, absorption/tint, refraction and reflection; avoid simply lowering opacity.
- **Water:** Fresnel, reflection/refraction, surface normal movement, depth tint, absorption, ripples, foam where relevant.
- **Plastic:** dielectric response, controlled roughness, mould seams and subtle surface wear.
- **Skin:** SSS radius/colour tuned to scale, multi-layer roughness, subtle colour variation, realistic specular response.
- **Fabric:** weave-scale normal/roughness, anisotropy where useful, seams and folds; pair with cloth simulation when moving.
- **Wet surfaces:** use a water-film layer or mixed wet/dry masks; wetness generally lowers roughness and darkens some surfaces, but do not make every surface a perfect mirror.

## Realism details
Add bevels to catch highlights. Real objects rarely have infinitely sharp edges. Use edge wear only where handling, friction, weather, or impact would cause it. Include seams, fasteners, gaskets, panel gaps, thickness, dirt traps, and manufacturing logic when visible.

## Calibration
Compare against real photographic references under similar lighting. Check neutral grey, white, black, and known material response. Ensure the material looks plausible in more than one lighting setup. Avoid compensating for bad lighting by overdriving albedo or emission.

## Common failures
- Uniform roughness and pristine surfaces.
- Excessive AO creating dirty outlines.
- Over-scaled bump/noise.
- Metalness used as a generic gloss slider.
- Glass with no thickness or refraction.
- Wet surfaces uniformly mirror-like.
- Procedural noise with no relationship to material structure.
- Texture detail that swims or flickers during motion.

## Review checklist
Confirm scale, mapping, texture resolution, seams, normal orientation, roughness range, plausible Fresnel, contact wear, and temporal stability.
## Additional advanced material techniques
- **Anisotropy:** directional highlights for brushed metal, hair, satin, and machined surfaces.
- **Sheen:** soft grazing-angle response for fabrics and fibres.
- **Thin-film interference:** iridescence for soap bubbles, oil films, coated glass, and special finishes.
- **Dispersion:** wavelength-dependent refraction for selected optical materials; use sparingly.
- **Absorption and Beer–Lambert attenuation:** colour transmission through glass and liquids according to thickness.
- **Layered materials:** paint, clearcoat, dust, moisture, decals, and wear masks.
- **Triplanar projection:** seamless projection on complex geometry, with attention to blending and scale.
- **Curvature and position masks:** drive edge wear, dirt, and material transitions.
- **Microfacet BRDF:** understand GGX or the renderer's equivalent rather than inventing arbitrary glossy shading.
- **Shear/anisotropic tangent control:** align directional highlights with real manufacturing or fibre direction.

## Surface realism extensions
Use decals for labels, stains, leaks, scratches, tyre marks, and local wear. Use displacement only when the silhouette or parallax justifies its cost. Use parallax occlusion for mid-distance relief when actual geometry is unnecessary. Consider spectral or thin-film effects only when visible in the intended shot.
