# AetherMD — 次世代マルチモーダル Markdown ワークスペース

**「10年後も失われない純粋な `.md` ファイル」のまま、読む・書く・考える・学ぶ体験を極限まで引き上げた次世代Markdownアプリです。**

> ## ▶ いますぐ使う
>
> - **Web版（インストール不要）**: [https://jkj7vv2nd7-lang.github.io/aethermd/src/](https://jkj7vv2nd7-lang.github.io/aethermd/src/)
> - **デスクトップ版 v1.2.0（Windows / macOS / Linux）**: [GitHub Release からダウンロード](https://github.com/jkj7vv2nd7-lang/aethermd/releases/tag/v1.2.0)
>
> ブラウザで開くだけで、Write / Outline / Board / Canvas / Graph / Base の6モードが使えます。使い方は [操作マニュアル（manual.md）](manual.md) をご覧ください。

## 主な革新機能

- **6次元マルチモーダルUI**: 同じ1つの `.md` ファイルをワンクリックで **Write（執筆）/ Outline（構造）/ Board（カンバン）/ Canvas（空間思考）/ Graph（ナレッジグラフ）/ Base（動的DB・タスク・カレンダー）** へ即時変形。
- **Base（ノーコード動的データベース＆ライブクエリ）**: 全ノートの YAML プロパティ・タグ・タスク・更新日・被リンクを自動集計し、**テーブル / カード / 統合タスク / 月間カレンダー** の 4 形式で表示。テーブル上でのステータス編集は `.md` 原文のフロントマターへ直接保存され、` ```query ` ブロックでノート内にライブクエリ表も埋め込み可能。
- **Callout（折りたたみ対応）・`[[` 補完・文脈バックリンク**: `> [!NOTE]` / `[!TIP]-` 等の Callout、`==ハイライト==`、`~~打ち消し~~`、`[[` 入力時のノート名オートコンプリート、件数付き対話型タグ一覧、被リンクの文脈抜粋＋発リンク＋未リンク言及検出を標準搭載。
- **SM-2 本格間隔反復（暗記カード）＆穴埋め（Cloze）**: `Q :: A` に加え `{{c1::答え}}` 穴埋め問題に対応。4段階評価（もう一回 / 難しい / 普通 / 簡単）で次回出題日を自動計算しローカル保存。
- **全データ JSON バックアップ / 復元**: 全ノート・設定・Canvas配置・暗記カード進捗を 1 つの JSON ファイルでワンクリック保存・復元。
- **物理演算ナレッジグラフ v2（Graph）**: クラスタ色分け・ノードサイズ比例・ホバー関連強調・ローカルグラフ切替・タグノード表示・孤立ノート切替・検索フィルタ・ドラッグ＆ズーム対応。
- **オフライン / BYOK AI アシスタント（余白AI）**: APIキー不要のローカル解析に加え、Ollama（ローカルLLM）・Gemini API・OpenAI 互換 API に接続可能。ワンクリックで「要約 / Q&Aカード生成 / 推敲提案 / 自由質問」を実行し、本文へ直接挿入できます。
- **PDF リーダー＆引用クリッパー**: ローカル PDF をアプリ内で開き、ページ番号付きの引用＆メモを `> [!QUOTE]` Callout として現在のノートへワンクリック転記。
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
公開アプリ [https://jkj7vv2nd7-lang.github.io/aethermd/src/](https://jkj7vv2nd7-lang.github.io/aethermd/src/) を開くだけで、インストール不要で全機能が動作します。手元の `src/index.html` を Chrome / Edge / Safari などで直接開いても使えます。

### デスクトップ版をダウンロードする
Windows / macOS / Linux 版は [Release v1.2.0](https://github.com/jkj7vv2nd7-lang/aethermd/releases/tag/v1.2.0) からダウンロードできます（自分でビルドする場合は次項を参照）。

### Windows / macOS / Linux デスクトップ版をビルドする
```bash
npm install
npm run build:win    # Windows: NSIS インストーラー / ポータブル EXE
npm run build:mac    # macOS: DMG / ZIP (arm64・x64)
npm run build:linux  # Linux: AppImage / deb (x64)
```
生成物は `dist/` フォルダに出力されます。各 OS 向けのビルドは対応 OS 上で実行するか、GitHub Actions（`.github/workflows/build-cross-platform.yml`）の自動ビルドを利用できます。

- **GitHub Actions でビルドする**: Actions タブから **Build Cross-Platform (Windows / macOS / Linux)** を手動実行（`workflow_dispatch`）するか、`v*` タグを push すると、Windows / macOS / Linux の各ビルドが生成されます。
- **macOS の初回起動時の注意**: 未署名ビルドのため Gatekeeper の警告が出た場合は、アプリケーションフォルダへ配置後にターミナルで `xattr -cr /Applications/AetherMD.app` を実行してから開いてください。
- **Linux の起動方法**: AppImage 版は `chmod +x AetherMD-*.AppImage` 後に実行、deb 版は `sudo apt install ./AetherMD-*.deb` でインストールできます。
