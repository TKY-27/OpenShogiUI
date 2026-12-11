# OpenShogiUI（OSUI）

[English](README.md)

OpenShogiUI は、[OpenShogiAI（OSAI）](https://github.com/TKY-27/OpenShogiAI) の学習済みモデルとブラウザ上で対局し、任意局面を解析できる Web アプリケーションです。対局および解析はすべて WebAssembly によりクライアント側のブラウザ内で完結し、サーバー側の推論エンジンは使用しません。

本リポジトリはフロントエンド UI と任意同意制の棋譜受付 Worker のみを収録しています。Rust 製エンジン本体、モデル形式、学習基盤、およびモデル重みの配布は [OpenShogiAI](https://github.com/TKY-27/OpenShogiAI) で管理しています。

## 主な特徴

- **定跡レス（Book-free）のブラウザ対局**: 3分 / 10分切れ負けの持ち時間設定、標準 / 高品質の探索モード、手番選択、モバイル・デスクトップ双方に最適化した盤面レイアウト、成り・駒打ち UI、投了・再対局、棋譜書き出し（既定 KIF、KI2 / CSA / USI 選択可）および診断ログのローカル保存に対応します。定跡・初手固定・外部エンジン照会は一切行いません。
- **学習モデルによる局面解析**: 任意の局面を読み込むか対局後の局面から継続し、公開モデルの探索評価値を確認できます（自動指し手は行いません）。
- **公開モデル世代の切り替え**: 審査済み公開許可リスト（`release-model.json`）に基づき、最新世代の **OSAI R4** および過去の開発世代（`C3`、`C1`、`防御強化 best1536`、`r3`、`初期 W256`）を収録しています（`C2` は `防御強化 best1536` と同一重みのため重複登録していません）。
- **ハッシュ検証済みの静的配信**: モデル重みと Wasm ランタイムはビルド時にコンテンツハッシュ付きの静的アセットとして組み込まれ、ブラウザ内で SHA-256 を検証してから初期化します。通信は選択中のモデルのみに対して発生します。
- **オプトイン方式の棋譜提供**: 本番プロファイルにおいて明示的に同意した場合のみ、OSAI R4 との初期局面からの終局棋譜を最小限の構造化レコードとして1回送信します（氏名・メールアドレス・IP アドレス・追跡識別子は一切保存せず、30日後に自動削除）。同意しない場合も全機能を利用できます。

## ローカル実行

必要環境: Node.js `>=22.13 <23`、npm `>=10 <11`。

```sh
git clone https://github.com/TKY-27/OpenShogiUI.git
cd OpenShogiUI
npm ci --ignore-scripts
npm run dev -- --host 127.0.0.1 --port 5174 --strictPort
```

起動後、`http://127.0.0.1:5174/#/match` を開きます。通常の開発サーバーは隣接する [OpenShogiAI](https://github.com/TKY-27/OpenShogiAI) チェックアウトからモデルを配信します。分離モード（`npm run dev:isolated`）および一括検証コマンド（`npm run check`）の詳細は [開発ガイド](docs/development.md) を参照してください。

## デプロイ（Cloudflare Workers）

本番環境は Cloudflare Workers Static Assets、受付 API Worker、および D1 データベース（Free プラン）で構成されます。

```sh
npm run build:cloudflare   # リリースモデルの取得・ハッシュ検証、ビルド、wrangler.deploy.jsonc 生成
npm run deploy:cloudflare  # 生成された設定によるデプロイ（Cloudflare Workers Builds が実行）
```

`build:cloudflare` は Cloudflare の Build variables から `OSAI_D1_DATABASE_ID` と `PUBLIC_SITE_URL`（および任意の `OSAI_COLLECTION_MODE`）を読み取ります。ダッシュボードでの設定手順と確認項目は [docs/deploy-cloudflare.md](docs/deploy-cloudflare.md) を参照してください。

## ドキュメント

| ドキュメント | 内容 |
| --- | --- |
| [開発ガイド](docs/development.md) | 開発サーバー、検証ゲート（`npm run check`）、モデル許可リスト、棋譜収集、ブランド資産 |
| [アーキテクチャ](ARCHITECTURE.md) / [インターフェース契約](docs/interfaces.md) | Worker 分離構成、信頼境界、`open_shogi_analysis/v1`・Wasm 通信仕様 |
| [Cloudflare 公開手順](docs/deploy-cloudflare.md) | Workers・D1・Cron Trigger・Build variables の設定および運用手順 |
| [来歴記録](PROVENANCE.md) / [ライセンス範囲](LICENSE_SCOPE.md) | リポジトリ分割の来歴、固定ランタイムハッシュ、AGPL-3.0-only の適用範囲 |
| [サードパーティ通知](THIRD_PARTY.md) / [駒素材の出典](THIRD_PARTY_ASSETS.md) | 依存パッケージの権利表記および CC BY 4.0 駒画像の帰属表示 |
| [参考文献](docs/references.md) | 参照した規格および先行資料 |

## コントリビュート

Issue および Pull Request を歓迎します。詳細は [.github/CONTRIBUTING.md](.github/CONTRIBUTING.md) を参照してください。個人保守プロジェクトのため、継続的な更新・回答期限・すべての PR のマージは保証しません。AI エージェントによる貢献は、OpenAI モデルでは Astra 以上、Claude モデルでは Opus 5.5 または Fable と同等以上のフロントエンド設計能力を持つエージェントによるものに限定します。

## ライセンス

本プロジェクト独自のソースコードは **AGPL-3.0-only**（[LICENSE](LICENSE)）の下で提供されます。生成済み AI バインディング、依存パッケージ、および CC BY 4.0 の駒画像アセットはそれぞれのライセンス条件に従います（[LICENSE_SCOPE.md](LICENSE_SCOPE.md)、[THIRD_PARTY.md](THIRD_PARTY.md)、[THIRD_PARTY_ASSETS.md](THIRD_PARTY_ASSETS.md) を参照）。モデル重みは [OpenShogiAI](https://github.com/TKY-27/OpenShogiAI) リポジトリから **CC BY 4.0** で配布されています。

作者: [TKY-27](https://github.com/TKY-27) · 連絡先: X [@ANAg2bGOD](https://x.com/ANAg2bGOD)（DM）
