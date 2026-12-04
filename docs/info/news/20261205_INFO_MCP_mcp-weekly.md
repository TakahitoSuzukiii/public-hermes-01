作成日: 2026-12-05 / STATUS: INFO / TOPIC: MCP / 対象期間: 2026-11-28〜2026-12-05

# MCP（Model Context Protocol）週次動向 2026-12-05

> MCP（Model Context Protocol）＝AIアプリと外部ツール・データをつなぐ共通の接続規格。

## 📌 今週のハイライト

- **今週は小さな動き**。仕様本体の変更・SDKやservers（公式サーバ集）のリリースはなし。
- 前週に正式採用された**Events拡張**（サーバ側の出来事をAIが購読する仕組み）の**対応クライアント表**が拡充。OpenCode、fast-agent、Postman、agentgateway、Hermes Agent、OpenClaw、Eve などが載った。
- **公式レジストリ**は公開時の入力検証を強化（レコードサイズ上限、`.`/`..` をパッケージ名・版として拒否など）。v1.8.21まで更新。
- 新着サーバは「デザイン・3D・AIエージェント用メモリ」系が目立つ。

## 📐 仕様・公式の動き

**仕様リポジトリ（modelcontextprotocol/modelcontextprotocol）**：コミット19件。仕様の変更や破壊的変更は見当たらず、ほぼドキュメント整備。
- **Events拡張の対応クライアント表**：種別ごとに整理し、Events配信方式（Poll／Push／Webhook）の記載を追加。前週からの続報。
- **認可チュートリアルの補足**：不透明トークン（中身を読めない文字列のトークン）の検証方法を明確化。認可サーバ側へ問い合わせて検証する実装の参考になる。
- ローカルサーバ例のバージョン固定、ロードマップとリリースサイクルの関連付け、メンテナの名誉職（emeritus）移行、CIの軽微な修正など。
- リリースはなし（仕様リポジトリはタグ運用）。

**レジストリ（modelcontextprotocol/registry）**：リリース v1.8.18〜v1.8.21（11/27）、その後もコミット継続。
- 公開・編集時の**サイズ上限**を各所に適用（レコード全体、入れ子の文字列、公開者メタデータ、`/validate` API）。巨大データによる負荷対策とみられる（筆者の見立て）。
- 所有権確認の件数に上限、OIDC（OpenID Connect、ログイン連携規格）の追加クレーム型の検証。
- 12/1：管理者向けGitHubサインインを追加。11/30：`.` と `..` をパッケージ識別子・版として拒否。
- 公開者がやること：極端に長いメタデータや説明文がないか確認。上限超過だと公開・編集が拒否され得る。

**SDK**：TypeScript SDK（最終push 2026-11-30）、Python SDK（MIT、最終push 2026-12-01）とも今週のリリースなし。

## 🖥 公式サーバ集（servers）の動き

今週のコミット・リリースなし。最終push 2026-11-30、Star 92,530。ライセンスはAPI上「NOASSERTION」（判別不能）。次に見る点：新しいSDK版・仕様版への追従があるか。

## 🌱 新着・急上昇のMCPサーバ

> 第三者製です。**導入前に信頼性チェック（コード目視・作者・ライセンス）を。** 値は取得時点。owner種別は全てUser（個人）。

**今週作成（新着）**
- **mocasus/unprompted**：AIコーディングエージェント向けのWebデザイン生成エンジン。Star 636／MIT／作成 11-29／最終更新 12-04 https://github.com/mocasus/unprompted
- **xintu1314/screenbench**：複数画面UIデザイン用のローカルMCP作業台。Star 222／MIT／作成 11-30／更新 12-04 https://github.com/xintu1314/screenbench
- **poliucode/antigravity-codex-mcp**：OpenAI Codex用MCPサーバとモニタ。Star 73／MIT／作成 11-29／更新 12-04 https://github.com/poliucode/antigravity-codex-mcp
- **EL4CTEO/rust-blender-mcp**：Rust製のBlender（3D）MCP。Star 72／Apache-2.0／作成 12-03／更新 12-03 https://github.com/EL4CTEO/rust-blender-mcp
- **svetlovtech/capsa**：暗号化したAIエージェント用メモリ／知識ベース（PostgreSQL+pgvector）をMCPで提供。Star 45／Apache-2.0／作成 12-02／更新 12-02 https://github.com/svetlovtech/capsa

**今週更新（Star多数・既存）**
- **upstash/context7**（Organization）：最新ドキュメントをAIに渡すMCP。Star 65,870／MIT／作成 2025-03-26／更新 12-04 https://github.com/upstash/context7
- **ChromeDevTools/chrome-devtools-mcp**（Organization）：コーディングエージェント用のChrome DevTools。Star 60,492／Apache-2.0／作成 2025-09-11／更新 12-03 https://github.com/ChromeDevTools/chrome-devtools-mcp
- **n8n-io/n8n**（Organization）：ワークフロー自動化基盤（MCP対応）。Star 213,105／ライセンス不明（API上NOASSERTION）／作成 2019-06-22／更新 12-04 https://github.com/n8n-io/n8n

新着は作成直後でStarの伸びが速く、安定性・保守は未知数。Starだけで信頼しないこと。

## 🛡 MCPの安全面

今週、このデータ範囲でMCP自体の重大な脆弱性情報は確認していません。レジストリの入力検証強化は、悪用・負荷対策の流れと読めます。脆弱性の詳細とスコアは金曜のAIセキュリティ動向記事を参照。一般的な注意として、Eventsのペイロードやツール結果は「信頼できない入力」として扱うこと。

## 🔧 使いどころ(筆者の見立て)

- 仕様は落ち着いており、新規にMCPサーバを作るなら今の版で着手して問題ない時期。
- Events対応クライアントが増えているため、通知・監視系のサーバは「Pollだけ先に実装→Push/Webhookは後追い」が現実的。
- レジストリへ公開する場合は入力サイズ上限を意識し、メタデータを簡潔に。

## ℹ この記事の見方

- GitHubの公式API（コミット・リリース・リポジトリ情報・検索）から機械的に取得。数値は取得時点（2026-12-05早朝）の値で、変動する。
- 取得できなかった情報源：なし（15件中15件成功）。補助のWeb検索は今週は実施していない。
- 「筆者の見立て」は推測を含む。

## 出典

- https://github.com/modelcontextprotocol/modelcontextprotocol/commits/main
- https://github.com/modelcontextprotocol/registry/releases
- https://github.com/modelcontextprotocol/servers
- https://github.com/modelcontextprotocol/typescript-sdk
- https://github.com/modelcontextprotocol/python-sdk
- https://api.github.com/ （リポジトリ検索API）

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
