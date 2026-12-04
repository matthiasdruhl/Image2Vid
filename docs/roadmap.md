# Roadmap

This is a milestone plan, not a deadline or a prediction. Stay in proof-of-concept mode until the first gate passes.

| Stage | Deliverable | Exit gate |
|---|---|---|
| 0 — Manual | Original anime character, static background, 12 planned frames at 4 FPS | A viewable 3-second clip; document failures and compare conditioning |
| 1 — Harness | Small script or coding-agent workflow, saved state and manifest, FFmpeg export | Repeat experiment with logged inputs and outputs; resume after interruption |
| 2 — Consistency | Permanent references, prior-frame context, acceptance and selective repair | Compare drift and edit success against text-only baseline |
| 3 — Motion | Head turn, walking, dialogue pose changes, two characters | Demonstrate multiple actions and camera conditions, document failures |
| 4 — Cheap workers | Replace selected frontier calls with interchangeable image models | Compare quality and total cost at matched clip settings |
| 5 — Regional editing | Masked edits, unchanged-region reuse, dynamic crop size, routing | Demonstrate repair without unintended changes; measure seams and compute |
| 6 — Production | Shot continuity, effects, timeline editor, audio and export | Short original scene with synchronized audio and editable tracks |
| 7 — Stretch | Multi-scene shorts, advanced effects, choreography and cinematic direction | Human-rated quality improvements; no claim of studio equivalence without evidence |

## Immediate tasks
- [ ] Create one original character reference with clear silhouette and consistent palette.
- [ ] Choose a locked camera and simple background.
- [ ] Plan 12 frame states, including start and end poses.
- [ ] Generate using a capable hosted image model in a chat or coding agent, if supported.
- [ ] Save original reference, raw prompts, accepted frames and failed attempts.
- [ ] Assemble at 4 FPS; inspect frame-by-frame and at playback speed.
- [ ] Repeat with alternative context packages.
- [ ] Decide whether the approach merits automation.

## Non-goals for now
Custom model training, sophisticated 3D rendering, autonomous multi-agent fleets, production UI, full-length films and commercial deployment. Budget and quality targets should be set after measuring initial outputs.
