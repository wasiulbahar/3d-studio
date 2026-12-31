# Workflow: Debugging and Visual Refinement

1. Reproduce the defect and identify the affected frame, object, material, or interaction.
2. Inspect logs, shader errors, scene state, and relevant settings.
3. Separate geometry, material, lighting, animation, simulation, and post-process causes.
4. Change one likely cause at a time where practical.
5. Re-run or re-render the smallest useful test.
6. Compare against the intended visual brief and reference.
7. Check for regressions elsewhere in the scene.
8. Profile if the issue is performance-related.
9. Verify the final fix in the actual target environment.
10. Report what changed and what remains unverified.
