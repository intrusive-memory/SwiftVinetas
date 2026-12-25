---
type: doc
updated: 2026-12-25
---

# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.30.0] - 2026-12-25

### Removed

- **Breaking:** the Black Forest Labs and Stability AI cloud vendors: `CloudProvider.blackForestLabs` and `.stabilityAI`, their four models (`bfl-flux-2-pro`, `bfl-flux-2-flex`, `stability-core`, `stability-ultra`), their HTTP adapters and the `BFL_API_KEY` and `STABILITY_API_KEY` variables. Neither adapter had ever run against its live service, and the Vinetas app shipped them switched off. A storyboard that names one of these models now gets the unknown-model error. The code is in the history before this change.

## [0.29.0] - 2026-12-11

### Added

- Cloud model `gemini-nano-banana-3` (Google, `google-nano-banana-3`): first in `CloudProvider.google.models`, in `CloudModelDescriptor` and `ModelSummary.cloud` (now thirteen). The six Vinetas ratios including the 4:1 strip, 1K/2K/4K, up to 10 reference images. Google's new 1:4, 8:1 and 1:8 ratios and its 8K tier are not offered: `AspectRatio` has no such cases and Vinetas never asks for more than 4K.
- `gemini-nano-banana-2.1` stays available, so existing storyboard files that name it still resolve.
- `make test-cloud-models` takes an optional `TEST_RUNNER_VINETAS_LIVE_MODELS` (comma-separated vendor model IDs) to bill only the models named. The live test checks Nano Banana 3 against its own 1K size table.

### Changed

- SwiftAcervo floor raised to 0.26.0.

## [0.28.0] - 2026-11-28

### Added

- The 4:1 strip for `gemini-nano-banana-2.1` and `gemini-3.1-flash-image`, the two Google models that document it (1K = 2048×512), in `CloudModelDescriptor` and `ModelSummary.cloud`. `GeminiImageClient` sends `"4:1"`. `gemini-3-pro-image`, `gemini-3.1-flash-lite-image` and the OpenAI models (3:1 limit) stay without it.
- `docs/CLOUD_MODEL_SIZES.md`: the vendor size reference (supported ratios, size tiers and pixel sizes per cloud model).
- `CloudEngineError.modelUnavailable(provider:modelID:reason:)` and `.keyRejected(provider:reason:)`: vendor responses that mean a model is gone or the key is refused are classified per vendor, never retried, and thrown unwrapped. The vendor's message is kept for `modelUnavailable` only.
- Vendor model listings: each adapter can ask its vendor which models a key can use (OpenAI and Google list models; Black Forest Labs and Stability AI check the key through their credit endpoints).
- `CloudModelAvailability`, reachable as `VinetasClient.cloudAvailability`: per-provider `CloudAvailabilitySnapshot`s with `snapshot(for:)`, `refresh(_:force:)`, `availableModels()`, `isAvailable(_:)` and an `updates` stream. Snapshots are cached for 24 hours, invalidated by a key change, kept on disk without any key material, bounded to 40 seconds per check, and backed off for 5 minutes after a failure.
- A generation that fails with `modelUnavailable` removes the model from the provider's snapshot, and one that fails with `keyRejected` marks the snapshot `.keyRejected`; each publishes one update and the original error is still thrown. `CloudImageEngine.setCloudErrorHandler(_:)` exposes the hook.
- Smart expiry for availability snapshots: a snapshot records the raw vendor model IDs and a digest of the catalog (`CloudProvider.models`) of the build that wrote it. A snapshot written by a build with a different catalog is re-mapped through the reader's own model table until the next check, so adding, removing or re-aliasing a model needs no other edit. The on-disk store is now schema version 2; files with another version are ignored, not deleted.
- Offline acceptance tests (`CloudModelAcceptanceTests`) over every OpenAI and Google model in `CloudModelDescriptor.all`: model field, request size per supported ratio, no unsupported parameter sent, reference limit, and the 4:1 strip. A model added to the catalog is covered automatically.
- `make test-cloud-models` and the `SwiftVinetasCloudLiveTests` target: live acceptance checks (listed, every ratio, reference limit, error classification) for the 2.6 and Flash Lite models. They make paid vendor calls, run only when `VINETAS_LIVE_CLOUD_TESTS=1` (the target sets it), read keys only through `ChainedAPIKeyStore.default`, are skipped by `make test` and `make test-ios`, and are never run in CI. Results go to `docs/cloud-model-acceptance.md`.

### Fixed

- `CloudImageEngine` now refuses an aspect ratio outside the model's `supportedAspectRatios` before any request, with the new `CloudEngineError.unsupportedAspectRatio(modelID:requested:supported:)` (the CLI maps it to the validation exit code). Before, OpenAI fell back to size `auto` and Google snapped to 21:9, so the request was sent and returned a different shape than asked for. The requested ratio is the nearest Vinetas ratio to the request's width and height, so sizes near a supported ratio still go through. Fixes #116.
- A provider whose key the vendor rejected no longer offers any models, and a vendor listing that was already in flight when a key changed or was rejected can no longer undo that invalidation when it finishes.

### Changed

- `swift-crypto` is now required as `"3.15.1"..<"5.0.0"` (was `from: "3.15.1"`, which stopped at 4.0.0). A package that links SwiftVinetas beside mlx-audio-swift 0.10 (SwiftEchada's `EchadaVoice`), which needs swift-crypto 4.5.0 or later, failed to resolve before. swift-certificates 1.21 already accepts swift-crypto below 6.0.0. Only `VinetasCLICore` imports swift-crypto (`P256.Signing`, whose API 4.x keeps); the `SwiftVinetas` library uses CryptoKit.
- `vinetas` exit codes: a rejected API key exits 78 (`EX_CONFIG`), like a missing key; a model the vendor no longer offers, or the key can't use, exits 69 (`EX_UNAVAILABLE`).

## [0.27.2] - 2026-11-26

### Added

- Cloud models `gpt-image-2.6-flare` and `gpt-image-2.6-sunburst` (OpenAI, listed before their 2.5 counterparts) and `gemini-3.1-flash-lite-image` (Google, after `gemini-3.1-flash-image`), in `CloudModelDescriptor`, `CloudProvider.models` and `ModelSummary.cloud` (now twelve). The default model is unchanged.

### Fixed

- `gemini-3.1-flash-lite-image` supports only 1K output, so `GeminiImageClient` always sends `image_size` `1K` for it instead of `2K`/`4K` for larger panels.

## [0.27.1] - 2026-11-22

### Fixed

- PixArt-Sigma produced blocks of noise at 512×512 and other sizes away from its 1024-class training sizes (#39). `PixArtEngine` now generates at the nearest diffusers `ASPECT_RATIO_1024_BIN` size (`PixArtDiTConfiguration.binnedResolution`, pixart-swift-mlx 0.10.0) and resizes and center-crops to the requested size, as diffusers' `PixArtSigmaPipeline` does.

### Changed

- pixart-swift-mlx floor 0.10.0.
- The GPU example test fails when Apple Vision recognizes nothing in a generated image.

## [0.27.0] - 2026-11-22

### Changed

- The image pipeline moves to mlx-swift 0.33: flux-2-swift-mlx floor 3.5.0 (no longer pins mlx-swift exactly to 0.31.3), SwiftTuberia 0.10.0, pixart-swift-mlx 0.9.0, swift-tokenizers 0.7.5.
- glosa-av floor 0.12.0; swift-argument-parser 1.8.2.
- CLI: cloud key advice names the environment variable only (help, `info`, `download`, exit 78 and 401 errors).
- CLI: the sidecar records `vendorModelID` and omits seed, steps and guidance a cloud model never took (listed in `unsupportedParameters`).

### Fixed

- `vinetas batch` warns about `style.steps`, `guidance`, `negative` and panel seeds that a cloud model ignores, and no longer prints a fake seed.
- `vinetas generate`/`batch` warn up front when `--aspect` is outside a cloud model's supported ratios.
- `vinetas generate` logs the real output size for cloud models.

### Known issues

- PixArt-Sigma generation is scrambled below 1024-class sizes such as 512×512, as in 0.26.0 (#39). The 1024 model needs resolution binning; a follow-up release adds it.

## [0.26.0] - 2026-10-20

### Changed

- **SwiftCompartido floor raised to 7.4.0.** Fountain notes may now span lines and contain `]`, so `vinetas storyboard` reads GLOSA notation 2.0 shots written in their canonical multi-line form, including `ref` arrays. Earlier SwiftCompartido versions silently dropped them.
- glosa-av floor raised to 0.9.0; the core `SwiftVinetas` target now links `GlosaCore`
  (`VinetasVocabulary` and `VinetasUI` still do not).
- `vinetas storyboard` folds shots with `GlosaScore.effectiveShots`, so the fold is the same
  everywhere. Notation 2.0 JSON shots and notation 1.0 tags are both read through `GlosaParser`.
  Three behaviour changes follow from it:
  - `output` is no longer inherited from a defaults shot (an inherited `output` made every later
    panel overwrite one file).
  - `ref`, `character` and `caption` are now honoured; they were silently dropped before.
  - A whitespace-only `prompt` is now a per-panel error (it obeys `--continue-on-error`); it used
    to be treated as a defaults shot.
- A relative `output` in a storyboard now resolves against the project root (the nearest
  ancestor of the screenplay holding `PROJECT.md`), else the screenplay's folder. It never
  resolves against the current directory and is no longer placed under `--output-dir`.
  `--output-dir` still places shots that have no `output`. If the target folder is not writable
  (for example, in the sandboxed app CLI) the panel fails with the path and the remedy instead of
  falling back to the current directory.
- `vinetas generate`: `Generate.model` and `Generate.loraScale` are now optional on the public CLI
  struct (so `--shot-json` can detect explicit flags). Runtime defaults (`klein4b`, `0.8`) are
  unchanged.
- Source compatibility: `VinetasPromptComposer` is now generic,
  `VinetasPromptComposer<StatusSection: View>`. Call sites that use the existing initializer are
  unchanged, but code that names the type explicitly (stored properties, type annotations) must
  now write `VinetasPromptComposer<EmptyView>`.

### Added

- `PanelMetadata.glosa` (`notation`, `digest`, `shot`): the render record of a panel made from a
  GLOSA shot. `shot` is the effective shot as a bare schema JSON object (decode with
  `Shot(schemaJSONData:)` or `GlosaRecord.decodedShot()`). Written for every storyboard panel, by
  `vinetas generate --shot-json`, and by `VinetasClient.generate` when `PanelRequest.shot` is set.
  Sidecars written before this release still decode. glosa-av writes seeds above 2^53-1 as
  decimal strings.
- `PanelRequest.shot` (optional).
- `vinetas generate --shot-json <file|->`: a bare GLOSA 2.0 shot object supplies the generation
  parameters. It cannot be combined with the prompt argument or other generation flags.
- Storyboard `ref` and `character`: `ref` entries resolve by four rules (absolute path, project
  root / screenplay folder, `characters/<NAME>/` in the project root, Vinetas character slug) and
  become the panel's references; `character` is loaded through `CharacterManager`. A reference
  count over the model's limit fails the panel with `referencesUnsupported` or
  `tooManyReferences` before any vendor call.
- `ModelSummary`: the nine cloud models, `isCloud`, `maxReferenceImages`, `ModelSummary.cloud` and
  `ModelSummary.allIncludingCloud`. `ModelSummary.all` is unchanged (on-device models only);
  `named(cli:)` searches all of them. New `Flux2ModelDescriptor.engineMaxReferenceImages`.
- `VinetasPromptDraft.references` and `VinetasPromptDraft.character` (Codable, defaulted).
- `VinetasPromptComposer`: `showsReferenceControls` (default `false`, so existing hosts are
  unchanged) and a `statusSection` view builder.

### Removed

- `ShotResolver` and its tests; the fold now lives in GlosaCore.

### Known issues

- glosa-av follow-up: a whitespace-only `prompt` should be treated as empty upstream. Until then
  `vinetas storyboard` reports it as a per-panel error.

[Unreleased]: https://github.com/intrusive-memory/SwiftVinetas/compare/v0.30.0...HEAD
[0.30.0]: https://github.com/intrusive-memory/SwiftVinetas/compare/v0.29.0...v0.30.0
[0.29.0]: https://github.com/intrusive-memory/SwiftVinetas/compare/v0.28.0...v0.29.0
[0.28.0]: https://github.com/intrusive-memory/SwiftVinetas/compare/v0.27.2...v0.28.0
[0.27.2]: https://github.com/intrusive-memory/SwiftVinetas/compare/v0.27.1...v0.27.2
[0.26.0]: https://github.com/intrusive-memory/SwiftVinetas/compare/v0.25.0...v0.26.0
