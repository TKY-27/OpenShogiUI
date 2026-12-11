# Cloudflare 公開・運用手順（OpenShogiUI）

OpenShogiUI を Cloudflare Workers（**Workers Static Assets + 受付 API Worker + D1 Free プラン**）で公開する手順です。Pages は使用せず、Worker 名 `openshogiai`、公開 URL `https://openshogiai.<サブドメイン>.workers.dev` で構成します。

前提として、[OpenShogiAI](https://github.com/TKY-27/OpenShogiAI) の Release `models-v1`（公開モデル重み・ハッシュ定義）が公開済みであり、`release-assets.json` の固定 URL から取得可能である必要があります。GitHub 連携は `OpenShogiUI` リポジトリのみに設定します。

## 1. `workers.dev` サブドメインの確認

Cloudflare ダッシュボードの **Workers & Pages**（Overview）でアカウント共通の `workers.dev` サブドメインを確認します。公開 URL は `https://openshogiai.<サブドメイン>.workers.dev` となります（サブドメインはアカウント全体で共有されるため、既存運用がある場合は変更しないでください）。

## 2. D1 データベースの作成（`openshogiai-games`）

1. **Storage & Databases → D1 SQL database → Create database** を開き、Database name に `openshogiai-games` を指定して作成します（Free プラン、Location hint 任意）。
2. Overview に表示される **Database ID（UUID）** を控え、手順 3 の Build variable `OSAI_D1_DATABASE_ID` に設定します。
3. **Console** タブで以下のスキーマ（`worker/migrations/0001_games.sql` と同一）を実行します。

```sql
CREATE TABLE unverified_games (
  game_id TEXT PRIMARY KEY NOT NULL,
  payload_hash TEXT NOT NULL,
  record_hash TEXT NOT NULL UNIQUE,
  payload TEXT NOT NULL,
  received_at INTEGER NOT NULL,
  expires_at INTEGER NOT NULL
);
CREATE INDEX unverified_games_expiry ON unverified_games(expires_at);
```

4. 作成確認が必要な場合は `SELECT name, type FROM sqlite_master WHERE name LIKE 'unverified%' ORDER BY name;` でテーブルとインデックスを確認します。

## 3. Worker の作成とビルド設定

**Workers & Pages → Create application → Import a repository**（Workers 導線）から GitHub の `TKY-27/OpenShogiUI` を選択し、以下を設定します。

| 設定項目 | 設定値 | 備考 |
| --- | --- | --- |
| Worker name | `openshogiai` | `wrangler.jsonc` の `name` と一致必須 |
| Production branch | `main` | 非本番ブランチの Preview deployments は後述の手順 5 で無効化 |
| Root directory | 空欄 | リポジトリ直下を使用 |
| Build command | `npm run build:cloudflare` | モデル取得・SHA-256 検証・静的ビルド・`wrangler.deploy.jsonc` 生成 |
| Deploy command | `npm run deploy:cloudflare` | 生成された `wrangler.deploy.jsonc` を用いてデプロイ |

**Build variables**（Plaintext で設定可）:

| 変数名 | 設定値 | 説明 |
| --- | --- | --- |
| `OSAI_D1_DATABASE_ID` | 手順 2 の Database ID（UUID） | D1 バインディング生成に使用 |
| `PUBLIC_SITE_URL` | `https://openshogiai.<サブドメイン>.workers.dev` | canonical / OGP URL 生成およびインデックス許可に使用（未設定時は `noindex`） |
| `OSAI_COLLECTION_MODE` | 省略可（既定 `auto` / `on` / `off`） | 棋譜受付モードの明示制御（手順 6 参照） |

公開ビルド（`build:cloudflare`）では以下が自動適用されます:

- Cookie を使用しない Cloudflare Web Analytics ビーコン（`OSUI_WEB_ANALYTICS`）が HTML に 1 回注入されます（ローカル開発や通常の `npm run build` では注入されません）。
- Search Console 所有権確認ファイル `/google1d3d66820bd4068b.html` が許可リスト経由でそのまま配信され、リダイレクトなしの HTTP 200 を返します。

## 4. 初回ビルドとデプロイ

1. **Save and Deploy** を実行し、ビルドログで以下を確認します。
   - `release models ready: ... fetched into local/model-assets`
   - `Allowlist verified: 6 models; 8 components, no unregistered weights/data/source maps`
   - `generated wrangler.deploy.jsonc (worker openshogiai, collection ON)`
   - `Deployed openshogiai triggers ... openshogiai.<サブドメイン>.workers.dev`
2. Cloudflare が自動生成したビルド用 API トークンに D1 編集権限が含まれず権限エラーとなった場合は、**Settings → Builds → API token** で既定権限に `D1:Edit` を追加したトークンへ切り替えて Retry してください。

## 5. デプロイ後の設定確認

`wrangler.deploy.jsonc` から反映される設定をダッシュボード上で確認します（ダッシュボードから直接変更すると次回デプロイ時に上書きされるため、設定変更はリポジトリまたは Build variables で行います）。

- **Settings → Bindings**: D1 バインディング `DB`（`openshogiai-games`）が存在すること。
- **Settings → Variables and Secrets**: `COLLECTION_ENABLED=true`、`COLLECTION_ALLOWLIST`（`r4-c4-osai-r4`）、`COLLECTION_NOTICE_VERSION=2026-09-21-v1`、`COLLECTION_CONTACT`、`COLLECTION_MODE` が反映されていること。
- **Settings → Trigger Events → Cron Triggers**: `17 3 * * *`（毎日 UTC 03:17 / JST 12:17 に期限切れ棋譜をバッチ削除）が登録されていること。
- **Settings → Build → Branch control**: Production branch を `main` とし、**Preview deployments を OFF** に設定すること。
- **Observability / Logs**: プライバシー保護のため既定の `observability.enabled=false`（Workers Logs 無効）での運用を推奨します。

## 6. 棋譜収集モードの制御（`OSAI_COLLECTION_MODE`）

設定漏れによる誤公開を防ぎつつ、受付のみを一時停止できるよう 3 モードで制御します。

| `OSAI_COLLECTION_MODE` | `OSAI_D1_DATABASE_ID` | 挙動 |
| --- | --- | --- |
| 省略 / `auto`（既定） | 設定あり | 棋譜収集 ON でビルド・デプロイ |
| 省略 / `auto` | 未設定 | ビルドは完了するが、設定漏れ防止のため `deploy:cloudflare` がエラーで停止 |
| `on` | 設定あり | 棋譜収集 ON でビルド・デプロイ |
| `on` | 未設定 | ビルド段階で即座に失敗 |
| `off` | 設定あり | 同意ダイアログ・送信ともに無効化し `/api/games` を拒否（D1 バインディングと削除 Cron は維持し、既存データの期限切れ削除を継続） |
| `off` | 未設定 | D1 を持たない純粋な静的対局サイトとしてデプロイ |

## 7. 公開後チェックリスト

モバイル幅（390 px 前後）とデスクトップの双方で公開 URL を確認します。

- [ ] **対局（`#/match`）**: OSAI R4 を含む 6 世代が「最新 ←→ 開発初期」順に表示され、持ち時間（3分 / 10分）・探索品質・手番を選んで対局・成り/打ち・投了・再対局が正常に動作し、対局中のモデル変更が抑止されること。
- [ ] **局面解析（`#/analysis`）**: モデル別の探索スコア表示、ならびに棋譜・診断ログのローカル保存が動作すること。
- [ ] **同意拒否時の通信ゼロ**: 初回対局時の同意ダイアログで「同意しない」を選択した際、ブラウザのネットワークタブで `/api/games` への `POST` が `0` 件であること。
- [ ] **同意時の受付と削除 Cron**: 同意のうえ OSAI R4 と初期局面から投了または詰みまで指し切り受付表示を確認後、D1 Console の `SELECT game_id, received_at, expires_at FROM unverified_games;` で 1 行記録されること（対象外モデル・解析・途中離脱・時間切れ・同意撤回後は送信されないこと）。翌日 JST 12:17 以降の Cron 実行で期限切れレコードが削除されること。
- [ ] **外部連携**: OGP メタデータ表示、Search Console の所有権確認（確認 HTML が直接 200 を返すこと）、Cloudflare Web Analytics の受信、および削除窓口となる X `@ANAg2bGOD` の DM 受信設定が有効であること。

## 8. トラブルシューティングとデータ運用

| 症状 | 原因と対処 |
| --- | --- |
| ビルド時にモデル取得が 404 で失敗 | OpenShogiAI の Release `models-v1` が未公開、または URL 不一致。Release 公開状態と `release-assets.json` を確認して Retry |
| ハッシュ不一致でビルド失敗 | Release 添付ファイルと `release-assets.json` の SHA-256 が不一致。正本のハッシュを揃えて再ビルド |
| デプロイが「D1 ID を設定して」で停止 | `OSAI_D1_DATABASE_ID` 未設定。D1 の UUID を設定するか、D1 なし運用なら `OSAI_COLLECTION_MODE=off` を指定 |
| `/api/games` が HTML を返す / 全体が 404 | Deploy command が `npm run deploy:cloudflare`、Build command が `npm run build:cloudflare`、Root directory が空欄であることを確認 |

**データ取り扱い方針**:

- 受信棋譜は未検証データとして隔離保存し、保存期間 30 日経過後に日次 Cron（1 回最大 500 行 × 20 バッチ、超過分は次回以降へ繰越）で物理削除します。公開一覧 API や外部取得エンドポイントは提供しません。
- `/api/games` のレート制限（12 件/分）は Worker isolate 単位のバースト抑制であり、IP アドレスや端末識別子の保存、CAPTCHA 導入は行いません。
- 個別削除依頼は X `@ANAg2bGOD` の DM にて対局受付 ID ベースで受け付け、本人確認書類や実名の提示は求めません（なお、学習・公開済みモデル重みから特定棋譜の影響を事後的に完全消去することは保証対象外です）。
