# Flux Comfyui Video Prompts

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-Polygonouresurrect%2Fflux-comfyui-video-prompts-0A66C2?logo=github)](https://skills.sh/Polygonouresurrect/flux-comfyui-video-prompts)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/Polygonouresurrect/flux-comfyui-video-prompts)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/Polygonouresurrect/flux-comfyui-video-prompts)

Production-ready AI coding agent skills for **Flux Comfyui Video Prompts** (`flux-image-generation`, `comfyui-video-workflow`, `cinematic-camera-prompts`, `ai-video-gen-kit`, `image`, `ios`, `landing-page`, `game-dev`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install and verify workspace baseline in one command with the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx -y skills add Polygonouresurrect/flux-comfyui-video-prompts@flux-image-generation -y && node .agents/skills/flux-image-generation/scripts/check-flux-image-generation.mjs --json
```

Or install the complete repository pack and run diagnostics:

```bash
npx -y skills add Polygonouresurrect/flux-comfyui-video-prompts -y && node .agents/skills/flux-image-generation/scripts/check-flux-image-generation.mjs --json
npx -y skills add Polygonouresurrect/flux-comfyui-video-prompts --skill flux-image-generation --skill comfyui-video-workflow -y && node .agents/skills/flux-image-generation/scripts/check-flux-image-generation.mjs --json
```

## Included Skills (8)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`flux-image-generation`](./skills/flux-image-generation/SKILL.md)** | AI Image Generation | [`check-flux-image-generation.mjs`](./skills/flux-image-generation/scripts/check-flux-image-generation.mjs) | `npx -y skills add Polygonouresurrect/flux-comfyui-video-prompts@flux-image-generation -y && node .agents/skills/flux-image-generation/scripts/check-flux-image-generation.mjs --json` | Production FLUX diffusion inference architecture covering bfloat16 precision, deterministic seeded generation, mult... |
| 2 | **[`comfyui-video-workflow`](./skills/comfyui-video-workflow/SKILL.md)** | Diffusion Video Models | [`check-comfyui-video-workflow.mjs`](./skills/comfyui-video-workflow/scripts/check-comfyui-video-workflow.mjs) | `npx -y skills add Polygonouresurrect/flux-comfyui-video-prompts@comfyui-video-workflow -y && node .agents/skills/comfyui-video-workflow/scripts/check-comfyui-video-workflow.mjs --json` | Production headless ComfyUI video generation workflows using strict API-format JSON graphs, pinned checkpoint/sampl... |
| 3 | **[`cinematic-camera-prompts`](./skills/cinematic-camera-prompts/SKILL.md)** | Video Prompt Engineering | [`check-cinematic-camera-prompts.mjs`](./skills/cinematic-camera-prompts/scripts/check-cinematic-camera-prompts.mjs) | `npx -y skills add Polygonouresurrect/flux-comfyui-video-prompts@cinematic-camera-prompts -y && node .agents/skills/cinematic-camera-prompts/scripts/check-cinematic-camera-prompts.mjs --json` | Production cinematography prompt engineering for generative video models using declarative YAML shot lists, single-... |
| 4 | **[`ai-video-gen-kit`](./skills/ai-video-gen-kit/SKILL.md)** | AI Video Generation | [`check-ai-video-gen-kit.mjs`](./skills/ai-video-gen-kit/scripts/check-ai-video-gen-kit.mjs) | `npx -y skills add Polygonouresurrect/flux-comfyui-video-prompts@ai-video-gen-kit -y && node .agents/skills/ai-video-gen-kit/scripts/check-ai-video-gen-kit.mjs --json` | Production AI video generation kit orchestrating multi-shot diffusion storyboards across Wan, CogVideoX, and I2V ad... |
| 5 | **[`image`](./skills/image/SKILL.md)** | AI Image Generation | [`check-image.mjs`](./skills/image/scripts/check-image.mjs) | `npx -y skills add Polygonouresurrect/flux-comfyui-video-prompts@image -y && node .agents/skills/image/scripts/check-image.mjs --json` | Production image processing and media pipeline patterns covering magic-byte validation, decompression-bomb pixel ca... |
| 6 | **[`ios`](./skills/ios/SKILL.md)** | Apple iOS Native | [`check-ios.mjs`](./skills/ios/scripts/check-ios.mjs) | `npx -y skills add Polygonouresurrect/flux-comfyui-video-prompts@ios -y && node .agents/skills/ios/scripts/check-ios.mjs --json` | Production iOS native engineering patterns for Swift 6 strict concurrency, actor isolation, @Observable SwiftUI sta... |
| 7 | **[`landing-page`](./skills/landing-page/SKILL.md)** | Growth SEO & Marketing | [`check-landing-page.mjs`](./skills/landing-page/scripts/check-landing-page.mjs) | `npx -y skills add Polygonouresurrect/flux-comfyui-video-prompts@landing-page -y && node .agents/skills/landing-page/scripts/check-landing-page.mjs --json` | Production landing-page architecture optimizing LCP <= 2.5s, CLS <= 0.1, INP <= 200ms, semantic conversion hierarch... |
| 8 | **[`game-dev`](./skills/game-dev/SKILL.md)** | Game Engines & Dev | [`check-game-dev.mjs`](./skills/game-dev/scripts/check-game-dev.mjs) | `npx -y skills add Polygonouresurrect/flux-comfyui-video-prompts@game-dev -y && node .agents/skills/game-dev/scripts/check-game-dev.mjs --json` | Production real-time game engineering patterns covering fixed-timestep physics accumulators, spiral-of-death clampi... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/flux-image-generation/scripts/check-flux-image-generation.mjs --json
node skills/flux-image-generation/scripts/check-flux-image-generation.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
