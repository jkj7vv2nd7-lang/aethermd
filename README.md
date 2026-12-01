# AetherMD — 次世代マルチモーダル Markdown ワークスペース

**「10年後も失われない純粋な `.md` ファイル」のまま、読む・書く・考える・学ぶ体験を極限まで引き上げた次世代Markdownアプリです。**

## 主な革新機能

- **5次元マルチモーダルUI**: 同じ1つの `.md` ファイルをワンクリックで **Write（執筆）/ Outline（構造）/ Board（カンバン）/ Canvas（空間思考）/ Graph（ナレッジグラフ）** へ即時変形。
- **日本の教科書スタイル数式・化学式**: KaTeX + mhchem により分数・平方根（√）・総和（Σ）・重積分（∬）・化学反応式（`\ce{...}`）を教科書書体で美しく描画。
- **Virtual Spacing（和欧混植・縦書き・ルビ）**: `.md` 原文を一切汚さず描画層のみで和欧間スペースを調整。`｜漢字《かんじ》` のルビや縦書きモードに対応。
- **段落インライン分岐（Ghost Drafts）**: ファイルを複製せず段落単位で複数案を保持・比較。
- **Executable & Reactive Markdown**: 表計算（`=SUM`, `=AVG`, `=COUNT`）、実行可能JSブロック（`js:run`）、Mermaid図解、SVG棒グラフ（`chart`）を内蔵。
- **解像度スライダー（Semantic Zoom）**: 「15秒要約 → 見出し＋要点 → 全文 → 用語注釈」をスライダー1本で連続伸縮。
- **双方向トランスクリュージョン＆2ペインピン留め読書**: `![[ノート名]]` の埋め込み先から元ファイルを直接編集可能。コードや図解を右ペインに固定して長文を閲覧。
- **アクティブ・リコール暗記カード（`Q :: A`）＆ AES-GCM ゼロ知識暗号化**: ノート内の `問題 :: 答え` を自動抽出して暗記学習。機密ノートは Web Crypto API (AES-GCM 256bit) でローカル暗号化。
- **ローカルフォルダ直接マウント & タイムトラベル**: File System Access API によるローカル `.md` フォルダの直接読み書き、キーストローク単位の復元、Podcast朗読、Omni-Bar (`Ctrl+K`) 搭載。

## クイックスタート

### ブラウザで使う
`src/index.html` を Chrome / Edge / Safari などで直接開くだけで、インストール不要で全機能が動作します。

### Windows EXE をビルドする
```bash
npm install
npm run build:win
```
`dist/` フォルダ内にインストーラー版（`AetherMD Setup 1.0.0.exe`）およびポータブル版（`AetherMD 1.0.0.exe`）が生成されます。GitHub Actions（`.github/workflows/build-windows.yml`）による自動ビルドにも対応しています。
