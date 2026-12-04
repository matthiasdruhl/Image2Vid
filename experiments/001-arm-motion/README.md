# Experiment 001 — raising an arm

Status: planned; no results yet.

## Goal
Test whether an ordinary image generator can render a coherent anime-style sequence from explicit frame states and visual references. No dedicated video model, training, custom rendering engine or audio.

## Setup
Original adult anime character, plain fixed background, locked medium shot, neutral expression and unchanged clothing. Use 12 frames at 4 FPS (3 seconds playback). Plan a gradual arm raise with a held final pose. Ensure intended pose states are unambiguous; record joint coordinates/angles only if useful. Choose one fixed supported image size.

## Procedure
1. Generate and save original character and background reference.
2. Have the director describe start/end pose and 12 timestamped intended states.
3. Render frames sequentially. For each, save the exact prompt and reference filenames.
4. Inspect identity, clothing, background, pose and line consistency. Save rejected attempts rather than discarding them.
5. Repeat with text only, previous-frame conditioning, original + previous reference, and original + previous + scene state. Use the same model/settings and fixed attempt budget.
6. Assemble the accepted frames and review at normal speed and frame-by-frame.
7. Select one defective frame, repair using original and neighboring references, and compare continuity with the untouched sequence.

Example export (requires consecutive files numbered 0000 through 0011; use even image dimensions):
```bash
ffmpeg -framerate 4 -start_number 0 -i frames/%04d.png -c:v libx264 -pix_fmt yuv420p output.mp4
```

## Suggested run layout
```
runs/<run-id>/
  reference.png
  scene.json
  manifest.json
  frames/
  rejected/
  prompts/
  output.mp4
  notes.md
```
Keep large generated files locally or in appropriate storage; commit small reproducibility metadata and rights-cleared samples only. No secrets.

## Success criteria (provisional)
A recognizable character with stable clothes and background, visually ordered arm movement, no glaring jump or shape changes, and at least one successful local repair. Record subjective scores and actual costs rather than treating a single success as proof. If results fail, isolate whether state, model adherence or rendering drift is responsible before expanding scope.
