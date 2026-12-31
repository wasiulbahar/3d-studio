# World, Traffic, Crowd, and Environmental Simulation

## Objective
Create believable worlds whose systems obey spatial, temporal, and behavioural logic.

## Traffic
Use road graphs, lanes, waypoints or spline paths. Model acceleration, braking, steering, following distance, lane changes, intersection priority, signals, collision avoidance, and vehicle dimensions. Vary vehicle types and behaviour within realistic ranges. Avoid synchronized movement and identical spacing.

## Pedestrians and crowds
Use navigation meshes or path graphs, obstacle avoidance, destinations, personal space, speed variation, and simple behavioural states. Avoid visibly intersecting bodies and identical looping animations. For distant crowds, use impostors or instancing where suitable.

## Urban environment
Keep road width, sidewalk, building height, street furniture, signs, lighting, and scale coherent. Include contextual clutter only where it improves believability. Respect traffic direction and local context when the brief specifies a location.

## Weather
Build weather as a system:
- Rain: particles, wind, puddles, wetness masks, runoff, splashes, fog.
- Snow: accumulation, wind, footprints, surface coverage, reduced visibility.
- Wind: foliage, cloth, loose debris, particles, flags, and water.
- Fog: depth, height, visibility, light scattering, and atmospheric perspective.

## Day/night cycles
Coordinate sun position, sky colour, exposure, artificial lights, shadows, environment maps, and ambient illumination. Transition gradually and maintain plausible light colour and intensity.

## Procedural ecology
Distribute vegetation by biome, slope, moisture, altitude, and exposure. Use species and scale variation. Avoid uniform scatter and impossible plant placement.

## Common failures
- Traffic without collision avoidance.
- Vehicles that ignore lanes and intersections.
- Crowd clipping and repeated loops.
- Weather that does not affect surfaces.
- Night scenes with no motivated practical lights.
- Incoherent world scale.

## Review checklist
Check navigation, spacing, scale, collision, environmental response, variety, and temporal behaviour.
