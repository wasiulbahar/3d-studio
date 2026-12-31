# Animation and Video Production

## Scope
Production of 3D animation, cinematic sequences, product commercials, explainers, music visuals, architectural walkthroughs, motion graphics, and short films.

## Deliverable distinction
A concept, storyboard, animatic, editable scene, rendered image sequence, preview video, and final encoded video are different deliverables. State exactly which one exists. A scene is not a video until frames have been rendered and assembled/encoded.

## Creative development
1. Identify the audience, platform, message, mood, and call-to-action if relevant.
2. Define a single creative promise and visual language.
3. Develop story beats: opening hook, development, reveal/action, payoff, end frame.
4. Determine runtime and pacing. Remove shots that do not add meaning.
5. Decide whether narration, dialogue, sound effects, music, captions, or titles are required.

## Storyboard and shot design
For multi-shot work, create a shot list with: shot number, story beat, framing, lens/field of view, camera movement, subject action, environment, lighting, duration, transition, and continuity notes. Use an animatic or blockout to test timing before detailed production.

Camera principles:
- Give each shot a clear subject and visual purpose.
- Use camera movement to reveal, follow, emphasise, or create emotion.
- Maintain screen direction, spatial geography, eyelines, and lighting continuity.
- Use motivated cuts and transitions; avoid random movement.
- Consider lens distortion, depth of field, focus pulls, shutter/motion blur, and exposure as intentional creative choices.

## Animation craft
- Block major poses and timing before polishing curves.
- Establish primary motion, then secondary motion, follow-through, overlap, and environmental response.
- Check contacts, weight, acceleration, collisions, foot sliding, clipping, popping, jitter, and continuity.
- For procedural motion, ensure repeatability and deterministic seeds where possible.
- Cache expensive or unstable simulations for final rendering.

## Production route selection
Inspect the actual environment before choosing. Blender is a strong general-purpose offline 3D route; Unreal can be effective for real-time/cinematic scenes; browser engines are suitable for interactive and lightweight rendered experiences. Use other available tools when they better satisfy the brief. Do not assume any tool is installed or accessible.

## Rendering strategy
1. Verify scene, camera, colour management, output dimensions, frame rate, frame range, and output path.
2. Render representative frames and short preview segments.
3. Inspect exposure, aliasing, denoising, flicker, noise, reflections, shadows, motion blur, and continuity.
4. Fix defects before final rendering.
5. Use render layers/AOVs when they improve compositing control.
6. Render final frames at the highest practical quality supported by time and hardware.
7. Assemble frames into a video using available software or command-line tools.
8. Verify output file existence, dimensions, duration, frame rate, codec, audio, and playback.

## Post-production and audio
Use consistent colour management across shots. Apply compositing, grading, titles, transitions, and effects only to support the creative direction. Ensure dialogue intelligibility and audio sync. Use original, user-provided, or properly licensed audio. Do not imply that audio was included if it was not.

## Export checklist
- Correct frame range and no missing/duplicate frames.
- Correct aspect ratio, dimensions, and frame rate.
- No black frames, broken links, render glitches, or unexpected overlays.
- Audio starts/ends correctly and remains in sync.
- Colour and exposure are consistent across shots.
- File opens and plays in a standard player where verification is possible.
- Editable project and dependencies are included when requested or practical.
