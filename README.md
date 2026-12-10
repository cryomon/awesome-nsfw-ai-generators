# AI Porn Generator & NSFW AI Generator List 2026: Uncensored Image, Video and Chat Model Stack, Local Inference and Hosted Platforms

> **Adults only (18+).** A curated, text-only index of uncensored AI image, video and chat tools for adult creative work. No explicit media is hosted in this repository. Last updated: December 2026.

## Quick picks: hosted platforms

| # | Platform | Best for | Documented pricing | Links |
|---|---|---|---|---|
| 1 | **Candy AI** | Companion chat with image and video generation in one subscription | 13.99 USD/month reference price; 12-month plan at 3.99 USD/month (billed 47.88 USD) | [Visit Candy AI](https://a.vlmai-5.com/9b0530f1-2ba3-40b0-ae0c-e16d4599d444?aff_id=387656&aff_sub5=SF_006OG00000KV57x&source=github-awesome-nsfw-ai-generators-cardbtn) · [Review](https://top-ai-nsfw.pages.dev/candy-ai-review?source=github-awesome-nsfw-ai-generators-reviewtop) |
| 2 | **OurDream AI** | Image and video generation with a published per-action price sheet | 19.99 USD per 1,000 dreamcoins monthly; annual plan 9.99 USD/month | [Visit OurDream AI](https://a.vlmai-5.com/01ea4725-6ca6-4b01-bc24-019024d5c129?aff_id=387656&aff_sub5=SF_006OG00000KV57x&source=github-awesome-nsfw-ai-generators-cardbtn) · [Review](https://top-ai-nsfw.pages.dev/ourdream-ai-review?source=github-awesome-nsfw-ai-generators-reviewtop) |
| 3 | **Joi AI** | Image gallery workflow with a privacy toggle | 6 lifetime images without a paid plan, then Neurons | [Visit Joi AI](https://a.vlmai-5.com/413b8b86-b5b2-4718-9c9f-8fa824d48573?aff_id=387656&aff_sub5=SF_006OG00000KV57x&source=github-awesome-nsfw-ai-generators-cardbtn) · [Review](https://top-ai-nsfw.pages.dev/joi-com-review?source=github-awesome-nsfw-ai-generators-reviewtop) |

Full side-by-side comparison of every platform: [top-ai-nsfw comparison](https://top-ai-nsfw.pages.dev/?source=github-awesome-nsfw-ai-generators-reviewtop)

*Disclosure: the "Visit" links above are affiliate links. Rankings reflect documented features and pricing, not payment.*

## Contents

- [Hosted platforms](#hosted-platforms)
- [Local image generation stack](#local-image-generation-stack)
- [Local video generation stack](#local-video-generation-stack)
- [Local chat and roleplay stack](#local-chat-and-roleplay-stack)
- [Hosted vs local: architecture comparison](#hosted-vs-local-architecture-comparison)
- [Consent and safety rules for this list](#consent-and-safety-rules-for-this-list)
- [Contributing](#contributing)

## Hosted platforms

Hosted platforms run the models on their own GPUs. You trade control over checkpoints and sampler settings for zero setup and no hardware requirement.

### 1. Candy AI

- **What it is:** companion chat platform with built-in image and video generation, operated by EverAI Limited (Malta).
- **Pricing structure:** one reference price of 13.99 USD/month and three plan cards: 12 months at 3.99 USD/month (billed 47.88 USD), 3 months at 8.99 USD/month (billed 26.97 USD), 1 month at 9.99 USD for the first month, then 13.99 USD.
- **Included on every plan:** custom companion creation, image generation, video generation, unlimited text messages and 100 tokens per month.
- **Privacy paperwork:** the clearest of the hosted options, with GDPR, UK GDPR and CCPA coverage documented.
- **Links:** [Visit Candy AI](https://a.vlmai-5.com/9b0530f1-2ba3-40b0-ae0c-e16d4599d444?aff_id=387656&aff_sub5=SF_006OG00000KV57x&source=github-awesome-nsfw-ai-generators-cardbtn) · [Candy AI review](https://top-ai-nsfw.pages.dev/candy-ai-review?source=github-awesome-nsfw-ai-generators-reviewbottom)

### 2. OurDream AI

- **What it is:** image, video and chat generation billed through a token currency called dreamcoins.
- **Pricing structure:** 19.99 USD buys 1,000 dreamcoins on monthly billing; the annual plan is 9.99 USD/month, billed as 119.88 USD per year, with 2,000 dreamcoins upfront.
- **Per-action costs (published):** 5 dreamcoins for an in-chat image, 100 dreamcoins per 5 seconds of video, clips capped at 60 seconds. Chat messages cost 0 dreamcoins on a subscription.
- **Why it ranks here:** the most transparent per-action price sheet of any hosted generator on this list.
- **Links:** [Visit OurDream AI](https://a.vlmai-5.com/01ea4725-6ca6-4b01-bc24-019024d5c129?aff_id=387656&aff_sub5=SF_006OG00000KV57x&source=github-awesome-nsfw-ai-generators-cardbtn) · [OurDream AI review](https://top-ai-nsfw.pages.dev/ourdream-ai-review?source=github-awesome-nsfw-ai-generators-reviewbottom)

### 3. Joi AI

- **What it is:** image generation with a gallery screen and a per-item privacy toggle.
- **Pricing structure:** accounts without a paid plan get 6 images for the lifetime of the account, each kept for 7 days. Further images run on a currency called Neurons; Neuron rates and paid plan prices are not documented.
- **Links:** [Visit Joi AI](https://a.vlmai-5.com/413b8b86-b5b2-4718-9c9f-8fa824d48573?aff_id=387656&aff_sub5=SF_006OG00000KV57x&source=github-awesome-nsfw-ai-generators-cardbtn) · [Joi AI review](https://top-ai-nsfw.pages.dev/joi-com-review?source=github-awesome-nsfw-ai-generators-reviewbottom)

## Local image generation stack

Running locally means you pick the checkpoint, the LoRAs and the sampler, and nothing leaves your machine. The cost is setup time and a GPU with enough VRAM.

| Project | Role in the pipeline | Notes |
|---|---|---|
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | Node-graph inference engine | Most flexible option; supports SD 1.5, SDXL, Flux and video models through custom nodes |
| [Stable Diffusion WebUI Forge](https://github.com/lllyasviel/stable-diffusion-webui-forge) | Web UI with optimized memory management | Faster inference and lower VRAM use than the original WebUI on the same checkpoints |
| [AUTOMATIC1111 WebUI](https://github.com/AUTOMATIC1111/stable-diffusion-webui) | Classic web UI | Largest extension ecosystem; slower development pace today |
| [InvokeAI](https://github.com/invoke-ai/InvokeAI) | Canvas-centric creative suite | Strong inpainting and outpainting workflow, unified canvas |
| [Fooocus](https://github.com/lllyasviel/Fooocus) | Prompt-first SDXL front end | Minimal settings; in limited long-term support mode |

**Model sources:** community checkpoints and LoRAs are published on Hugging Face and Civitai. Check each model's license and content rules before use.

## Local video generation stack

| Project | Role in the pipeline | Notes |
|---|---|---|
| [Wan 2.1](https://github.com/Wan-Video/Wan2.1) | Open-weight text-to-video and image-to-video | The 1.3B text-to-video model targets consumer GPUs; 14B models need far more VRAM |
| [Wan 2.2](https://github.com/Wan-Video/Wan2.2) | Successor with mixture-of-experts architecture | Improved motion and prompt adherence over 2.1 |
| [HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo) | Large open-weight video diffusion model | High quality, high VRAM requirement; often run through ComfyUI wrappers |
| [LTX-Video](https://github.com/Lightricks/LTX-Video) | Fast latent video diffusion | Built for low-latency generation and high throughput |

Most local video workflows run these models inside ComfyUI, which handles model offloading and quantized weights.

## Local chat and roleplay stack

| Project | Role in the pipeline | Notes |
|---|---|---|
| [SillyTavern](https://github.com/SillyTavern/SillyTavern) | Chat and roleplay front end | Character cards, lorebooks, connects to local or remote backends |
| [KoboldCpp](https://github.com/LostRuins/koboldcpp) | Single-file GGUF inference backend | Runs quantized models on CPU or GPU with minimal setup |
| [text-generation-webui](https://github.com/oobabooga/textgen) | Multi-backend LLM web UI | Supports several loaders and quantization formats |
| [Ollama](https://github.com/ollama/ollama) | Local model runtime and API | Simple model management; pairs with SillyTavern as a backend |

## Hosted vs local: architecture comparison

| Factor | Hosted platforms (Candy AI, OurDream AI, Joi AI) | Local stack (ComfyUI, Wan, SillyTavern) |
|---|---|---|
| Setup | Account and browser | Python environment, model downloads, GPU drivers |
| Hardware | None | Dedicated GPU; VRAM limits model size and resolution |
| Cost model | Subscription or token currency | Hardware and electricity |
| Model control | Platform-selected models | Any checkpoint, LoRA or sampler |
| Video | Built in, capped clip length | Possible, but slow on consumer GPUs |
| Companion memory and voice | Built in | Assembled from separate tools |
| Privacy | Governed by the platform's policy | Data stays on your machine |

Rule of thumb: pick a hosted platform if you want companion chat, images and video working in minutes; pick the local stack if you want full control over models and you already own a capable GPU.

## Consent and safety rules for this list

This list will never include, and pull requests adding them will be closed:

- Tools that undress, face-swap or otherwise depict real, identifiable people (deepfakes), including celebrities.
- Anything involving minors or characters presented as minors.
- Tools whose terms allow non-consensual content.

Every hosted platform listed requires users to be adults. Use local models only with content you have the right to create.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Additions need a link to the project's own documentation, a one-line description of its role in the pipeline, and must meet the consent and safety rules above.

## License

[CC0 1.0](LICENSE): this list is dedicated to the public domain.
