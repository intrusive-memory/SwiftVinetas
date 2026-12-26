---
type: doc
updated: 2026-12-25
---

# SwiftVinetas

**Viñetas Gráficas** — On-device storyboard and comic panel generation from text prompts via FLUX.2 on Apple Silicon.

Part of the [intrusive-memory](https://github.com/intrusive-memory) ecosystem.

## Overview

SwiftVinetas generates sequential visual panels from text descriptions using FLUX.2 Klein models running entirely on-device via MLX. It ships as both a Swift library (for integration into [Produciesta](https://produciesta.app)) and a standalone `vinetas` CLI.

### Key Features

- **Engine Abstraction** — Protocol-based `ImageGenerationEngine` with `EngineRouter` dispatcher, supporting multiple backends
- **FLUX.2 Klein 4B** — Fast generation (~26s/panel on Klein 4B) with 16 GB minimum RAM
- **PixArt-Sigma XL** — Real engine implementation via SwiftTubería pipeline (8 GB minimum, ~10s/image)
- **LoRA support** — Load style adapters in safetensors format with engine-tagged compatibility
- **Multi-image conditioning** — Up to 3 reference images for character consistency across panels
- **YAML prompt files** — Batch-generate panel sequences from structured prompt definitions
- **Memory-aware** — Automatically selects quantization and loading strategy based on available RAM
- **On-device by default** — The FLUX.2 and PixArt engines run locally on Apple Silicon; cloud models are opt-in, each behind your own API key

## Products

| Product | Kind | Links | What it is for |
|---|---|---|---|
| `SwiftVinetas` | library | `VinetasVocabulary`, Flux2Core, PixArtBackbone, Tuberia, SwiftAcervo, universal (MLX through Flux2Core) | Panel generation: `VinetasClient`, the on-device engines, the API-key-backed cloud engines, pipelines |
| `VinetasCLICore` | library | `SwiftVinetas`, plus ArgumentParser, GlosaCore, SwiftCompartido, X509 and Crypto | The `vinetas` command structs, shared by the executable and the tests |
| `vinetas` | executable | `VinetasCLICore` (and SwiftAcervo for `--help`) | The command-line tool |
| `VinetasVocabulary` | library | nothing beyond Foundation | Engine-free vocabulary: `StoryboardStyle`, `StyleSwatchPalette`, `AspectRatio`, `ModelSummary` |
| `VinetasUI` | library | `VinetasVocabulary` and SwiftUI only; no inference stack (`make verify-ui-isolation` proves it) | The SwiftUI storyboard prompt panel for macOS and iOS hosts |

A host that only edits prompts links `VinetasUI` and `VinetasVocabulary`; see the host guide, [docs/VinetasUI.md](docs/VinetasUI.md).

## Requirements

| | Minimum | Recommended |
|---|---|---|
| **macOS** | 26.0 | 26.0+ |
| **Swift** | 6.2 | 6.2+ |
| **Hardware** | Apple Silicon (M1+) | M3 Pro or later |
| **RAM** | 16 GB (Klein 4B, int4) | 32 GB (balanced loading strategy) |

## Installation

### Swift Package Manager

```swift
dependencies: [
    .package(url: "https://github.com/intrusive-memory/SwiftVinetas.git", from: "0.28.0")
]
```

Then add `"SwiftVinetas"` to your target's dependencies.

### CLI (from source)

```bash
git clone https://github.com/intrusive-memory/SwiftVinetas.git
cd SwiftVinetas
xcodebuild build -scheme vinetas -destination 'platform=macOS' -configuration Release
```

## Usage

### Library

```swift
import SwiftVinetas

// Generate a single panel (VinetasClient API)
let client = VinetasClient.shared
let image = try await client.generate(prompt: "A detective in a rain-soaked alley at night")

// With style configuration and model selection
let image = try await client.generate(
    prompt: "A detective in a rain-soaked alley at night",
    style: StyleConfig(stylePrompt: "noir comic, heavy inks, dramatic shadows"),
    model: VinetasClient.klein4B
)

// Fast preview (FLUX.2-only, 512x512, 4 steps)
let preview = try await client.preview(prompt: "A detective in a rain-soaked alley")

// Multi-panel sequence with character reference images
let panels = try await client.generateSequence(
    prompts: ["Vale enters the bar", "Vale orders a drink", "Vale spots the stranger"],
    referenceImages: [valeRefImage],
    style: StyleConfig(stylePrompt: "noir comic")
)
```

### CLI

```bash
# Generate a single panel
vinetas generate "A detective in a rain-soaked alley" --output panel.png

# Batch generate from prompt file
vinetas batch scene.yaml --output-dir ./panels/

# Storyboard a screenplay from its GLOSA <shot> directives
vinetas storyboard script.fountain --output-dir ./storyboard/
vinetas storyboard script.highland --dry-run          # print resolved prompts, generate nothing
vinetas storyboard script.fdx --model pixart-sigma --continue-on-error

# Generate one panel from a bare GLOSA 2.0 shot object (recorded in the sidecar)
vinetas generate --shot-json shot.json -o panel.png

# With LoRA style
vinetas generate "A detective" --lora comic-style.safetensors --lora-scale 0.8

# Model management
vinetas download --model klein4b
vinetas list

# Cloud models — your own API key, billed by the vendor, never Pro-gated
OPENAI_API_KEY=… vinetas generate "A detective" --model openai-gpt-image-2.5-flare
GEMINI_API_KEY=… vinetas storyboard script.fountain --model google-nano-banana-3
```

#### GLOSA 2.0 storyboards and render records

`vinetas storyboard` reads GLOSA notation 2.0 JSON shots and notation 1.0 tags, honours a shot's `ref` and `character` (references resolve against the project root, then the screenplay's folder) and resolves a relative `output` against the project root rather than the current directory. Every panel's metadata carries a `glosa` render record (`notation`, `digest`, `shot`), so a tool can tell when an image no longer matches its shot; `vinetas generate --shot-json` and `VinetasClient.generate` (via `PanelRequest.shot`) write the same record. See the [CLI Reference](docs/CLI_REFERENCE.md#vinetas-storyboard) and the [CHANGELOG](CHANGELOG.md).

### YAML Prompt File Format

```yaml
version: 1
project:
  title: "Scene 5 - The Confrontation"
  style:
    prompt: "noir comic book style, heavy inks, dramatic shadows"
    negative: "blurry, low quality, photorealistic"
    steps: 20
    guidance: 3.5
    width: 1024
    height: 1024

panels:
  - prompt: "Wide establishing shot of a rain-soaked city at night."
    seed: 42
  - prompt: "Close-up of a detective lighting a cigarette under a streetlamp."
  - prompt: "Over-the-shoulder shot looking down a dark alley."
    width: 1536
    height: 640
```

## Reference images and streams

`vinetas generate` accepts reference (conditioning) images for FLUX.2 Klein image-to-image generation. PixArt-Sigma does not support references.

```bash
# References set generation priority in the order given (first = highest priority)
vinetas generate "Vale in the rain" -r vale-front.png -r vale-side.jpg --output panel.png

# Read a single reference from stdin instead of a file
cat vale-front.png | vinetas generate "Vale in the rain" -r - --output panel.png
```

- `-r`/`--reference` is repeatable, 1–3 times; order is priority (the first reference is weighted highest).
- Accepted formats: PNG, JPEG, HEIC (anything ImageIO can decode).
- A reference larger than the model's native conditioning size is downscaled automatically; when that happens, `generate` prints one `note: reference <n> (<source>) downscaled <w>×<h> → <w'>×<h'>` line per affected reference to stderr.
- Only one `-r -` (stdin) reference is allowed per invocation — a second `-r -` is rejected.

### Streaming output (`-o -`)

```bash
vinetas generate "A detective in a rain-soaked alley" -o - > panel.png
```

- `-o -` writes a byte-pure PNG to stdout — every log line, warning, and telemetry note goes to stderr instead, so the stream is always exactly the PNG (plus its embedded metadata) and is safe to pipe directly into another tool.
- No `.json` sidecar is written for `-o -`; the metadata travels embedded in the PNG itself (see below).
- Writing to a path (`-o panel.png`) writes both the PNG *and* a `panel.json` sidecar with the same metadata.

### Embedded metadata

Every generated PNG — whether written to a path or streamed to stdout — carries its generation metadata in a `vinetas` `iTXt` chunk: prompt, composed prompt, model, engine, mode (text-to-image / image-to-image), actual seed, steps, guidance, style, negative prompt and whether it was actually applied, applied LoRAs, and one record per reference image (source, sha256, original size, effective size). Path outputs additionally get a `.json` sidecar with byte-identical contents, for tooling that would rather not parse PNG chunks.

### Staging directory (`vinetas info --print-io-dir`)

```bash
vinetas info --print-io-dir
# /Users/you/Library/Group Containers/group.intrusive-memory.models/vinetas-io
```

Prints (and creates, if missing) the absolute path to a scratch directory inside the same App Group container SwiftAcervo caches models in — a sibling of the model cache, not inside it. Use it to stage reference images or collect generated panels when a stream isn't a good fit.

**Sandbox note**: the signed, notarized `vinetas` CLI carries no Downloads-folder entitlement, so it cannot read a file a user drops in `~/Downloads` or write a panel there directly. Prefer `-r -` / `-o -` streams, or stage files through the directory `vinetas info --print-io-dir` prints.

## Models

| Model | Parameters | int4 Size | RAM Required | Speed |
|-------|-----------|-----------|-------------|-------|
| **PixArt-Sigma XL** | 0.6B | ~3.6 GB | 8 GB | ~10s/image |
| **Klein 4B** (default) | 4B | ~2.1 GB | 16 GB | ~26s/image |

Models are downloaded from HuggingFace on first use and cached in the App Group container (`group.intrusive-memory.models`) or `Application Support/SwiftAcervo/SharedModels/` as fallback. All paths are sandbox-safe for App Store distribution.

### Cloud models

Nine commercial models run side by side with the on-device engines, each behind the user's own API key: OpenAI (`openai-gpt-image-2.6-flare`, `openai-gpt-image-2.6-sunburst`, `openai-gpt-image-2.5-flare`, `openai-gpt-image-2.5-sunburst`) and Google (`google-nano-banana-3`, `google-nano-banana-2.1`, `google-gemini-3.1-flash-image`, `google-gemini-3.1-flash-lite-image`, `google-gemini-3-pro-image`). `VinetasClient` registers one `CloudImageEngine` per vendor by default; they route through `EngineRouter` like any other engine, are never Pro-gated, and need nothing downloaded.

Keys resolve from the environment first (`OPENAI_API_KEY`, `GEMINI_API_KEY`), then from the keychain item the Vinetas app writes (a shared keychain access group; the CLI itself does not hold that group yet, so from the command line use the environment variable). There is no `--api-key` flag, and no key is ever written to disk in plaintext or printed. Cloud failures map to documented exit codes (78 no key, 65 moderated, 69 vendor error). See [docs/CLI_REFERENCE.md § Models and `--model`](docs/CLI_REFERENCE.md#models-and---model) and [docs/REQUIREMENTS-CLOUD-ENGINES.md](docs/REQUIREMENTS-CLOUD-ENGINES.md).

## Telemetry

Every `vinetas` subcommand accepts `--telemetry`, which writes a JSONL trace of every cross-library handoff (engine routing, weight loads, per-step denoise, model downloads, etc.) to `~/Library/Caches/vinetas/telemetry/<timestamp>.jsonl`. The trace path is printed to stderr when the command exits.

```sh
vinetas generate "a cyberpunk diner at dusk" --telemetry
vinetas classify ./photo.jpg --telemetry
```

The trace includes the SwiftAcervo 0.17 in-flight download registry events (`inFlightDownloadRegistered` / `inFlightDownloadCleared`) for any component download that actually runs — useful for diagnosing slow first-run downloads or verifying that concurrent callers correctly deduplicate. See [docs/TELEMETRY.md](docs/TELEMETRY.md) for the full event catalogue, `jq` recipes, and how to embed `CLITelemetryBootstrap` from a host app.

## Dependencies

| Package | License | Purpose |
|---------|---------|---------|
| [flux-2-swift-mlx](https://github.com/VincentGourbin/flux-2-swift-mlx) | MIT | FLUX.2 inference pipeline |
| [SwiftTubería](https://github.com/intrusive-memory/SwiftTuberia) | MIT | Componentized diffusion pipeline protocols |
| [pixart-swift-mlx](https://github.com/intrusive-memory/pixart-swift-mlx) | MIT | PixArt-Sigma DiT model plugin |
| [SwiftAcervo](https://github.com/intrusive-memory/SwiftAcervo) | MIT | Model download and cache management |
| [Universal](https://github.com/marcprux/universal) | Apache-2.0 | YAML prompt file parsing |
| [swift-argument-parser](https://github.com/apple/swift-argument-parser) | Apache-2.0 | CLI argument parsing |

## Development

```bash
# Build library
xcodebuild build -scheme SwiftVinetas -destination 'platform=macOS'

# Build CLI
xcodebuild build -scheme vinetas -destination 'platform=macOS'

# Run tests
xcodebuild test -scheme SwiftVinetas-Package -destination 'platform=macOS'
```

### Branch Workflow

- `development` — active development
- `main` — stable releases (PRs require passing CI)

## Documentation

- [CLI Reference](docs/CLI_REFERENCE.md) — Full `vinetas` command reference: every subcommand, flag, and the reference-image/streaming behavior above
- [Learning Document](docs/LEARNING.md) — Research findings on MLX, FLUX, and the image generation ecosystem
- [Architecture](docs/ARCHITECTURE.md) — Technical design decisions and component architecture
- [V1 Library Requirements](docs/V1_REQUIREMENTS.md) — Prioritized library feature requirements
- [GUI Requirements](docs/GUI_REQUIREMENTS.md) — Host-app/GUI requirements
- [Engine Abstraction Requirements](docs/ENGINE_ABSTRACTION_REQUIREMENTS.md) — Engine protocol and multi-backend design
- [Storyboard Command Requirements](docs/REQUIREMENTS-STORYBOARD-COMMAND.md) — `vinetas storyboard`: screenplay → `<shot>` → panels
- [Reference Images Requirements](docs/REQUIREMENTS-REFERENCE-IMAGES.md) — reference images for `vinetas generate`
- [Cloud Engines Requirements](docs/REQUIREMENTS-CLOUD-ENGINES.md) — API-key-backed vendors in the library and the CLI: key resolution, shared keychain, exit codes
- [Test Analysis](docs/TEST_ANALYSIS.md) — Test-suite audit findings

## Status

**v0.30.0** — Breaking: the Black Forest Labs and Stability AI cloud vendors are removed (`CloudProvider.blackForestLabs`, `.stabilityAI`, their four models and `BFL_API_KEY` / `STABILITY_API_KEY`). Neither had been verified against its live service. Cloud generation supports OpenAI and Google. On-device FLUX.2 is unchanged.

**v0.29.0** — Nano Banana 3. `gemini-nano-banana-3` (`google-nano-banana-3`) is now Google's first cloud model: the six Vinetas ratios including the 4:1 strip, 1K/2K/4K, up to 10 reference images. Nano Banana 2.1 stays available. `make test-cloud-models` takes an optional `TEST_RUNNER_VINETAS_LIVE_MODELS` filter. SwiftAcervo floor raised to 0.26.0.

**v0.28.0** — Cloud model availability. `VinetasClient.cloudAvailability` (`CloudModelAvailability`) asks each vendor which models a key can use, caches the answer per provider for 24 hours (never storing key material), and drops a model or provider when a generation reports it gone or the key rejected. New `CloudEngineError.modelUnavailable`, `.keyRejected` and `.unsupportedAspectRatio`: a cloud request in an aspect ratio the model doesn't support is now refused before it's sent, instead of coming back a different shape (#116). The 4:1 strip on `gemini-nano-banana-2.1` and `gemini-3.1-flash-image`. CLI exit codes: a rejected key exits 78, a model the vendor no longer offers exits 69. swift-crypto 4 is accepted (`3.15.1..<5.0.0`), so SwiftVinetas can be linked beside SwiftEchada's `EchadaVoice`.

**v0.27.2** — Three new cloud models: GPT Image 2.6 Flare and Sunburst (OpenAI) and Gemini 3.1 Flash Lite Image (Google, 1K output only). The default model is unchanged.

**v0.27.1** — PixArt-Sigma generates real images again. PixArt-Sigma-XL-2-1024-MS scrambles its output away from its 1024-class training sizes (every 512×512 request came out as blocks of noise, #39); `PixArtEngine` now generates at the nearest of diffusers' 1024 resolution bins (pixart-swift-mlx 0.10.0) and resizes and center-crops to the size asked for. The GPU example test asserts Apple Vision recognizes something in each image.

**v0.27.0** — The image pipeline moves to mlx-swift 0.33. Floors: flux-2-swift-mlx 3.5.0 (lifts the exact mlx-swift 0.31.3 pin; the upstream #410 deadlock is fixed), SwiftTuberia 0.10.0, pixart-swift-mlx 0.9.0, swift-tokenizers 0.7.5, glosa-av 0.12.0, swift-argument-parser 1.8.2. CLI: key advice names the environment variable only (a key saved in the app is not visible to the CLI); `batch` warns about style and seed settings a cloud model ignores; `generate`/`batch` warn when `--aspect` is outside a cloud model's supported ratios; the log and the sidecar report the real output size and omit seed/steps/guidance a cloud model never took (`unsupportedParameters`). Known issue: PixArt-Sigma output is scrambled below 1024-class sizes (e.g. 512×512), as in 0.26.0; the 1024 model needs resolution binning, which a follow-up release adds.

**v0.26.0** — GLOSA notation 2.0 storyboards. The core `SwiftVinetas` target links `GlosaCore` (glosa-av floored at 0.9.0); `vinetas storyboard` folds shots with `GlosaScore.effectiveShots`, reads notation 2.0 JSON shots and 1.0 tags, and honours `ref`, `character` and `caption`. Every storyboard panel records `PanelMetadata.glosa` (notation, digest, and the effective shot as raw `Shot.schemaJSONData()` bytes). Relative `output` resolves against the project root. New `vinetas generate --shot-json <file|->`. SwiftCompartido floored at 7.4.0 so multi-line Fountain notes (and JSON `ref` arrays) are read. See `CHANGELOG.md` for behaviour changes.

**v0.25.0** — Reference images for cloud models, and prompt bundles. OpenAI sends up to 10 reference images through `/v1/images/edits` (multipart) and Gemini through Interactions API image blocks (up to 10, or 6 for Gemini 3 Pro); `CloudModelDescriptor.maxReferenceImages` reports each model's limit, and references are re-encoded to JPEG at ≤ 1536 px on the long edge. `PromptBundle` renders the style, frame size, aspect label and orientation, and the character and reference instructions into the vendor prompt, and is recorded in `PanelMetadata`. `PanelRequest.character` carries a character as its LoRA on-device and as its description plus reference sheets and photos in the cloud; `VinetasClient.prepare(_:characters:)` returns the `PreparedPanel` that would be sent without sending it. CLI: `vinetas generate --character` and `--dry-run` (JSON report of the resolved request), per-model reference help, `list --json` reports `maxReferenceImages`, and a note when a vendor has no native negative-prompt field. Fix: cloud requests are no longer clamped to the local GPU's buffer limit, which had shrunk every cloud render on iOS (1344×768 became 720×400). `docs/CLI_REFERENCE.md` covers all of the above.

**v0.24.0** — Model capabilities in `ModelSummary`. `ModelSummary` gains `supportsSteps`, `supportsGuidance`, `supportsSeed`, `supportsNegativePrompt` (default `true`) and `engineName` / `subtitle` (default `nil`); existing initializer calls compile unchanged, and summaries encoded by 0.22.0/0.23.0 still decode. `ModelDescriptor.summary` fills them from `CloudModelDescriptor` (vendor flags, provider short name, "vendor · price hint"). `VinetasGenerationSettingsPanel` disables and dims Steps, Guidance and Seed + Randomize when the selected model does not use them, with a note under each (`generation.stepsUnsupportedNote`, `.guidanceUnsupportedNote`, `.seedUnsupportedNote`), titles engine groups and the badge with `engineName`, and shows `subtitle` in place of size · RAM; `VinetasPromptPanel` notes when the negative prompt is ignored (`prompt.negativeUnsupportedNote`).

**v0.23.0** — Cloud engines in the library and the CLI. The API-key-backed vendors the Vinetas app shipped (OpenAI GPT Image 2.5, Google Nano Banana / Gemini image models, Black Forest Labs FLUX.2 [pro]/[flex], Stability AI Core/Ultra) move into SwiftVinetas as `Sources/SwiftVinetas/Cloud/`: `CloudProvider`, `CloudModelDescriptor`, `CloudImageEngine`, `CloudEngineError`, and the key stores (`KeychainAPIKeyStore` with a shared app↔CLI access group, new `EnvironmentAPIKeyStore` and `ChainedAPIKeyStore`, `migrateKeys`). `EngineRouter` gains `register(_:)` / `unregister(engineID:)` / `registeredEngineIDs`, and `VinetasClient.init()` registers one cloud engine per vendor by default. `vinetas generate|batch|storyboard --model <cloud-id>` run through them (never Pro-gated; unsupported flags warn; `--lora`, `-r`, `--preview` refused); `list`/`info` show key status without ever printing a key; `download` is a no-op for cloud ids; exit codes 78 / 65 / 69 for missing key / moderation / vendor error. Shared adapters retry 429/503 with back-off. `PanelMetadata.width/height` now record the produced image's size (vendors snap). Adds `CloudEngineTests`, `CloudCLITests`, and a key-gated live smoke test.

**v0.22.0** — Two new library products. `VinetasVocabulary` (`AspectRatio`, `ResolutionClamp`, `StyleConfig` moved behind a re-export shim; `StoryboardStyle` with the 19 presets, `StyleSwatchPalette`, `ModelSummary` + `ModelDescriptor.cliName`) and `VinetasUI` (the prompt panel as a reusable inspector element: `VinetasPromptPanel`, `VinetasGenerationSettingsPanel`, `VinetasStylePicker`, `VinetasPromptDraft`/`VinetasPromptComposer`, `vinetasPromptInspector`; host guide in `docs/VinetasUI.md`). Performance suites no longer run in CI (`make test-perf` locally); CI gates on ready-for-review and adds an iOS unit-test job. Depends on SwiftCompartido 7.3.0.

**v0.21.0** — Reference images and provenance metadata. `vinetas generate -r/--reference` (repeatable; `-r -` reads from stdin) conditions FLUX.2 on reference images; paths, formats and per-engine reference limits are validated before any download or model load. `-o -` streams the PNG to stdout, with all library logging kept on stderr. Every PNG now embeds its generation metadata (engine, mode, references with SHA-256 and effective size, composed prompt, applied LoRAs) as a `vinetas` iTXt chunk, mirrored to the JSON sidecar. New single-image `PanelRequest` API with references and LoRA support. `vinetas info --print-io-dir`. **Breaking:** FLUX.2 Klein 9B is removed (`VinetasModel.klein9b`, `Flux2ModelDescriptor.klein9B`, `VinetasClient.klein9B`), so Klein 4B is the only FLUX.2 model. `PanelMetadata.Mode` gains `.unknown(String)`, so an exhaustive `switch` needs a `default` case. `--strength` is deprecated and has no effect. `--preview` now honors `--seed`, `--guidance`, `--style`, `--negative`, `--lora` and `-r`.

**v0.20.1** — FLUX.2 memory gate gone via dependency floors: flux-2-swift-mlx is floored at 3.4.3, which removes the RAM-tier image-size gate — `generateWithResult` no longer throws `insufficientMemory` for oversized images, so generation runs at the requested size and genuine allocation failures surface from the generate path. 3.4.3 also quantizes incrementally (fixing a GPU watchdog timeout) and sends library logs to stderr. Also floors pixart-swift-mlx at 0.8.2, glosa-av at 0.8.1, and SwiftCompartido at 7.2.5 (SwiftTuberia 0.9.0 / SwiftAcervo 0.25.0 already latest). Adds requirements doc for reference images in `vinetas generate`.

**v0.20.0** — Pre-flight memory gate removed + Acervo env-var help: `VinetasPipeline` (`generatePanel`, `generatePanelWithCharacter`, `generateSequence`, `generateFromPromptFile`) and `ReferenceSheetGenerator.generate` no longer refuse to run when total physical RAM is below the model's static `minimumMemoryGB`; that comparison never predicted whether a given generation would fit and blocked runs that succeed. Generation proceeds unconditionally and real allocation failures surface from the load/generate path. `VinetasMemory.validate`, `VinetasClient.validateMemory(for:)`, and `Vinetas.validateMemory(for:)` remain as advisory APIs, and `CharacterTrainer` still validates before training. `vinetas --help` now interpolates SwiftAcervo's `Acervo.environmentHelp()` so `ACERVO_MODELS_DIR` / `ACERVO_APP_GROUP_ID` are discoverable. Floors SwiftTuberia at 0.9.0, which removes the matching load-time memory gate in `DiffusionPipeline.loadModels`. The dead Homebrew `formula-update` dispatch is removed from `release.yml` (the tap now reconciles on its own cron).

**v0.19.0** — Storyboard command + Pro entitlement gate: new `vinetas storyboard` turns a screenplay (`.fountain` / `.highland` / `.fdx`) into a panel sequence by resolving the GLOSA `<shot>` directives embedded in it, via glosa-av's `GlosaCore` and SwiftCompartido's screenplay parser. Character definitions gain storyboard-facing metadata so an actor stays consistent across panels. FLUX.2 backends are now gated behind a verified App Store Pro entitlement — the stored `Transaction.jwsRepresentation` is validated as an Apple-signed JWS against a pinned Apple root using swift-certificates/swift-crypto. Drops the unused `estimatedSecondsPerImage` field from `ModelDescriptor` and the engines (breaking for anyone reading it), and corrects the FLUX.2 Klein default step count from 20 to 8. Adds `ScreenplayShotsTests`, `ShotResolverTests`, `StoryboardPlanTests`, and `ProGateTests`.

**v0.18.0** — Model-level background download progress + stream multiplexer (SV-R5): per-model progress reporting for background downloads, multiplexed so several observers can consume one download's event stream.

**v0.17.0** — iOS background downloads, SwiftVinetas layer: the library-side surface for URLSession background model downloads on iOS, layered over SwiftAcervo's download registry.

**v0.16.2** — Dependency floor bump: FLUX.2 pipeline floored at flux-2-swift-mlx 3.4.0, which adds iPad memory-tier support (device-RAM-aware defaults, direct pre-quantized int4 load, VAE-tiled decode) while keeping the exact 0.31.3 mlx-swift pin that guards against the upstream #410 deadlock. Also floors SwiftTuberia at 0.7.8 and pixart-swift-mlx at 0.8.1.

**v0.16.0** — PixArt model-integrity checkpoint: `PixArtEngine.loadModel` now carries the same fail-fast `verifyIntegrity` guard already shipped for Flux2 in v0.15.8, so a PixArt model with a missing or corrupt component fails loudly at load time instead of producing garbage downstream. Adds `PixArtEngineTests` coverage for the checkpoint.

**v0.15.8** — Model-integrity checkpoint: `loadModel` now carries a fail-fast `verifyIntegrity` guard gated on marker-aware availability, so a model with a missing or corrupt component fails loudly at load time instead of producing garbage downstream. Enumerates the FLUX Klein text-encoder component (Qwen3) for integrity tracking. Floors SwiftAcervo at 0.23.0 for lossless safetensors resharding + model-integrity verification (CDN base URL is now a required per-consumer config). Adds `Flux2EngineTests` and `VinetasErrorTests` coverage.

**v0.15.4** — Engine eviction + cancellation teardown (#41): the engine router now evicts the resident engine on backend switch and tears down in-flight work on cancellation, reclaiming GPU memory between runs. Adds platform-tier aspect-ratio dimensions (macOS television resolution) and encodes SwiftTuberia 0.7.6's new `decoderDecodeComplete` resident-bytes telemetry fields. Adds `EngineEvictionTests` and `CancellationTeardownTests`.

**v0.15.3** — iOS MLX memory throttle (OPERATION PORTION CONTROL): new `VinetasMemory` helper applies an iOS-only MLX cache-limit / relaxed-memory throttle so Flux2 and PixArt generation stays within the device memory budget; `Flux2Engine` and `PixArtEngine` install the throttle before loading weights. Adds `VinetasMemoryTests`.

**v0.15.2** — SwiftAcervo 0.17 download instrumentation: richer download progress/telemetry surfaced through the SwiftAcervo 0.17 contract.

**v0.15.1** — Descriptor-keyed availability for multi-component models: availability is now keyed by component descriptor so multi-component models report correct per-component readiness.

**v0.15.0** — `VinetasModelManager` facade removed; migrated to SwiftAcervo 0.16 manifest-driven sizing. Model size/availability now derives from the published manifest rather than the removed facade.

**v0.14.0** — SwiftAcervo Flux2 migration + three-state availability API (`available` / `partial` / `unavailable`).

**v0.13.0** — Cross-library telemetry instrumentation + PixArt VAE color-cast fix.

**v0.11.0** — SwiftAcervo manifest-driven contract: model discovery and sizing move to the SwiftAcervo manifest.

**v0.10.1** — Release tooling: new `release.yml` workflow builds + uploads the canonical tarball and dispatches the Homebrew formula update on `release: published`; Makefile install/release targets reorganized so `make dist` is CI-reproducible; release upload step now passes `GITHUB_TOKEN` explicitly.

**v0.10.0** — FLUX.2 re-enabled (upstream tokenizer-collision fix); MLX reentrancy guard + memory/clock/seed hardening; PixArt garbage-image fix (now requires native 1024×1024); local sibling overrides in `Package.swift` for non-CI dev; configurable fixture prompt via `make test-fixtures PROMPT="..."`; new fixture/repro tooling. Dependency floors: flux-2-swift-mlx 3.0.1, SwiftAcervo 0.8.4, SwiftTubería 0.6.0, pixart-swift-mlx 0.5.1.

**v0.9.1** — Flux2 MACF bypass fix via SwiftTubería 0.3.5; CLI bug fixes; cross-model test suite.

**v0.9.0** — Comprehensive test suite: `VinetasCLICore` library target, unit tests for client routing, error types, CLI argument parsing, LoRA sequencing, and actor isolation; expanded GPU tests for fixed-seed determinism and memory release.

**v0.8.4** — Fix `isAvailable` always returning false on fresh app launch; bump SwiftTubería minimum to 0.2.7; add `lint` Makefile target.

**v0.8.3** — Bump SwiftTubería minimum to 0.2.6, which fixes the compiled silu op in the SDXL VAE decoder.

**v0.8.2** — Fix PixArt component registration bridge to `ComponentRegistry` so `AcervoManager.withModelAccess` can resolve short component IDs to their HuggingFace repo paths.

**v0.8.1** — Bump SwiftAcervo minimum requirement to 0.5.5 for bugfix compatibility.

**v0.8.0** — Pin all dependencies to version ranges instead of branch refs for reproducible builds.

**v0.7.3** — Fix PixArt model download: pass empty files array to Acervo and add debug logging for download operations.

**v0.7.2** — Dependency resolution fixes: all intrusive-memory dependencies now resolve from `main` branches, swift-transformers updated to 1.x across the dependency graph.

**v0.7.1** — Sandbox-safe model storage for App Store distribution. All model downloads now use App Group container with Application Support fallback. `VinetasModelManager.configureStorage()` API for path configuration. CharacterManager updated to use Application Support.

**v0.7.0** — Real PixArtEngine implementation via SwiftTubería/PixArtBackbone, runtime memory-gated engine registration, dedicated GPU test target, remote dependency URLs.

**v0.5.0** — Engine abstraction layer with `ImageGenerationEngine` protocol, `EngineRouter` dispatcher, `VinetasClient` public API, LoRA engine tagging, and deprecated compatibility shims.

**v0.4.0** — iOS 26 platform support. Core generation pipeline, character-aware generation with LoRA training, image classification (ViT-B/16), feature extraction (DINOv2), and CLI.

## License

MIT
