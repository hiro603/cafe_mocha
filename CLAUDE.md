# CLAUDE.md

カフェ mocha のサイト（ポートフォリオ用の架空案件）。静的 HTML + SCSS、ビルドツールなし。

## 構成

- index / about / menu / news / info / contact / privacy
- `assets/scss/` → `assets/css/`（FLOCSS × BEM。規約は web-coding スキルが正）
- `_assets-src/` — 書き出し前の素材置き場

## 開発

- 開発サーバー起動は dev スキル（sass watch + live-server）
- 納品前チェックは `/qa-scan` → `/pre-deploy`

## 注意

- ロゴ SVG は過去に base64 PNG 埋め込みで 2.88MB → 24.5KB に修正済み。Figma 書き出しの SVG はサイズを必ず確認
- 既知の残件: contact.html に rel="noopener" 欠落あり（security-audit が検出済み）
- 架空案件（納品していない）。不具合は直してよい。トップに架空案件の注記（`c-notice`）を置く
