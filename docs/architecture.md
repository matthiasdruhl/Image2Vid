# Proposed architecture (not implemented)

## Minimal workflow
1. Director creates a reference image and a concise scene plan.
2. Director defines an explicit sequence of intended frame states.
3. Image generator receives the original reference, previous accepted frame and intended changes.
4. Human or multimodal critic accepts or requests a repair.
5. Save frame, prompt, state, model metadata and parent references.
6. Advance to the next state and assemble accepted frames with FFmpeg.

No video generation model, 3D engine, learned scheduler or agent framework is needed initially.

## Future workflow
Prompt -> director -> persistent asset library + shot timeline -> change planner -> model router -> image workers -> compositor -> critic -> versioned frame store -> export.
The director can plan key poses and Python can interpolate simple numeric trajectories. Numeric inputs are not hard constraints on an ordinary image model; translate them to masks, pose maps or other supported inputs only if experiments justify it.

## Illustrative state schema
Coordinates are normalized to [0,1] relative to the full canvas; angles are degrees in a documented 2D convention (clockwise from +x in image coordinates, y down). The example is provisional.

```json
{
  "shot_id": "shot_001",
  "canvas": {"width": 1024, "height": 576},
  "fps": 4,
  "assets": {
    "char_01": {"reference": "assets/char_01.png", "style": "cel-shaded anime", "palette": ["#26344A", "#D6A884"]},
    "bg_01": {"reference": "assets/bg_01.png"}
  },
  "frame": {
    "index": 2,
    "timestamp_s": 0.5,
    "camera": {"locked": true},
    "entities": [{"id": "char_01", "position": [0.5, 0.6], "right_elbow_angle_deg": 65}],
    "changes": ["raise right forearm"],
    "preserve": ["face", "clothes", "background", "camera"],
    "references": ["assets/char_01.png", "frames/0001.png"]
  }
}
```

Store actual state separately with observed pose, deviations, critic score and acceptance status. Use stable asset IDs, immutable frame revisions and a manifest pointing to accepted versions. Record coordinate conventions and image transformations.

## Repair policy
A failed region may be edited using a mask and surrounding context. Try original reference plus previous and next accepted frames for retrospective fixes. If a local edit breaks continuity, expand to a short window; regenerate the shot only as a last resort. Keep original revisions. Track dependencies and flag downstream frames when an upstream change invalidates their assumptions.

## Future modules
- Model adapters: text-to-image, image editing, inpainting, optional reference/pose conditioning.
- Region planner: object masks, variable-sized crops, overlap, occlusion and layer order.
- Router: complexity, budget, supported conditioning, retries, escalation.
- Critic: motion/identity/background checks and human review.
- Compositor: preserve unchanged pixels explicitly, blend edges, assemble frames and optional interpolation.
- Timeline: keyframes, held frames, audio events, shot transitions and version history.

## Constraints
Reference conditioning does not guarantee exact pixels or angles. Independent frames risk flicker and drift. Small crops may fall outside model training distributions. Sequential generation increases latency. Do not assume lower VRAM implies lower total compute. Start with full frames and simple motion; add components only when failure evidence calls for them.
