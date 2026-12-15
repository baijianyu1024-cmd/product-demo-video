---
name: product-demo-video
description: Create, revise or assemble product walkthrough videos and short PRD clips from a working demo, recordings or prototype states. Supports Chinese and English on-screen copy, optional narration, click effects and MP4 export.
metadata:
  version: "2.0.0"
---

# Product demo video

Start with the user's requested outcome and existing work. For new footage, inspect the relevant flow in the demo, recording or design. Use a PRD if supplied. Ground each scene in a visible action and result. Carry one realistic example across scenes, including confirmed product behavior and corrections.

## Choose how to proceed

Infer the workflow from the request. Never require a mode selection. Follow explicit scope, approvals, pauses and changes of direction. If asked only for a plan or copy, stop there.

- **Quick · 快速** — For a standalone PRD action, make a self-contained clip without a cover or chapter bar. For an edit, change only the requested part, preserve the original and reuse approved audio and footage. For assembly alone, use the specified versions and proceed directly to export.
- **Collaborative · 协作** — Default for a new full demo. Propose ordered scenes and their visible outcomes. Confirm the cover first. For each scene, show the exact copy, narration and action in the [review format](references/confirmation.md). After approval, make a playable preview. Wait for acceptance before producing the next scene. The first body scene sets framing, click feedback, pacing and sound.
- **Automatic · 自动** — When the user authorizes batch production, confirm the plan, cover and first-scene sample once. Then produce and check the authorized remainder without per-scene approvals. Assemble if requested. Reuse existing approvals. Honor explicit instructions to skip reviews. If a new decision is necessary, pause only the affected work.

Group only missing decisions that affect the result, such as audience, Chinese or English copy, narration or silence, and deliverables. Keep the conversation language separate from the video. “中文版” or “英文版” sets both authored text and narration language unless specified separately. Preserve the product UI. Produce both versions only on request, with separate scripts, audio, timings and exports.

## Production standards

- For a full demo, unless skipped, preview the cover as a low-cost still before animating or voicing it. Use it to establish the visual style. Keep it unnumbered, without product interaction, subtitles or progress. Start at 01 on the first body scene. Default to the scene number and short title at top right in landscape.
- Keep one complete explanatory sentence visible through the action. Show one product view, preserve context during zooms, make clicks visible and hold results long enough to read on mute. Verify the exported click lands on the intended control. Use [capture guidance](references/capture.md) for recording or reconstructing interactions. Label simulated outcomes and check sample data against its sources.
- Reuse recordings and approved voice settings. For new paid synthesis, confirm the exact lines and voice before sending them, even when visual reviews are waived. One batch approval can cover multiple lines. For Doubao, follow the [narration guide](references/doubao.md) for local binding, pronunciation and reuse. Keep keys out of chat and project files. Check uncertain brand pronunciations at every occurrence.
- For multiple scenes, keep a short project checkpoint with order, shared example, languages, voice, approvals, corrections, selected versions and next step. Preserve editable timings, source media and narration.

## Export and verify

Use [render and export](references/render.md) for the bundled tools. Resolve paths from this skill directory. Check the actual executor and available capture and preview tools. See [host guidance](references/hosts.md) when changing agents or missing capabilities. State any rendering or verification limits.

Default to 1080p30 H.264 MP4. For full videos, pass the cover separately with `--opening`. Show a bottom progress segment per body scene, sized by exported frame count. Check the actual file for playback, legibility, action and result, complete speech, audio sync and cuts. Verify no bar on the opening, correct segment boundaries and full progress on the last frame. Deliver the playable file or its path.
