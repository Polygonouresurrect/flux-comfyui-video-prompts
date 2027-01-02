# Flux Comfyui Video Prompts

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-Polygonouresurrect%2Fflux-comfyui-video-prompts-0A66C2?logo=github)](https://skills.sh/Polygonouresurrect/flux-comfyui-video-prompts)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/Polygonouresurrect/flux-comfyui-video-prompts)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/Polygonouresurrect/flux-comfyui-video-prompts)

Production-ready AI coding agent skills for **Flux Comfyui Video Prompts** (`ai-video-gen-kit`, `cinematic-camera-prompts`, `comfyui-video-workflow`, `flux-image-generation`, `game-dev`, `image`, `ios`, `landing-page`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install any skill with the [`skills`](https://www.npmjs.com/package/skills) CLI and run the bundled workspace baseline inspector:

```bash
npx -y skills add Polygonouresurrect/flux-comfyui-video-prompts@ai-video-gen-kit -y
node .agents/skills/ai-video-gen-kit/scripts/check-ai-video-gen-kit.mjs --json
```

Or install the complete repository pack:

```bash
npx -y skills add Polygonouresurrect/flux-comfyui-video-prompts -y
node .agents/skills/ai-video-gen-kit/scripts/check-ai-video-gen-kit.mjs --json
```

## Included Skills (8)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`ai-video-gen-kit`](./skills/ai-video-gen-kit/SKILL.md)** | AI Video Generation | [`check-ai-video-gen-kit.mjs`](./skills/ai-video-gen-kit/scripts/check-ai-video-gen-kit.mjs) | `npx -y skills add Polygonouresurrect/flux-comfyui-video-prompts@ai-video-gen-kit -y` | Production AI video generation kit orchestrating multi-shot diffusion storyboards across Wan, CogVideoX, and I2V ad... |
| 2 | **[`cinematic-camera-prompts`](./skills/cinematic-camera-prompts/SKILL.md)** | Video Prompt Engineering | [`check-cinematic-camera-prompts.mjs`](./skills/cinematic-camera-prompts/scripts/check-cinematic-camera-prompts.mjs) | `npx -y skills add Polygonouresurrect/flux-comfyui-video-prompts@cinematic-camera-prompts -y` | Production cinematography prompt engineering for generative video models using declarative YAML shot lists, single-... |
| 3 | **[`comfyui-video-workflow`](./skills/comfyui-video-workflow/SKILL.md)** | Diffusion Video Models | [`check-comfyui-video-workflow.mjs`](./skills/comfyui-video-workflow/scripts/check-comfyui-video-workflow.mjs) | `npx -y skills add Polygonouresurrect/flux-comfyui-video-prompts@comfyui-video-workflow -y` | Production headless ComfyUI video generation workflows using strict API-format JSON graphs, pinned checkpoint/sampl... |
| 4 | **[`flux-image-generation`](./skills/flux-image-generation/SKILL.md)** | AI Image Generation | [`check-flux-image-generation.mjs`](./skills/flux-image-generation/scripts/check-flux-image-generation.mjs) | `npx -y skills add Polygonouresurrect/flux-comfyui-video-prompts@flux-image-generation -y` | Production FLUX diffusion inference architecture covering bfloat16 precision, deterministic seeded generation, mult... |
| 5 | **[`game-dev`](./skills/game-dev/SKILL.md)** | Game Engines & Dev | [`check-game-dev.mjs`](./skills/game-dev/scripts/check-game-dev.mjs) | `npx -y skills add Polygonouresurrect/flux-comfyui-video-prompts@game-dev -y` | Production real-time game engineering patterns covering fixed-timestep physics accumulators, spiral-of-death clampi... |
| 6 | **[`image`](./skills/image/SKILL.md)** | AI Image Generation | [`check-image.mjs`](./skills/image/scripts/check-image.mjs) | `npx -y skills add Polygonouresurrect/flux-comfyui-video-prompts@image -y` | Production image processing and media pipeline patterns covering magic-byte validation, decompression-bomb pixel ca... |
| 7 | **[`ios`](./skills/ios/SKILL.md)** | Apple iOS Native | [`check-ios.mjs`](./skills/ios/scripts/check-ios.mjs) | `npx -y skills add Polygonouresurrect/flux-comfyui-video-prompts@ios -y` | Production iOS native engineering patterns for Swift 6 strict concurrency, actor isolation, @Observable SwiftUI sta... |
| 8 | **[`landing-page`](./skills/landing-page/SKILL.md)** | Growth SEO & Marketing | [`check-landing-page.mjs`](./skills/landing-page/scripts/check-landing-page.mjs) | `npx -y skills add Polygonouresurrect/flux-comfyui-video-prompts@landing-page -y` | Production landing-page architecture optimizing LCP <= 2.5s, CLS <= 0.1, INP <= 200ms, semantic conversion hierarch... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/ai-video-gen-kit/scripts/check-ai-video-gen-kit.mjs --json
node skills/ai-video-gen-kit/scripts/check-ai-video-gen-kit.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
