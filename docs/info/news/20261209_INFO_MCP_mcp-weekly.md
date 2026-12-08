作成日: 2026-12-09 / STATUS: INFO / TOPIC: MCP / 対象期間: 2026-12-02〜2026-12-09

# MCP（Model Context Protocol）週次動向 2026-12-09

> MCP（Model Context Protocol）＝AIアプリと外部ツール・データをつなぐ共通の接続規格。

## 📌 今週のハイライト

- **公式サーバ集 servers v2.7.0（12/5）で、セキュリティ修正32件**（Critical 5・High 11・Medium 9・Low 7）。特に `mcp-server-git`（Git操作用MCPサーバ）に集中。**利用中の方は更新を推奨**。
- **TypeScript SDK 2.5.0（12/8）**：OpenTelemetry（動作の計測・追跡の標準）の任意対応、拡張機構（extensions）、ログ出力の差し替えが追加。
- **公式レジストリ v1.8.22／v1.8.23（12/6）**：登録時に「パッケージ・リモートURL・Webサイトのいずれか」を必須化。
- 仕様本体の変更は無し（ドキュメント整備のみ）。

## 📐 仕様・公式の動き

**仕様リポジトリ（modelcontextprotocol/modelcontextprotocol）**：コミット10件、リリースなし。仕様の変更・破壊的変更は見当たらず。
- 拡張機能の対応クライアント表を拡充（agentgateway、Hermes Agent、OpenClaw、Eve など追加、Postman・fast-agent の対応状況更新）。前週からの続報。
- 認可チュートリアルで「不透明トークン（中身を読めない文字列のトークン）」の検証方法を明確化。
- 元メンテナの名誉職（emeritus）移行など運営面の更新。

**TypeScript SDK 2.5.0（12/8）**
- 新機能：①拡張機構 `extensions`（独自の機能宣言・メソッド・ミドルウェアを追加。実験的で今後変更の可能性）、②OpenTelemetry（`openTelemetry: true` で有効化。標準は無効）、③`logger` オプション（SDKのログを自前のロガーへ）、④ツール結果の型チェック支援。
- **アップグレード時の注意**：
  - `@opentelemetry/api` が新しい依存関係として追加（テレメトリは有効化しない限り動作しない）。
  - ツール結果が `structuredContent` のみで `content` が無い場合、JSON文字列のテキストが自動で付く（従来動作は `content: []` を返す）。
  - `x-mcp-header` 引数の検証が厳格化（オブジェクト・配列などは 400 / -32020 で拒否）。
  - JSONスキーマ検証（Ajv）の `$id`／`$ref` 解釈が厳しくなり、一部の不正なURIは拒否。
- 開発者がやること：サーバを自作している場合、テストを回して上記3点（自動テキスト付与・ヘッダー検証・スキーマ参照）に影響がないか確認。

**Python SDK**：今週リリースなし（MIT、最終push 2026-12-01）。

**レジストリ（modelcontextprotocol/registry）**：v1.8.22・v1.8.23（いずれも12/6）。
- 登録に「パッケージ／リモートエンドポイント／Webサイトのいずれか」が必須に。
- PyPI（Python公開パッケージ置き場）で配布ファイルが取得不能な掲載を検出して警告。
- GitHub OIDC（ログイン連携規格）のJWKS（署名検証用公開鍵集）をキャッシュ、`.` と `..` をパッケージ名・版として拒否、管理者向けGitHubサインイン追加。
- 公開者がやること：登録情報に上記のいずれかが入っているか確認。

## 🖥 公式サーバ集（servers）の動き

**v2.7.0（2026-12-05）**：`server-everything` 2.4.1／`server-filesystem` 2.4.2／`server-memory` 2.2.3／`server-sequential-thinking` 2.2.1（npm）、`mcp-server-fetch`・`mcp-server-git`・`mcp-server-time` 2026.12.5（PyPI）を公開。
- リリースノートによると**32件の脆弱性アドバイザリを修正**。内訳は `mcp-server-git` が大半、`server-filesystem` にも読み取り専用ディレクトリ指定の回避などの修正あり。
- `mcp-server-git` の主な内容：リポジトリ内の設定（フック・フィルタ・署名プログラム・サブモジュール等）経由で**意図しないプログラムが実行され得る問題**や、`--repository` で指定した範囲の外へアクセスできてしまう問題。細工されたリポジトリを開く／操作する場面が前提。
- **対処**：該当パッケージを上記版以降へ更新。「更新前の版は影響を受け続ける」とリリースノートに明記。信頼できないリポジトリをAIに扱わせない運用も有効（筆者の見立て）。
- Star 92,654、ライセンスはAPI上「NOASSERTION」（判別不能）、最終push 2026-12-08。

## 🌱 新着・急上昇のMCPサーバ

> 第三者製です。**導入前に信頼性チェック（コード目視・作者・ライセンス）を。** 値は取得時点。短期間でStarが急増したものは宣伝・人気先行の可能性もあり、保守状況は未知数です。

**今週作成（新着、いずれもowner=User）**
- **EL4CTEO/rust-blender-mcp**：Rust製のBlender（3D）MCP。説明では「ツール呼び出し20倍高速」。Star 981／Apache-2.0／作成 12-03／最終更新 12-07 https://github.com/EL4CTEO/rust-blender-mcp
- **liebridunin1973/meshmuse**：ローカル／クラウドのAIモデルでBlenderにオブジェクト・素材・照明を作らせるMCP連携。Star 747／MIT／作成 12-07／最終更新 12-07 https://github.com/liebridunin1973/meshmuse
- **Sakura-0311/open-computeruse**：MCP経由のWindowsデスクトップ自動操作。通常モードとローカル限定のFull Accessモード。Star 40／MIT／作成 12-05／最終更新 12-08 https://github.com/Sakura-0311/open-computeruse
- **svetlovtech/capsa**：AIエージェント用の記憶・知識ベースをMCPで提供。Star 46／Apache-2.0／作成 12-02／最終更新 12-08 https://github.com/svetlovtech/capsa
- **441777523/gemini-local-master-hub**：48ツールを備えるクロスプラットフォームMCPハブ。トンネル（外部公開）機能を含むため、公開範囲の設定は特に慎重に。Star 78／AGPL-3.0／作成 12-02／最終更新 12-07 https://github.com/441777523/gemini-local-master-hub

**今週更新（Star多数・既存）**
- **upstash/context7**（Organization）：最新ドキュメントをAIに渡す。Star 66,116／MIT／作成 2025-03-26／最終更新 12-08 https://github.com/upstash/context7
- **ChromeDevTools/chrome-devtools-mcp**（Organization）：コーディングエージェント向けChrome DevTools。Star 62,157／Apache-2.0／作成 2025-09-11／最終更新 12-08 https://github.com/ChromeDevTools/chrome-devtools-mcp
- **n8n-io/n8n**（Organization）：ワークフロー自動化基盤（AI機能・MCP対応）。Star 213,524／ライセンスはAPI上NOASSERTION（不明扱い。独自の「フェアコード」ライセンスと説明されている）／作成 2019-06-22／最終更新 12-08 https://github.com/n8n-io/n8n

## 🛡 MCPの安全面

今週の最大の話題は**公式 `mcp-server-git`／`server-filesystem` の大量の脆弱性修正**（上記）。公式サーバを動かしている場合は更新が最優先。脆弱性の詳細とスコアは金曜のAIセキュリティ動向記事を参照。一般的な注意として、デスクトップ操作やファイル操作を許すサーバは、許可範囲を最小にし、信頼できない入力（リポジトリ・文書）を扱わせないこと。

## 🔧 使いどころ(筆者の見立て)

- 公式サーバ（git／filesystem等）を使っているなら、機能追加より先に**v2.7.0相当への更新**。
- TypeScriptでサーバを自作しているなら、2.5.0のOpenTelemetryで呼び出しの遅さ・失敗の追跡がしやすくなる。ただし `structuredContent` 周りの動作変更を先にテスト。
- 新着サーバは、Starの伸びが速くても個人運営が多い。まず検証環境で、権限を絞って試すのが無難。

## ℹ この記事の見方

- 取得方法：GitHub公式API（リポジトリのコミット・リリース・メタ情報）。今回は15情報源すべて取得成功、取得できなかった情報源はなし。補助のWeb検索は行っていません。
- Star数・日付は取得時点（2026-12-09）の値。ライセンスの「NOASSERTION」はAPIが種別を判別できなかった意味で、「ライセンスなし」とは限りません。

## 出典

- https://github.com/modelcontextprotocol/modelcontextprotocol
- https://github.com/modelcontextprotocol/servers/releases/tag/v2.7.0
- https://github.com/modelcontextprotocol/registry/releases
- https://github.com/modelcontextprotocol/typescript-sdk/releases/tag/v2.5.0
- https://github.com/modelcontextprotocol/python-sdk
- https://api.github.com/ （リポジトリ検索API）

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
