# Deterministic Diffusion Workflows across FLUX, ComfyUI & Cinematic Prompts

Deterministic Diffusion Workflows across FLUX, ComfyUI & Cinematic Prompts — production Agent Skills (flux-image-generation, comfyui-video-workflow, cinematic-camera-prompts, ai-video-gen-kit, image) with zero-dependency Node.js workspace baseline diagnostics.

- **Repository**: `Polygonouresurrect/flux-comfyui-video-prompts`
- **Skills**: 8 domain-native Agent Skills
- **Stacks**: C++20 / Real-Time Fixed-Timestep Simulation Engine (1), JSON / ComfyUI API Prompt Graph, Tiled VAE Decode & VideoHelperSuite Export (1), Python / Multi-Backend Diffusion Video Pipelines, Shot Continuity & FFmpeg Muxing (1), Python / PyTorch / Diffusers FLUX GPU Pipeline (1), Semantic HTML5 / Critical CSS / Core Web Vitals (1), Streaming Image Pipeline (libvips / Sharp / AVIF & WebP) (1), Swift 6 / SwiftUI / Apple Platforms (1), YAML / Declarative Cinematography Shot-List Schema & Multi-Shot Continuity Bible (1)
- **Diagnostic Runtime**: Node.js ESM built-ins only (`node:fs`, `node:path`) — zero external dependencies, zero network calls, zero subprocesses
- **License**: [MIT](./LICENSE)

## Quick Install

Install the full skill pack with the Agent Skills CLI:

```bash
npx skills add Polygonouresurrect/flux-comfyui-video-prompts
```

List available skills or install specific skills selectively:

```bash
npx skills add Polygonouresurrect/flux-comfyui-video-prompts --list
npx skills add Polygonouresurrect/flux-comfyui-video-prompts --skill flux-image-generation
npx skills add Polygonouresurrect/flux-comfyui-video-prompts --skill flux-image-generation --skill comfyui-video-workflow
```

## Skills Catalog

| # | Skill | Title | Category | Stack Profile | Diagnostic Script | Install Command |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [`flux-image-generation`](./skills/flux-image-generation/SKILL.md) | FLUX Image Generation | AI Image Generation | Python / PyTorch / Diffusers FLUX GPU Pipeline | [`check-flux-image-generation.mjs`](./skills/flux-image-generation/scripts/check-flux-image-generation.mjs) | `npx skills add Polygonouresurrect/flux-comfyui-video-prompts --skill flux-image-generation` |
| 2 | [`comfyui-video-workflow`](./skills/comfyui-video-workflow/SKILL.md) | ComfyUI Video Workflow | Diffusion Video Models | JSON / ComfyUI API Prompt Graph, Tiled VAE Decode & VideoHelperSuite Export | [`check-comfyui-video-workflow.mjs`](./skills/comfyui-video-workflow/scripts/check-comfyui-video-workflow.mjs) | `npx skills add Polygonouresurrect/flux-comfyui-video-prompts --skill comfyui-video-workflow` |
| 3 | [`cinematic-camera-prompts`](./skills/cinematic-camera-prompts/SKILL.md) | Cinematic Camera Prompts | Video Prompt Engineering | YAML / Declarative Cinematography Shot-List Schema & Multi-Shot Continuity Bible | [`check-cinematic-camera-prompts.mjs`](./skills/cinematic-camera-prompts/scripts/check-cinematic-camera-prompts.mjs) | `npx skills add Polygonouresurrect/flux-comfyui-video-prompts --skill cinematic-camera-prompts` |
| 4 | [`ai-video-gen-kit`](./skills/ai-video-gen-kit/SKILL.md) | AI Video Gen Kit | AI Video Generation | Python / Multi-Backend Diffusion Video Pipelines, Shot Continuity & FFmpeg Muxing | [`check-ai-video-gen-kit.mjs`](./skills/ai-video-gen-kit/scripts/check-ai-video-gen-kit.mjs) | `npx skills add Polygonouresurrect/flux-comfyui-video-prompts --skill ai-video-gen-kit` |
| 5 | [`image`](./skills/image/SKILL.md) | Image | AI Image Generation | Streaming Image Pipeline (libvips / Sharp / AVIF & WebP) | [`check-image.mjs`](./skills/image/scripts/check-image.mjs) | `npx skills add Polygonouresurrect/flux-comfyui-video-prompts --skill image` |
| 6 | [`ios`](./skills/ios/SKILL.md) | iOS | Apple iOS Native | Swift 6 / SwiftUI / Apple Platforms | [`check-ios.mjs`](./skills/ios/scripts/check-ios.mjs) | `npx skills add Polygonouresurrect/flux-comfyui-video-prompts --skill ios` |
| 7 | [`landing-page`](./skills/landing-page/SKILL.md) | Landing Page | Growth SEO & Marketing | Semantic HTML5 / Critical CSS / Core Web Vitals | [`check-landing-page.mjs`](./skills/landing-page/scripts/check-landing-page.mjs) | `npx skills add Polygonouresurrect/flux-comfyui-video-prompts --skill landing-page` |
| 8 | [`game-dev`](./skills/game-dev/SKILL.md) | Game Dev | Game Engines & Dev | C++20 / Real-Time Fixed-Timestep Simulation Engine | [`check-game-dev.mjs`](./skills/game-dev/scripts/check-game-dev.mjs) | `npx skills add Polygonouresurrect/flux-comfyui-video-prompts --skill game-dev` |

## Skill Summaries & References

| Skill | Summary | References |
| :--- | :--- | :--- |
| [`flux-image-generation`](./skills/flux-image-generation/SKILL.md) | Production FLUX diffusion inference architecture covering bfloat16 precision, deterministic seeded generation, multiples-of-16 dimension guards, VAE slicing/tiling, and GPU VRAM hygiene. | [Architecture](./skills/flux-image-generation/references/architecture-rules.md) · [Checklist](./skills/flux-image-generation/references/verification-checklist.md) |
| [`comfyui-video-workflow`](./skills/comfyui-video-workflow/SKILL.md) | Production headless ComfyUI video generation workflows using strict API-format JSON graphs, pinned checkpoint/sampler seeds, VRAM-safe `VAEDecodeTiled`, and deterministic VideoHelperSuite MP4 assembly. | [Architecture](./skills/comfyui-video-workflow/references/architecture-rules.md) · [Checklist](./skills/comfyui-video-workflow/references/verification-checklist.md) |
| [`cinematic-camera-prompts`](./skills/cinematic-camera-prompts/SKILL.md) | Production cinematography prompt engineering for generative video models using declarative YAML shot lists, single-axis camera grammar, physical lens/shutter optics, motivated lighting, and cross-cut continuity bibles. | [Architecture](./skills/cinematic-camera-prompts/references/architecture-rules.md) · [Checklist](./skills/cinematic-camera-prompts/references/verification-checklist.md) |
| [`ai-video-gen-kit`](./skills/ai-video-gen-kit/SKILL.md) | Production AI video generation kit orchestrating multi-shot diffusion storyboards across Wan, CogVideoX, and I2V adapters with pinned seeds, VRAM isolation, and atomic FFmpeg concat mastering. | [Architecture](./skills/ai-video-gen-kit/references/architecture-rules.md) · [Checklist](./skills/ai-video-gen-kit/references/verification-checklist.md) |
| [`image`](./skills/image/SKILL.md) | Production image processing and media pipeline patterns covering magic-byte validation, decompression-bomb pixel caps, EXIF stripping, and bounded libvips streaming. | [Architecture](./skills/image/references/architecture-rules.md) · [Checklist](./skills/image/references/verification-checklist.md) |
| [`ios`](./skills/ios/SKILL.md) | Production iOS native engineering patterns for Swift 6 strict concurrency, actor isolation, @Observable SwiftUI state, structured cancellation, and Keychain-safe networking. | [Architecture](./skills/ios/references/architecture-rules.md) · [Checklist](./skills/ios/references/verification-checklist.md) |
| [`landing-page`](./skills/landing-page/SKILL.md) | Production landing-page architecture optimizing LCP <= 2.5s, CLS <= 0.1, INP <= 200ms, semantic conversion hierarchy, progressive HTML forms, and zero-hydration static delivery. | [Architecture](./skills/landing-page/references/architecture-rules.md) · [Checklist](./skills/landing-page/references/verification-checklist.md) |
| [`game-dev`](./skills/game-dev/SKILL.md) | Production real-time game engineering patterns covering fixed-timestep physics accumulators, spiral-of-death clamping, decoupled render interpolation, and zero-allocation hot loops. | [Architecture](./skills/game-dev/references/architecture-rules.md) · [Checklist](./skills/game-dev/references/verification-checklist.md) |

## Repository Layout

Every skill lives under `skills/<slug>/` with five self-contained files:

```text
flux-comfyui-video-prompts/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── flux-image-generation/
        ├── SKILL.md
        ├── package.json
        ├── scripts/check-flux-image-generation.mjs
        └── references/
            ├── architecture-rules.md
            └── verification-checklist.md
```

## Local Verification

Every diagnostic script runs directly with Node.js (zero `npm install` required) and supports `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node --check skills/flux-image-generation/scripts/check-flux-image-generation.mjs
node skills/flux-image-generation/scripts/check-flux-image-generation.mjs --json --cwd .
node skills/flux-image-generation/scripts/check-flux-image-generation.mjs --schema --cwd .
```

## License

MIT — Copyright (c) Polygon Oures Urrect. See [LICENSE](./LICENSE).
