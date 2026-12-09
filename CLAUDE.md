# Project Overview

買値記録アプリ「かいね帳」。購入した価格と店頭で見た価格（値札）を記録し、単位あたり価格で比較するクロスプラットフォームアプリ（Android / iOS / Web）。
要件・フェーズ・進捗・未決定事項は以下（`memo.md`）を参照。

@memo.md

## Tech Stack & Tooling

- **Frontend:** Expo (TypeScript)
  - Formatter / Linter: **Biome**（`npx biome check` / 自動修正 `npx biome check --write`）
  - Cloud Build: **EAS Build**（月 15 回無料枠）
- **Backend:** **Supabase**（PostgreSQL + Auth）をメインとし、Expo から直接アクセスする
  - アクセス制御は RLS で行い、全テーブルで所属する世帯のデータのみ読み書き可能にする
- **FastAPI (Python 3.12+):** サーバー側処理が必要になった段階で追加する（MVP では不使用）
  - Package / Env Manager: **uv**
  - Formatter / Linter: **Ruff**（`uv run ruff check` / `uv run ruff format`）

## Commands（Frontend: `frontend/` で実行）

- 実機（Expo Go）で起動: `npm run tunnel`（= `npx expo start --tunnel ngrok`）
  - Dev Container + WSL2 のため LAN 接続ではなく ngrok トンネルを使う（Expo アカウントへのログイン不要）。
  - 初回のみ `npm install -g @expo/ngrok` が必要。
  - 長時間起動し続けるコマンドのため、ユーザーがターミナルで実行する（停止は `Ctrl+C`）。
- Lint・フォーマット確認: `npm run lint`（= `biome check .`） / 自動修正: `npm run lint:fix`
  - Biome の設定はリポジトリルートの `biome.json`（対象は `frontend/` と `.vscode/`）。本体は `frontend/node_modules` にあり、VS Code 拡張は `.vscode/settings.json` の `biome.lsp.bin` で参照する。
- 型チェック: `npm run typecheck`（= `tsc --noEmit`）
- パッケージ追加: `npx expo install <package>`（npm install ではなくこちらを使い、SDK と互換のあるバージョンを入れる）
- 依存関係・設定の診断: `npx expo-doctor` / 非互換バージョンの修正: `npx expo install --fix`

## Expo Rules

- **Expo は SDK ごとに破壊的変更がある。記憶に頼らない。** Expo / React Native の API を使う前に、`frontend/package.json` の `expo` のメジャーバージョンを確認し、対応する公式ドキュメント（`https://docs.expo.dev/versions/v<major>.0.0/`）を参照する。索引は `https://docs.expo.dev/llms.txt`。
- ルーティングは Expo Router を使う。`frontend/src/app/` 内のファイルはすべて画面（ルート）になるため、部品・フック・ユーティリティは `src/app/` の外に置く。
- `ios/`・`android/` は自動生成される（Continuous Native Generation）。手で作成・編集せず、ネイティブの設定は `app.json` と config plugin で行う。
- Expo Go には同梱のネイティブモジュールしか含まれない。それ以外のネイティブ依存を追加すると開発用ビルド（EAS Build）が必要になるため、追加前に確認する（Working Rules 3）。
- サードパーティのライブラリより、Expo 公式のモジュールを優先する。
- 作業完了前に型チェック（`npx tsc --noEmit`）と Lint を実行する。

## Domain Rules

- 記録は 1 種類に統一し、`purchased: boolean` で購入 / 値札（見ただけ）を区別する。
  - 単価比較は両方、購入履歴・予算集計は購入のみを対象とする。
- 単価比較は記録からの導出値とし、単価をデータとして重複保持しない。
- 商品は商品マスタを参照する（同一商品判定のため、記録に商品名を自由入力の文字列で持たせない）。
- **入力のしやすさを最優先する。** よく買う商品は「数字を 1 つ入れるだけ」で記録できる設計にし、前回値・最近使った品目を初期値や候補として使う。
- 品目は `parent_id` による深さ自由の木構造とし、「未分類」を許可する。比較・集計は木の任意の階層で行えるようにする。
- 商品の種類は「量り売り」（品目単位・100g あたり価格を記録）と「パッケージ」（JAN コード付き商品・内容量は商品マスタに保持）の 2 種類。パッケージ商品も必ず品目の配下に置く。
- 産地は品目の階層に含めず、記録の属性とする。
- JAN コードは世帯の商品マスタとの照合キーとしてのみ使い、外部の商品 DB には依存しない。
- 記録・品目・商品・店舗は世帯（household）単位で所有する。記録には `household_id` と記録者の `created_by` を持たせる。
- 全ユーザーは必ず 1 つの世帯にだけ所属する（登録時に 1 人世帯を自動作成）。世帯は最大 6 人。世帯内の記録はすべて全員に公開し、抜けたメンバーの記録も世帯に残す。

## Offline Sync（モバイルのみ・自前実装）

- 入力は expo-sqlite に保存し、未送信キュー経由で Supabase に送信する。
- ID は端末側で UUID を生成し、削除は論理削除（`deleted_at`）、競合は後勝ちとする。
- 差分取得は `updated_at` 基準。
- Web はオンライン専用（オフライン対応を実装しない）。
- 同期用のライブラリ（Legend-State、PowerSync など）は導入しない。

## Monetization

将来の課金を前提に設計する（MVP では決済 SDK を組み込まない）。

- 機能の利用可否は、権限（entitlement）を判定する共通関数を経由して決める。プラン名による条件分岐を画面やロジックのあちこちに書かない。
- プラン・権限は Supabase で管理し、サーバー側を正とする。クライアントから書き換えられないよう RLS で保護する。
- 課金モデルは無料版＋サブスクリプション。記録・バーコード読み取り・単価比較・購入履歴は無料かつ件数無制限とし、家族共有などの有料機能だけを権限で制限する。広告は入れない。
- 課金は世帯単位。課金の記録はユーザーごとに持ち、「世帯内に有効な課金者がいれば有料」と導出する（世帯の有料フラグを別に保存しない）。
- 決済 SDK（RevenueCat / Stripe など）の導入は、ユーザーの明示指示があるまで行わない。

## Working Rules

1. **スコープ厳守:** 指示されたタスクの範囲だけを実装し、頼まれていない大規模リファクタリングや余計なライブラリ導入は行わない。
2. **コスト・無料枠の優先:** 初期コスト $0 の無料枠運用を前提とする。外部API呼び出しや有料サービス連携が必要な場合は、実装前に理由と無料枠内の代替案を示す。
3. **ネイティブ依存の抑制:** ネイティブモジュールの追加は EAS ビルド回数に影響するため、追加前に確認する。`eas build` はユーザーの明示指示なしに実行しない。
4. **コード品質の維持:** TypeScript / TSX は Biome、Python は Ruff の規約に沿ったコードを書く。
5. **出力スタイル:** 結論・変更ファイル・確認コマンドを簡潔に提示する。仕様が曖昧な場合は推測で進めず確認する。
6. **ドキュメントの同期:** 仕様が決まったら `memo.md` を更新し、Claude が守るべきルールに関わる場合は本ファイルも更新する（両方に書かれている項目は両方を直す）。作業の区切りで `memo.md` の「進捗」を更新する。
7. **Git:** コミットは作業ブランチを作成して行う。main への取り込み・push はユーザーが行う。
