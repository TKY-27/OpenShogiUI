# Architecture

OpenShogiUI is a static React application with isolated Worker and local-data paths:

```text
React Browser Play
  -> shared GameTimeline / AnalysisSessionController
  -> bounded EngineWorkerClient messages
  -> play module Worker (canonical live game and move search)
  -> analysis module Worker (displayed-position continuous analysis)
  -> generated JavaScript binding
  -> pinned OpenShogiAI WebAssembly module

analysis updates
  -> full versioned protocol identity
  -> live display (no persisted summary preload)

local arena JSON
  -> closed report validator
  -> Evaluation Lab presentation
```

The main thread owns routes, localization, controls, and rendering. `GameTimeline` keeps snapshots, move sources, clocks, move times, history selection, and redo entries aligned as a single state value across play routes. `AnalysisSessionController` owns continuous-analysis generations, cache admission, display throttling, cancellation, and recovery. Each `EngineWorkerClient` owns one Worker and one engine instance: the play Worker runs the canonical live game and move search, while the analysis Worker runs resumable analysis for the displayed live or historical SFEN. Selected model bytes load into both Workers. Opening-book requests are rejected at the Worker boundary. Physical Worker restarts reconstruct exclusively from the canonical initial SFEN and bounded move list before restoring retained local artifacts.

Continuous analysis uses `open_shogi_analysis/v1` start, bounded step, and stop events. A monotonic session generation rejects stale updates, and any Worker failure follows a single recovery path: replace the Worker, restore the selected position and model, and start a fresh logical session. Browser Play neither reads nor writes persisted analysis summaries, and its analysis Worker never supplies prior analysis to move search.

## Repository Boundary

- UI source lives under `src/`; static assets and HTTP headers live under `public/`.
- The sole generated AI interface is the four-file snapshot under `src/generated/`, imported exclusively by `src/engine.worker.ts`.
- Engine implementation, training, data acquisition, model export, and native CLI tooling live in the separate [OpenShogiAI](https://github.com/TKY-27/OpenShogiAI) repository. Builds never import source across repository roots; `npm run integration:ai` verifies byte identity against an adjacent AI checkout.
- Bundled piece artwork is isolated under `public/pieces/standard/` with independent per-file SHA-256, creator, and license records (`THIRD_PARTY_ASSETS.md`).

## Trust Boundaries

Model bytes, report JSON, SFEN strings, and generated-interface payloads are treated as untrusted inputs and validated against closed schemas with explicit size, count, numeric, and enum bounds inside the Worker before crossing to the UI. Cache hits revalidate against the active request identity.

The application has no user accounts, remote model fetches, payment flows, or camera/microphone/geolocation access. Local and plain builds include zero analytics or outbound network requests; the Cloudflare production profile optionally injects Cloudflare's cookie-free Web Analytics beacon (`OSUI_WEB_ANALYTICS`) and enables the consent-gated, same-origin game-submission `POST /api/games` endpoint documented in [docs/development.md](docs/development.md).
