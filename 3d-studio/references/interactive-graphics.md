# Interactive Graphics, HUD, and Real-Time Experiences

## Objective
Create interfaces and interactions that are readable, responsive, accessible, and visually integrated with the 3D experience.

## HUD design
Use a HUD only when the project context calls for it: game, simulation, training tool, vehicle display, or data visualisation. Define hierarchy, safe areas, typography, contrast, units, and update frequency. Avoid clutter and decorative indicators with no meaning.

## Interaction
Define input mapping, focus, hover, selection, feedback, state transitions, and error states. Provide clear affordances and avoid conflicting controls. Keep interface state separate from high-frequency render-loop state.

## Screen-space versus world-space UI
Use screen-space UI for stable readability and world-space UI for diegetic elements such as signs, labels, or cockpit controls. Check occlusion, scale, perspective, and readability.

## Real-time visualisation
Use stable frame pacing, predictable camera controls, clear data encoding, and appropriate visual legends. Avoid misleading scale or colour mapping.

## Accessibility
Support keyboard/controller alternatives where relevant, adequate contrast, scalable text, reduced-motion options when appropriate, and clear feedback.

## Performance
Avoid excessive DOM overlays, per-frame React state updates, expensive text geometry, and too many draw calls. Use instancing and batching where appropriate.

## Common failures
- HUD shown in a cinematic where it does not belong.
- Tiny or low-contrast labels.
- UI obscuring the focal subject.
- Unclear interaction feedback.
- State updates causing render-loop performance issues.

## Review checklist
Check purpose, hierarchy, legibility, input feedback, responsive layout, accessibility, and frame performance.
