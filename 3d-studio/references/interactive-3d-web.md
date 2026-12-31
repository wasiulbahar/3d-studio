# Interactive 3D Web Experiences

## When to use 3D
Use 3D when it improves understanding, product exploration, storytelling, spatial context, or delight. Do not use it merely because it is available. A conventional layout should remain the default when it is clearer or faster.

## Technology choices
- Three.js for direct scene and rendering control.
- React Three Fiber when the site already uses React and component composition is beneficial.
- WebGL as the broadly supported rendering baseline.
- WebGPU only when browser support, fallbacks, and project needs justify it.
- glTF/GLB as the preferred delivery format for many web 3D assets.

## Production workflow
1. Define the interaction goal and fallback.
2. Inspect browser and project constraints.
3. Prepare scale, pivots, materials, textures, and geometry.
4. Export and validate assets in the target browser.
5. Build camera, controls, lighting, and interaction states.
6. Add loading progress, error handling, and a static fallback.
7. Test touch, mouse, keyboard, resize, and reduced-motion behaviour.
8. Profile GPU and CPU cost on representative devices.

## Performance
- Use compressed geometry and textures where supported.
- Limit draw calls, material count, shadow casters, real-time lights, and expensive post-processing.
- Use instancing for repeated objects.
- Use baked lighting or environment maps when dynamic lighting is unnecessary.
- Load assets progressively and defer offscreen content.
- Provide quality tiers where appropriate.
- Avoid blocking the entire page while a 3D asset loads.

## Interaction design
Controls must be discoverable and forgiving. Avoid trapping scroll, excessive camera freedom, or motion that makes the experience uncomfortable. Provide reset, pause, and reduced-motion options where useful.

## Quality checks
Verify visual appearance, material response, camera framing, loading, interaction, browser console, responsive layout, fallback behaviour, and performance. A scene that works in a desktop editor is not automatically production-ready for the web.
