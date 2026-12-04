# Vision

Build an AI-native, editable animation production system rather than a new end-to-end video model. The director thinks; image models render. Start with anime-style 2D clips and eventually pursue high-end theatrical animation.

## Principles
- Explicit persistent memory for characters, props, locations, palette, references and continuity.
- Plan a timeline before rendering, while allowing later changes.
- Render and approve frames incrementally; pause, resume, branch or extend a scene.
- Preserve accepted content; regenerate the smallest necessary region, frame or short window.
- Separate quality from cost: maximize accepted output quality under a configurable budget.
- Use the simplest viable generation method. Reuse, translate or composite pixels before invoking a model.
- Keep the rendering backend interchangeable; use a frontier image model first, cheaper workers later.
- Store intended state separately from observed output; do not silently overwrite the intended plan when a model makes a mistake.
- Treat audio, effects and visuals as independent editable tracks sharing time.

## Use cases
First: silent character actions, dialogue shots, background pans and simple effects. Motivating demonstration: reanimate a short poorly animated sequence with improved motion, timing and artwork. Use original or licensed material for public benchmarks and demos. Later: indie shorts, recurring casts, full episodes, creator-directed production and theatrical-quality shots.

## What success is not
More frames alone do not equal better animation. Artistic timing, composition, acting, line consistency and expressive motion matter. A technically smooth clip can still be poor animation. Do not claim lower cost, superior consistency or arbitrary duration until measured.

## Open decisions
How much detail should the director specify? Which references are sufficient? When should frames be independent versus dependent? Which edits require joint rendering? How should humans guide the director? These should emerge from experiments, not premature architecture commitments.
