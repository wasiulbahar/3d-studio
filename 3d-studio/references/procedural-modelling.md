# Procedural Modelling, Hard Surface, and Environments

## Objective
Build detailed, structurally plausible geometry and scalable environments with controllable variation.

## Hard-surface modelling
Use clean topology, consistent scale, believable thickness, bevels, panel gaps, seams, fasteners, supports, and construction logic. Add bevels to catch highlights. Avoid razor-sharp edges unless physically justified. Use booleans for complex cut-outs, then manage topology and shading artefacts.

## Procedural geometry
Use node graphs, scripts, parametric definitions, curves, splines, instancing, and rule-based generation. Expose meaningful parameters such as dimensions, density, seed, variation, spacing, and style. Make procedural systems deterministic with controllable random seeds.

## Procedural architecture
Generate buildings with structural logic:
- Floor heights and structural grids.
- Window spacing and plausible facade modules.
- Roofs, setbacks, entrances, balconies, fire escapes, signage, and service elements.
- Material zones and age variation.
- Street-level details and accessibility.
Avoid random windows, impossible supports, inconsistent floor heights, and repeated identical buildings.

## Roads and terrain
Use spline-based road networks, appropriate lane widths, curbs, sidewalks, markings, intersections, drainage, and terrain transitions. Terrain should have coherent erosion, slope, elevation, and vegetation zones. Avoid floating roads or abrupt intersections.

## Instancing and scatter
Use GPU/mesh instancing for repeated objects. Randomise rotation, scale, colour, and placement within plausible ranges. Respect slope, collision, density, biome, and exclusion masks. Use LOD and culling for large scenes. Avoid obvious tiling and identical copies.

## Detail hierarchy
Prioritise:
1. Large forms and silhouette.
2. Mid-scale structural details.
3. Material and surface details.
4. Tiny details visible only in close-ups.

Do not spend resources on sub-pixel geometry. Use texture/shader detail when it is more efficient and visually appropriate.

## UVs and mapping
Use clean UVs for hero assets and baked texture workflows. Use triplanar/world mapping for suitable procedural surfaces. Check seams, texel density, stretching, and normal-map tangent conventions.

## Common failures
- Repetitive procedural patterns.
- Buildings without plausible structural logic.
- Floating or intersecting instances.
- Excessive geometry at distant ranges.
- Bevels too large or too small.
- Randomness without art direction.

## Review checklist
Check scale, silhouette, topology, bevels, construction logic, instance collisions, UVs, LOD, and scene readability.
## Additional modelling and geometry techniques
- **SDF modelling:** combine signed distance fields for smooth procedural shapes, terrain details, and complex forms.
- **Voxel remeshing:** create uniform topology for sculptural or remeshed assets.
- **Sculpting and multiresolution:** build organic forms and bake details to lower-resolution assets.
- **Geometry caches:** store complex deformations or simulations for reliable playback.
- **Curve-based modelling:** generate cables, pipes, roads, rails, trim, and architectural profiles.
- **Parametric constraints:** preserve dimensions and relationships in configurable assets.
- **Photogrammetry and reality capture:** derive geometry/material references from real-world imagery when data and rights permit.
- **Gaussian splats / NeRF-style capture:** use for scene capture or background reconstruction where supported; understand limitations for editing, relighting, and collision.
- **Impostors and billboards:** represent distant complex objects efficiently.
- **Meshlets and cluster-based geometry:** use engine-supported systems for high-detail rendering.
- **Decal systems:** add local surface information without modifying base mesh topology.

## Structural validation
For architecture and machinery, check plausible load paths, supports, thickness, access, assembly logic, and manufacturability. Stylisation can bend rules, but should do so consistently.
