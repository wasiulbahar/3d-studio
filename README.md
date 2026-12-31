# 3D Studio

A free skill for Claude that works like a whole 3D studio. It turns a one-line idea, a script or a reference picture into a planned 3D scene, an animation video, a website or an interactive 3D page, with a creative director, a planner, 3D, effects, rendering and a final quality check. It works with Blender, Unreal, Unity, Three.js and WebGPU, and it never claims a render it hasn't actually made.

**[Download the skill (3d-studio.zip)](https://github.com/wasiulbahar/3d-studio/releases/latest/download/3d-studio.zip)** · Made by [Wasiul Bahar](https://wasiulbahar.com/tools.html#3d-studio)

![A tea stall on a rainy night in Dhaka, made with 3D Studio](tea-stall.jpg)

*This tea stall on a rainy night in Dhaka was made with 3D Studio.*

---

A modular, engine-aware production skill that turns simple ideas, scripts, briefs, and visual references into 3D scenes and animation videos where the available tools support them.

## What changed in this release
- Adaptive interaction: users do not need to choose a mode. The skill selects quick, guided, or advanced interaction automatically.
- Beginner-friendly intake: asks only consequential creative questions and infers sensible defaults.
- Full animation-video pipeline: concept, storyboard, shot planning, blockout/animatic, 3D production, animation, simulation, rendering, editing, audio, export, and QA.
- Six coordinated studio systems: Creative Director, Production Planner, 3D Production Engine, Simulation & VFX Engine, Rendering & Post-production Engine, and Quality Assurance & Delivery Engine.
- Explicit deliverable distinctions: concept, storyboard, editable project, image sequence, preview, and final video.
- Milestone approvals for complex projects, with autonomous execution between checkpoints.

## Install
1. Download the ZIP package.
2. In Claude, open Settings → Capabilities → Skills (labels may vary by version).
3. Choose the option to upload/add a skill and upload the ZIP.
4. Enable the skill.
5. If a folder is requested instead, extract the ZIP and upload the `3d-studio` folder. Keep `SKILL.md` at its root.

## How to use
Simple requests are enough:
- “Make a cinematic rainy city animation.”
- “Create a luxury product commercial for this bottle.”
- “Animate this character walking through a forest.”
- “Turn this script into a 30-second 3D explainer.”
- “Build an interactive 3D product viewer for my website.”

For complex work, 3D Studio asks a few useful questions, proposes a creative direction or storyboard when appropriate, and seeks approval at important milestones. For simple tasks, it proceeds with sensible defaults. Advanced users can specify exact technical settings.

## Included structure
- `SKILL.md`: central production director and adaptive orchestrator.
- `references/`: specialist knowledge modules for creative direction, animation/video, photorealism, lighting, modelling, simulation, VFX, characters, world simulation, interactive graphics, audio, post-production, asset pipeline, and QA.
- `workflows/`: repeatable project, scene, animation, video, rendering, debugging, asset, and interactive workflows.
- `templates/`: creative brief, shot list, scene/material specs, reference breakdown, QA, and delivery checklists.

## Important capability note
The skill is an instruction and orchestration system. It does not itself install Blender, Unreal, plugins, assets, codecs, or render hardware. Actual implementation and final video export depend on the tools, software, permissions, and hardware available in the Claude environment. It must never claim to have rendered or verified a video unless it actually has.


## Version 4 — Universal Creative Production

Version 4 expands the studio from 3D and animation into a unified system for video, websites, interactive 3D web experiences, and combined campaigns.

### New specialist references
- `web-design-and-development.md`
- `frontend-architecture.md`
- `interactive-3d-web.md`
- `web-quality-and-accessibility.md`
- `cross-platform-creative-systems.md`

### New workflows
- `website-production.md`
- `interactive-3d-web-production.md`
- `combined-video-and-website.md`

### New templates
- `website-brief.md`
- `cross-platform-asset-register.md`
- `web-delivery-checklist.md`

### What it can coordinate
- Video-only projects and editable 3D production projects.
- Complete responsive websites.
- Interactive Three.js/WebGL product experiences.
- Combined campaigns with consistent video, web, and 3D assets.
- Shared visual identity and reusable asset pipelines.

The skill does not itself provide Blender, a browser, a hosting account, or rendering hardware. It inspects and orchestrates tools available in the host environment, and reports honestly when a capability or deployment step is unavailable.

## Licence

MIT, free to use, change and share. See [LICENSE](LICENSE).
