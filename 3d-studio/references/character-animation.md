# Character, Creature, and Motion Systems

## Objective
Produce readable, grounded, expressive movement with coherent body mechanics.

## Rigging
Use a hierarchy with sensible joint placement, clean weights, deformation-friendly topology, and controls suited to the task. Separate animator-friendly controls from deform bones where appropriate. Test extreme poses and joint limits.

## IK and FK
Use IK for end-effector goals such as feet, hands, and contact with props. Use FK for arcs and rotational control. Blend between IK/FK when the motion requires it. Prevent foot sliding with planted contacts and world-space constraints.

## Body mechanics
Track centre of mass, balance, support foot, hip/shoulder counter-rotation, spine, head orientation, and gaze. Movement should have anticipation, action, and follow-through. Use arcs rather than purely linear joint paths.

## Walk/run cycles
Account for stance, swing, heel/toe contact, compression, extension, arm counter-swing, and pelvis motion. Match cycle timing to speed and ground distance. Prevent foot sliding and popping.

## Secondary motion
Add delayed follow-through to hair, clothing, accessories, tails, ears, and loose objects. Use spring/damped systems or simulation with appropriate stiffness and damping. Keep secondary motion subordinate to the primary action.

## Facial animation
Coordinate brows, eyes, lids, mouth, cheeks, and head movement. Use gaze targets and blinks with intentional timing. Avoid random facial movement.

## Motion capture and retargeting
Check skeleton mapping, scale, root motion, foot contact, and retargeting offsets. Clean noisy data and preserve intentional performance.

## Common failures
- Foot sliding.
- Weightless movement.
- Excessive joint bending.
- Unmotivated head/eye motion.
- Secondary motion that overwhelms the action.
- IK popping and rig instability.

## Review checklist
Check silhouette, contact, balance, timing, joint deformation, gaze, arcs, and emotional readability.
