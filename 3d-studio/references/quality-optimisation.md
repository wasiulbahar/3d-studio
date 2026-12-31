# Quality Assurance, Debugging, and Optimisation

## Objective
Verify both the visual result and the technical implementation. Maximum quality requires deliberate inspection, not simply higher settings.

## Visual QA
Inspect:
- Silhouette and proportions.
- Geometry intersections, gaps, normals, and shading.
- Texture scale, UV seams, tiling, and texture swimming.
- Material roughness, metalness, IOR, transmission, and SSS.
- Lighting motivation, exposure, shadow quality, and GI.
- Reflection completeness and temporal stability.
- Camera composition, focus, motion blur, and continuity.
- Animation timing, contact, collisions, and weight.
- Particle density, volume flicker, and compositing.
- Colour grading, highlight roll-off, and black levels.

Inspect full-frame composition and close-ups. Review animation at normal playback speed, not only frame-by-frame.

## Temporal QA
Check for:
- Flickering shadows, GI, reflections, and volumetrics.
- TAA ghosting and smearing.
- Popping LODs and visibility changes.
- Particle births/deaths that feel discontinuous.
- Unstable exposure or auto-exposure pumping.
- Simulation jitter and cache mismatch.
- Texture aliasing and moire.
- Camera clipping and sudden focus shifts.

## Technical QA
- Run the actual build or scene.
- Check console/log output.
- Verify assets load and paths resolve.
- Test controls and interactions.
- Check memory/resource disposal.
- Verify target resolution and aspect ratio.
- Check frame pacing or render completion.
- Confirm no unsupported APIs are used.
- Validate output files and codecs.

## Profiling
Measure before optimising. Identify CPU, GPU, memory, draw-call, shader, geometry, simulation, or bandwidth bottlenecks. Use platform-native profilers where available.

## Optimisation hierarchy
1. Remove unnecessary work and hidden objects.
2. Instance repeated geometry.
3. Reduce excessive draw calls and material switches.
4. Use LOD/culling for distant content.
5. Optimise texture formats and resolution.
6. Cache or bake static lighting/simulation when appropriate.
7. Simplify collision geometry.
8. Tune shadow and volumetric cost.
9. Optimise shader complexity.
10. Adjust sample counts only after visual inspection.

## Quality presets
When useful, provide:
- **Preview:** fast iteration, lower samples and reduced effects.
- **High:** strong final-quality balance.
- **Ultra / final:** highest practical samples, shadows, reflections, GI, volumetrics, and output resolution.

Do not silently downgrade the final quality setting.

## Defect report
For each significant issue, record:
- What is wrong.
- Where/when it appears.
- Likely cause.
- Proposed fix.
- Whether the fix was implemented and verified.

## Completion criteria
A task is complete when the result meets the brief, runs or renders, has no known critical defects, and limitations are disclosed.
## Additional quality and pipeline checks
- **Colour pipeline validation:** check texture colour spaces, render output transform, compositing space, and export profile.
- **Shader validation:** inspect compile errors, precision issues, NaNs, branch divergence, and platform-specific behaviour.
- **Asset validation:** check missing textures, broken links, unsupported codecs, invalid normals, and scale/axis conversion.
- **Deterministic playback:** verify random seeds, simulation caches, and frame stepping.
- **Accessibility review:** for interactive work, test keyboard navigation, contrast, motion sensitivity, and readable UI.
- **Security and provenance:** avoid executing untrusted scripts/assets blindly; inspect external code and track asset licences.
- **Regression review:** compare before/after output to ensure fixes do not break other scenes, shots, or controls.
