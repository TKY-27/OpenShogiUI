# OpenShogiUI (OSUI)

[日本語](README.ja.md)

OpenShogiUI is the browser application for playing shogi against and analyzing positions with the learned models of [OpenShogiAI (OSAI)](https://github.com/TKY-27/OpenShogiAI). Matches and analysis execute entirely client-side via WebAssembly with no server-side engine.

This repository contains the web frontend and optional game-collection Cloudflare Worker only. The Rust engine, model container formats, training pipeline, and weight releases live in [OpenShogiAI](https://github.com/TKY-27/OpenShogiAI).

## Capabilities

- **Book-free browser play**: 3-minute and 10-minute sudden-death clocks, standard and high-quality search budgets, side selection, mobile and desktop board layouts, promotion/drop controls, resignation and rematch, kifu export (KIF default; KI2 / CSA / USI selectable), and local diagnostics export. No opening books, fixed first moves, or remote engines are used.
- **Learned position analysis**: load any position or continue from a game and run bounded search with any published model without automatic move execution.
- **Published model generations**: ships the reviewed `release-model.json` allowlist covering **OSAI R4** (newest generation) and earlier development generations (`C3`, `C1`, `defense best1536`, `r3`, `initial W256`; `C2` aliases the identical `defense best1536` weights and is not duplicated).
- **Content-addressed static delivery**: model weights and the Wasm runtime are bundled at build time under content-hashed paths and verified by SHA-256 in the browser before instantiation; only the selected model is fetched.
- **Opt-in game collection**: in the Cloudflare production profile, finished games from the initial position against OSAI R4 can be submitted once with explicit consent as a minimal structured record (no names, email, IP address, or tracking identifiers; 30-day automatic purge). Declining keeps every feature enabled.

## Local Development

Requirements: Node.js `>=22.13 <23`, npm `>=10 <11`.

```sh
git clone https://github.com/TKY-27/OpenShogiUI.git
cd OpenShogiUI
npm ci --ignore-scripts
npm run dev -- --host 127.0.0.1 --port 5174 --strictPort
```

Open `http://127.0.0.1:5174/#/match`. Standard development mode serves local model artifacts from an adjacent [OpenShogiAI](https://github.com/TKY-27/OpenShogiAI) checkout; see [docs/development.md](docs/development.md) for isolated mode (`npm run dev:isolated`) and the full verification gate (`npm run check`).

## Deployment (Cloudflare Workers)

Production runs on Cloudflare Workers Static Assets paired with a lightweight submission Worker and D1 database (Free tier):

```sh
npm run build:cloudflare   # fetch & hash-verify release models, build assets, emit wrangler.deploy.jsonc
npm run deploy:cloudflare  # deploy generated config (executed by Cloudflare Workers Builds)
```

`build:cloudflare` reads `OSAI_D1_DATABASE_ID` and `PUBLIC_SITE_URL` from Cloudflare Build variables (plus optional `OSAI_COLLECTION_MODE`). Full dashboard setup and verification steps are in [docs/deploy-cloudflare.md](docs/deploy-cloudflare.md).

## Documentation

| Document | Scope |
| --- | --- |
| [Development guide](docs/development.md) | Dev server modes, `npm run check`, model allowlist, game collection, and brand assets |
| [Architecture](ARCHITECTURE.md) / [Interfaces](docs/interfaces.md) | Worker isolation, trust boundaries, and `open_shogi_analysis/v1` / Wasm contracts |
| [Cloudflare deployment](docs/deploy-cloudflare.md) | End-to-end Workers, D1, Cron Trigger, and Build variable configuration |
| [Provenance](PROVENANCE.md) / [License scope](LICENSE_SCOPE.md) | Clean-split repository lineage, pinned runtime digests, and AGPL-3.0-only scope |
| [Third-party notices](THIRD_PARTY.md) / [Asset attribution](THIRD_PARTY_ASSETS.md) | Dependency licenses and CC BY 4.0 shogi piece artwork attribution |
| [References](docs/references.md) | Standards and prior art consulted |

## Contributing

Issues and pull requests are welcome; see [.github/CONTRIBUTING.md](.github/CONTRIBUTING.md). Because this is a solo-maintainer project, continuous updates, response schedules, and merging of every pull request are not guaranteed. AI-generated contributions are accepted only when produced by agents with frontend design capabilities equivalent to or exceeding Astra for OpenAI models, or Opus 5.5 or Fable for Claude models.

## License

Project-owned source is licensed under **AGPL-3.0-only** ([LICENSE](LICENSE)). Generated AI bindings, dependencies, and CC BY 4.0 piece artwork retain their own terms; see [LICENSE_SCOPE.md](LICENSE_SCOPE.md), [THIRD_PARTY.md](THIRD_PARTY.md), and [THIRD_PARTY_ASSETS.md](THIRD_PARTY_ASSETS.md). Model weights are distributed by [OpenShogiAI](https://github.com/TKY-27/OpenShogiAI) under **CC BY 4.0**.

Maintained by [TKY-27](https://github.com/TKY-27) · Contact: X [@ANAg2bGOD](https://x.com/ANAg2bGOD) (DM).
