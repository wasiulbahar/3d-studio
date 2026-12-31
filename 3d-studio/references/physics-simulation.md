# Physics and Simulation

## Objective
Create believable physical interaction while keeping simulations stable, controllable, and repeatable.

## Rigid bodies
Set realistic mass, centre of mass, inertia, friction, restitution, damping, and collision shape. Use simple collision proxies when detailed meshes are unstable or expensive. Tune solver iterations and substeps based on fast motion and contact complexity.

## Fracture and destruction
Plan fracture according to material and force:
- Concrete/stone: irregular chunks and smaller debris.
- Glass: sharp shards and secondary fragments.
- Wood: directional splintering and grain-aware breaks.
- Metal: bending, tearing, panels, and deformation rather than generic chunks.

Use pre-fractured geometry, procedural fracture, constraints, impulse direction, and staged release. Add dust and debris only after the primary break reads clearly. Preserve mass and momentum plausibility. Avoid uniform Voronoi chunks unless stylistically intended.

## Soft bodies and deformables
Use soft-body simulation for rubber, flesh-like forms, and deformable objects when needed. Control stiffness, damping, volume preservation, and collision quality. Do not use soft-body behaviour for objects that should remain rigid.

## Cloth
Use appropriate mass, bending, stretch, damping, wind, pinning, collision thickness, and self-collision. Design topology and scale for stable folds. Check clipping and jitter.

## Fluids
Choose the correct representation: particles, grid/volume, surface mesh, or shader-based approximation. Consider viscosity, surface tension, turbulence, buoyancy, splashes, foam, and interaction. Use real fluid simulation for hero interactions; use controlled shader/particle approaches for distant background effects.

## Collision and constraints
Use correct collision shapes and tolerances. Avoid interpenetration, jitter, tunnelling, and constraint explosions. Increase substeps for fast-moving objects. Keep simulation scale consistent.

## Determinism and caching
Use fixed time steps where possible. Cache expensive simulations and maintain deterministic seeds. Ensure cache invalidation when source geometry or settings change.

## Common failures
- Wrong scale or mass.
- Unstable solver settings.
- Mesh collisions used where proxies are needed.
- Fracture with no plausible force direction.
- Cloth/fluid clipping.
- Simulation caches out of sync.
- Effects that obscure the main action.

## Review checklist
Check contact, momentum, collision response, scale, stability, cache consistency, and physical readability.
## Additional simulation techniques
- **Position-based dynamics (PBD):** stable interactive simulation for cloth, soft bodies, and particles.
- **Mass-spring systems:** useful for ropes, cables, and simple deformables.
- **SPH / FLIP / PIC fluids:** choose a solver based on scale, viscosity, splash detail, and engine support.
- **Shallow-water simulation:** efficient for broad water surfaces and ripples.
- **Rope and cable simulation:** maintain tension, collision, and attachment points.
- **Vehicle dynamics:** suspension, tyre friction, drivetrain, steering geometry, and weight transfer.
- **Destruction constraints:** staged breaking, joint strength, and force thresholds.
- **Motion matching / physical animation:** blend animation with physical response where supported.
- **Wind fields:** drive cloth, foliage, particles, and loose debris coherently.
- **Navmesh and avoidance:** connect physical agents to world navigation systems.

Choose solver complexity based on what is visible in the shot. Hero interactions deserve higher fidelity than distant background simulation.
