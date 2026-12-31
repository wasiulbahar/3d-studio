# Technical Implementation Across 3D Platforms

## Objective
Select and implement the right technical approach for the actual project. Never assume a platform or API. Inspect first.

## Discovery procedure
Inspect project files, manifests, imports, engine settings, scene files, build scripts, and installed dependencies. Determine:
- Engine/framework and version.
- Renderer and rendering path.
- Scene structure and asset pipeline.
- Existing shader/material system.
- Physics and animation libraries.
- Build/run/test commands.
- Browser/device/GPU constraints.
- Existing conventions and coding style.

Do not introduce a new engine or dependency if the current stack can meet the requirement. If a dependency is needed, explain why and use the project's package manager and version conventions.

## Three.js / browser
- Use the existing Three.js version and APIs.
- Prefer physically correct lighting and `MeshStandardMaterial` / `MeshPhysicalMaterial` where appropriate.
- Configure renderer output colour space, tone mapping, exposure, shadows, and pixel ratio deliberately.
- Use instancing for repeated geometry; use `BufferGeometry` efficiently.
- Use `EffectComposer` and compatible post-processing passes only when already available or intentionally added.
- Use `ShaderMaterial` / `RawShaderMaterial` for custom GLSL only when built-in materials cannot achieve the result.
- Dispose geometries, materials, and textures when removing dynamic objects.
- Avoid per-frame allocations and unnecessary scene-graph updates.
- Validate WebGL capabilities and fallbacks. Do not assume WebGPU is available.

## React Three Fiber
- Follow existing React and R3F conventions.
- Keep stable object references; avoid recreating materials, geometries, and callbacks every render.
- Use `useFrame` for frame updates, not React state at high frequency.
- Respect component lifecycle and dispose resources.
- Use Drei helpers only if installed or deliberately added.
- Keep UI state separate from render-loop state.
- Watch for unnecessary re-renders and excessive draw calls.

## Raw WebGL / WebGPU
- Inspect capability and browser support.
- Use correct resource lifecycle, buffers, bind groups, texture formats, and synchronization.
- Handle device/context loss where relevant.
- Keep shader interfaces and CPU/GPU data layouts consistent.
- Provide graceful fallback if the target requires it.
- Do not label a WebGL implementation as WebGPU or vice versa.

## Blender
- Inspect Blender version and active render engine.
- Use Blender Python API idiomatically and verify property names for that version.
- Choose Cycles for high-quality path-traced output when suitable; use Eevee for real-time/preview where appropriate.
- Use Geometry Nodes for procedural systems and instancing where it improves control.
- Use shader nodes for PBR and procedural materials.
- Use constraints, armatures, drivers, and keyframes for animation.
- Use rigid-body, cloth, fluid, and particle systems where appropriate.
- Configure colour management, sampling, denoising, bounces, and output settings.
- Avoid relying on add-ons unless installed and enabled.

## Unreal Engine
- Inspect engine version and project rendering configuration.
- Consider Lumen, Nanite, Virtual Shadow Maps, hardware ray tracing, Niagara, Chaos, Control Rig, Sequencer, and Movie Render Queue where supported and appropriate.
- Verify project settings and hardware support before depending on features.
- Distinguish real-time preview quality from final Movie Render Queue output.
- Use Blueprints/C++ according to existing architecture.

## Unity
- Identify Built-in, URP, or HDRP. Do not mix pipeline-specific features.
- Use the appropriate shader/material workflow, lighting, reflection probes, post-processing, VFX Graph, particle system, Cinemachine, and physics stack.
- Check package and Unity version compatibility.

## Custom shaders
Before writing a shader, define:
- Inputs and coordinate spaces.
- Expected colour space.
- Normal convention.
- Material model and energy behaviour.
- Lighting model and shadow integration.
- Precision and performance needs.
- Transparency and sorting requirements.
- Temporal inputs and deterministic behaviour.

Prefer physically meaningful BRDFs and avoid arbitrary brightness hacks. Validate normals, tangents, UVs, and gamma/linear handling.

## Integration discipline
- Preserve architecture and naming conventions.
- Keep modules small and testable.
- Add comments for non-obvious algorithms, not every line.
- Avoid placeholder code presented as complete.
- Run type checks/build/tests when available.
- If no execution environment exists, state that the implementation is unverified.

## Platform decision
Use the highest-quality practical feature set supported by the detected environment. If a feature is unavailable, select a documented fallback and state its visual limitation.
