# Image2Vid

An experimental AI-native animation pipeline that creates editable video from ordinary image generation and editing models, directed by a reasoning LLM. The initial focus is 2D anime-style animation; the long-term aspiration is theatrical-quality animated production.

**Status:** ideation and proof-of-concept planning. No working generation pipeline or benchmark results are claimed.

## Core idea

Separate planning from rendering. A powerful multimodal LLM defines characters, visual references, persistent scene state, motion, camera and background changes, and frame-specific instructions. Image generators render the planned states one frame at a time. Accepted frames and their provenance are saved. A critic (initially a human or the director) can request selective regeneration. Ordinary video assembly converts the sequence into a clip; a dedicated video generation model is not required by the proposed architecture.

Later, route generation tasks to models of different capabilities and costs, reuse unchanged pixels or layers, and repair regions instead of entire frames.

## Why anime first?

Stylized characters, held poses, reusable backgrounds and variable drawing cadence make anime a sensible experimental domain. High-quality line art, expressive acting, choreography and effects are still difficult. Anime film quality is a long-term aspiration, not an MVP requirement.

## Start here

- [Vision and principles](docs/vision.md)
- [Proposed architecture and scene state](docs/architecture.md)
- [Prototype and development roadmap](docs/roadmap.md)
- [Research questions and evaluation](docs/research.md)
- [Model routing and economics](docs/routing-and-cost.md)
- [Audio and production timeline](docs/audio.md)
- [References and existing tools](docs/references.md)
- [First experiment protocol](experiments/001-arm-motion/README.md)

## Immediate next step

Use an existing capable image generator and reasoning LLM to produce a short, silent, single-character animation. Preserve an original reference, plan all frame states, generate sequentially, log failures and assemble the clip. Learn what context is necessary before building infrastructure or training models.

## Boundaries

No custom training, 3D engine, distributed infrastructure or audio generation is required for the first experiment. Use original or appropriately licensed assets for public demonstrations; reanimation of copyrighted anime is a motivating private experiment, not an assumption of distribution rights. Never commit API keys, private assets or proprietary work.
