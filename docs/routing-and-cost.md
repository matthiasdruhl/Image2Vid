# Adaptive model routing and economics

Defer this until the frontier-model-only prototype works. The goal is to maximize quality per dollar, not simply minimize expense.

## Proposed tiers
0. Reuse pixels/layers, hold a frame or apply a deterministic transform.
1. Cheap local or hosted image model for simple edits.
2. More capable reference-guided model for poses, clothing and complex textures.
3. Frontier image model for difficult anatomy, expressive faces, interactions and failed corrections.

Use actual benchmark results rather than assuming a specific object always requires a certain tier. A cheap-first policy may be worse if repeated failures cost more than a direct stronger call. Set retry limits and budget caps. Allow grouped regions when they interact.

## Cost model
Total = planning + references + all generation attempts + evaluation + compositing/interpolation + storage and export. For each tier sum actual per-call prices or GPU time multiplied by hourly rate. Track API input/reference costs separately. Distinguish tasks per frame, generated frames per second, and output playback FPS.

Illustrative only: for 1,000 candidate tasks, 400 reused, 350 at $0.003, 200 at $0.009 and 50 at $0.134, generation output cost = $9.55 (average $0.00955/task). At 6 generated FPS and one task per frame, a minute costs $3.44 before overhead; four tasks per frame would cost $13.75. These are assumed prices and routing shares, not quotes or measured costs. Verify provider rates and editing capabilities before spending. A local model taking 2 seconds at $0.50/GPU-hour costs about $0.00028 per invocation in GPU time alone.

## Resolution
Choose native crop dimensions supported by each model; pad to required multiples and retain surrounding context. Extremely small crops may degrade quality; generating larger and downscaling may negate savings. Benchmark crop size vs. actual compute and quality. Do not train a custom model until a demonstrated limitation warrants it.

## Experiments
Compare one frontier model, one cheap model, best-of-N and adaptive routing at equal budgets. Log failures, escalation frequency, seams, accepted frames and total latency. Start with manual routing; consider a learned router only after collecting enough outcomes.
