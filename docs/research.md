# Research questions and evaluation

## Main hypothesis
An external LLM-generated scene representation plus visual references can improve temporal consistency and controllability of sequential image generation without modifying model weights or relying on a dedicated video generation model.

## Questions
1. Which context is useful: textual descriptions, coordinates, joint angles, reference images, previous/next frames, masks, palette or preservation constraints?
2. Does persistent original reference reduce accumulated drift relative to previous-frame-only editing?
3. Does explicit state improve pose accuracy, temporal coherence and repairability?
4. Does selective regional editing reduce cost without seams or flicker?
5. Can adaptive routing improve quality at fixed cost versus one model or best-of-N sampling?
6. How does quality, latency and cost scale with scene duration, motion complexity and number of characters?
7. Can audio-first planning improve synchronized animation later?

## Controlled comparisons
Use identical shot plans, model/version, frame count, resolution and comparable attempt budgets. Repeat across multiple prompts and runs; record randomness when exposed. Start with A: independent basic text, B: detailed text, C: previous frame, D: original + previous frame, E: D + explicit scene state. Split textual versus numeric context into separate ablations. Later compare regional repair, adaptive routing and dedicated video generation baselines. Compare cost-matched and quality-matched results separately.

## Metrics
- Character identity and line-art/palette stability: human paired ratings and suitable visual embeddings (validate for anime).
- Pose/trajectory accuracy: manually labeled landmarks or a validated pose detector, with error normalized by frame dimensions.
- Temporal consistency: inspect flicker, motion-compensated differences and drift; do not penalize intended motion or stylistic impact frames.
- Background preservation: exact pixel change outside intended mask where applicable.
- Motion quality: blinded human assessment of timing, naturalness and visual clarity.
- Editability: success rate, unintended changes, correction latency and cost per accepted repair.
- Economics: actual billed cost, GPU time, peak memory, total wall time, retries, input tokens and rejected frames.

Keep raw and interpolated results separate; interpolation can mask errors or create new ones. Record failures and avoid selecting only successful clips. Treat numerical instructions as hypotheses, not proven controls.

## Reproducibility
Per run save model/provider/version, date, prompts, references, state schema revision, generation settings, accepted/rejected outputs, human judgments and cost. Hosted models may not expose seeds or remain reproducible; report that limitation. Use rights-cleared benchmark assets. No results are claimed yet.
