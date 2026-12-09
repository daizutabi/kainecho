# Project Overview

買値記録アプリ「かいね帳」。購入した価格と店頭で見た価格（値札）を記録し、単位あたり価格で比較するクロスプラットフォームアプリ（Android / iOS / Web）。
要件・フェーズは `memo.md` を参照。

## Tech Stack & Tooling

- **Frontend:** Expo (TypeScript)
  - Formatter / Linter: **Biome**（`npx biome check` / 自動修正 `npx biome check --write`）
  - Cloud Build: **EAS Build**（月 15 回無料枠）
- **Backend:** **Supabase**（PostgreSQL + Auth）をメインとし、Expo から直接アクセスする
  - アクセス制御は RLS で行い、全テーブルで本人のデータのみ読み書き可能にする
- **FastAPI (Python 3.12+):** サーバー側処理が必要になった段階で追加する（MVP では不使用）
  - Package / Env Manager: **uv**
  - Formatter / Linter: **Ruff**（`uv run ruff check` / `uv run ruff format`）

## Domain Rules

- 記録は 1 種類に統一し、`purchased: boolean` で購入 / 値札（見ただけ）を区別する。
  - 単価比較は両方、購入履歴・予算集計は購入のみを対象とする。
- 単価比較は記録からの導出値とし、単価をデータとして重複保持しない。
- 商品は商品マスタを参照する（同一商品判定のため、記録に商品名を自由入力の文字列で持たせない）。

## Offline Sync（モバイルのみ・自前実装）

- 入力は expo-sqlite に保存し、未送信キュー経由で Supabase に送信する。
- ID は端末側で UUID を生成し、削除は論理削除（`deleted_at`）、競合は後勝ちとする。
- 差分取得は `updated_at` 基準。
- Web はオンライン専用（オフライン対応を実装しない）。
- 同期用のライブラリ（Legend-State、PowerSync など）は導入しない。

## Working Rules

1. **スコープ厳守:** 指示されたタスクの範囲だけを実装し、頼まれていない大規模リファクタリングや余計なライブラリ導入は行わない。
2. **コスト・無料枠の優先:** 初期コスト $0 の無料枠運用を前提とする。外部API呼び出しや有料サービス連携が必要な場合は、実装前に理由と無料枠内の代替案を示す。
3. **ネイティブ依存の抑制:** ネイティブモジュールの追加は EAS ビルド回数に影響するため、追加前に確認する。`eas build` はユーザーの明示指示なしに実行しない。
4. **コード品質の維持:** TypeScript / TSX は Biome、Python は Ruff の規約に沿ったコードを書く。
5. **出力スタイル:** 結論・変更ファイル・確認コマンドを簡潔に提示する。仕様が曖昧な場合は推測で進めず確認する。
