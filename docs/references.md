# References and tools to investigate

These are starting points, not an exhaustive novelty review or a claim that any tool has been tested in this repository. Verify availability, licenses and current model support.

| Resource | Relevance |
|---|---|
| [Deforum](https://github.com/deforum/sd-webui-deforum) | Scheduled frame-by-frame image diffusion animation |
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | Interchangeable generation workflows |
| [Hugging Face Diffusers](https://github.com/huggingface/diffusers) | Local model integration and conditioning |
| [ControlNet](https://arxiv.org/abs/2302.05543) | Structured pose/edge/depth conditioning |
| [IP-Adapter](https://arxiv.org/abs/2308.06721) | Image-reference conditioning |
| [Text2Video-Zero](https://text2video-zero.github.io/) | Training-free video generation using image diffusion with temporal modifications |
| [LLM-Grounded Diffusion](https://arxiv.org/abs/2305.13655) | LLM-produced layouts for image generation |
| [LLM-Grounded Video Diffusion](https://llm-grounded-video-diffusion.github.io/) | LLM-planned motion and layouts |
| [MultiDiffusion](https://arxiv.org/abs/2302.08113) | Coordination of overlapping diffusion regions |
| [StoryDiffusion](https://arxiv.org/abs/2405.01434) | Consistent image sequences |
| [FFmpeg](https://ffmpeg.org/) | Lossless/intermediate and final video assembly |
| [RIFE](https://github.com/hzwer/ECCV2022-RIFE) | Optional frame interpolation |
| [OpenCV](https://opencv.org/) | Masks, compositing and frame analysis |

## Model candidates
Start with a capable hosted image generator supporting edits and references (e.g. GPT Image or Gemini image generation). Later investigate open-weight Stable Diffusion and FLUX-family image editing models. Check exact versions, supported dimensions, conditioning, license and pricing at implementation time. Use a current dedicated video generator as an evaluation baseline, not a dependency.

## Literature questions
Identify prior work on external scene memory, image-only sequential generation, region repair, adaptive inference routing and anime-specific animation. Establish novelty after reading methods and comparing against implementations, not solely from titles.
