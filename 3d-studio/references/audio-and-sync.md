# Audio Design and Audiovisual Synchronisation

## Purpose
Support audiovisual projects with coherent sound timing and visual synchronisation. Do not add audio when the user only requested silent imagery.

## Audio layers
Consider ambience, room tone, environmental beds, Foley, mechanical sounds, impacts, movement, UI feedback, music, and transitions. Each sound should have a spatial and causal relationship to the scene.

## Synchronisation
Use a shared timeline and explicit frame rate/timebase. Synchronise:
- Impacts with transient audio.
- Footsteps with ground contact.
- Engine pitch with RPM/speed.
- Wind and rain with environmental intensity.
- UI sounds with state changes.
- Music beats with motion only when stylistically appropriate.

Avoid over-quantising natural movement to music unless requested.

## Spatial audio
Where supported, use distance attenuation, occlusion, reverberation, panning, and environmental acoustics. Match room or outdoor character to the visual space.

## Technical checks
Check sample rate, channel layout, loudness, peaks, codec, start offset, frame rate, and final muxing. Avoid clipping and abrupt cutoffs. Keep audio levels balanced.

## Implementation honesty
Do not claim to create, render, or mix audio unless the available tools and project support it. If audio tooling is unavailable, provide timing markers or a sound cue sheet.
