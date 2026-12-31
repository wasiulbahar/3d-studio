# Particles, Volumetrics, and Visual Effects

## Objective
Add atmospheric and event-driven effects that support the scene without obscuring the subject.

## Particle design
Define emission source, rate, distribution, velocity, gravity, lifetime, size, rotation, colour, opacity, collision, turbulence, and sub-emission. Use variation with a clear physical or artistic rationale.

## Dust and debris
Use event-driven bursts for impacts and low-density ambient particles for atmosphere. Dust should respond to wind, gravity, turbulence, and nearby motion. Debris should inherit impact velocity and collide plausibly.

## Rain and snow
Rain needs direction, speed, streaking or droplets, splash events, surface response, and wetness. Snow needs varied flake size, drift, wind, accumulation where supported, and depth-dependent visibility. Avoid uniform particle curtains.

## Fire
Use volumetric or fluid-based fire for hero flames where possible. Model heat, buoyancy, turbulence, temperature, emission, smoke, and environmental light. Fire should illuminate nearby surfaces when the engine supports it. Use a shader/particle approximation only when scale or platform requires it.

## Smoke
Use volumetric density, turbulence, buoyancy, dissipation, and interaction with airflow. Smoke should have layered density and natural evolution. Avoid uniform grey spheres or simple alpha cards for close-up hero smoke.

## Sparks and electrical effects
Use short-lived bright particles with directional motion, gravity, varied lifetime, and impact response. Bloom should be controlled; sparks need not all have identical brightness.

## Fog and atmosphere
Use volumetric fog or height fog with depth and density control. Layer atmosphere by distance and environment. Preserve contrast around the subject.

## Heat distortion
Use screen-space refraction/distortion sparingly near hot surfaces. Avoid distorting the entire frame.

## VFX layering
Build in this order:
1. Primary event (impact, flame, splash, break).
2. Secondary event (debris, sparks, spray).
3. Atmospheric aftermath (dust, smoke, mist).
4. Lighting and compositing integration.

## Common failures
- Uniform particle size/speed.
- Effects with no source or physical motivation.
- Excessive density.
- Volumes that flicker or clip.
- Bloom that destroys detail.
- Smoke/fire that looks like flat sprites at close range.

## Review checklist
Check source, scale, motion, density, lifetime, lighting, collisions, temporal stability, and subject visibility.
## Additional VFX techniques
- **Flipbooks and sprite sheets:** efficient animated effects for distant or stylised smoke, fire, and explosions.
- **Mesh particles:** use geometry particles for hero debris, leaves, and shards.
- **GPU particles:** scale high particle counts when the platform supports them.
- **Signed-distance collision:** improve particle interaction with complex surfaces where available.
- **Curl noise:** create swirling motion for smoke, dust, and magic-like effects.
- **Vector fields:** direct particles with authored flow patterns.
- **Distortion/refraction buffers:** heat haze, shockwaves, underwater distortion, and impact ripples.
- **Shockwave rings:** use depth-aware distortion and particulate response rather than a simple expanding circle alone.
- **Volumetric clouds:** layered density fields with lighting, shadowing, and atmospheric integration.
- **Screen-space decals:** add impacts, wetness, scorch marks, and temporary effects.
- **Temporal VFX caching:** ensure deterministic playback and consistent final renders.

## VFX integration
Effects must cast/receive light when visually important, interact with surfaces where expected, and respect depth ordering. Keep foreground, midground, and background effect density distinct.
