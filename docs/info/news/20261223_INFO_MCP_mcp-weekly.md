作成日: 2026-12-23 / STATUS: INFO / TOPIC: MCP / 対象期間: 2026-12-16〜2026-12-23

# MCP（Model Context Protocol）週次動向 2026-12-23

> MCP（Model Context Protocol）＝AIアプリと外部ツール・データをつなぐ共通の接続規格。

## 📌 今週のハイライト

- **公式サーバ集 servers v2.9.0（12/18）**：`git` と `filesystem` サーバのセキュリティ勧告（GHSA＝GitHub Security Advisory）2件に対する修正がコミットに含まれる。利用中の方は更新を推奨（詳細の影響範囲は各勧告ページで要確認）。
- **公式レジストリ v1.8.34〜v1.8.41（12/16〜12/19）**：登録サーバの自動チェック（パッケージの存在・改ざん確認、既知マルウェアへの参照検出、公開済みリモートMCPの検証）を「プレビュー（試験）モード」で拡充。
- **SDK更新**：TypeScript SDK 2.6.0 / 1.32.3（12/17）、Python SDK v2.4.0（12/18）・v2.4.1（12/21）・v1.30.1（12/21）。
- **仕様本体の変更は無し**：ドキュメント整備が中心。Swift SDK が公式の「Tier 1（最上位の対応水準）」に昇格。

## 📐 仕様・公式の動き

**仕様リポジトリ（modelcontextprotocol/modelcontextprotocol）**：コミット15件、リリースなし。仕様・スキーマの破壊的変更は見当たらず。
- Swift SDK を Tier 1 に昇格、公式ブログで告知（#3658, #3663）。
- 拡張機能の対応表に公式SDK、Strands Agents・mcp-use・fast-agent・Claude Code 等のクライアントを追記（#3664, #3668, #3669）。
- スキーマ説明に ToolAnnotations / Prompt / ResourceTemplate の記述例を追加（#3640）。
- 残りは依存パッケージの更新やCI改善。

**レジストリ（modelcontextprotocol/registry）**：8リリース。公開サーバの自動点検（スイープ）を、管理者承認つきで運用する仕組みが進展。ホスト型（リモート）MCPの検証や、ウェブサイト側の案内に既知マルウェアが含まれていないかのチェックが試験導入。サーバ公開者は、パッケージ・公開URLが常に到達可能で正しい内容であることを保つ必要がある（筆者の見立て）。

**SDK**
- TypeScript SDK：2.6.0（server/client/core等の各パッケージ同時更新）と、旧系統 1.32.3。
- Python SDK：v2.4.0（新OAuthクライアント、Skills、拡張機能API、ミドルウェア）、v2.4.1（JSONデコードの上限設定、elicitation＝ユーザーへの追加入力要求のリスト対応、ログ表示改善）、v1.30.1（検証・OAuth・ログ・エラー処理の修正）。リリース題名に基づく要約で、詳細は各リリースノートを要確認。
- 開発者向け：2系・1系が並行して更新されているため、どの系統を使っているか確認し、リリースノートを読んでから更新する。

## 🖥 公式サーバ集(servers)の動き

v2.9.0（12/18）。`git`（GHSA-3vc8-qc33-7g2j）と `filesystem`（GHSA-rppc-7pwm-qf4p）の勧告対応の修正、Python系のバージョン（CalVer＝日付ベース番号 2026.12.18）更新、依存パッケージ（semver）の整理。最終更新日は 12/21。

## 🌱 新着・急上昇のMCPサーバ

※いずれも第三者製。導入前に信頼性チェック（コード目視・作者・ライセンス）を。

**今週作成の新着**

| リポジトリ | 用途 | Star | ライセンス | 作成日/最終更新 | owner |
|---|---|---|---|---|---|
| web-casa/divemakeup | 音声・画面操作のAIデスクトップ補助（Go製） | 1,333 | Apache-2.0 | 12/17 / 12/22 | Organization |
| ShuaixinHuang/sculta-rattle | AIから操作する3Dモデリングエンジン | 234 | GPL-3.0 | 12/19 / 12/22 | User |
| nekt0/free-trading-apis | 無料の取引関連APIまとめ | 271 | MIT | 12/18 / 12/19 | User |
| afreedy/kestrel | MCPクライアントからiPhoneを操作（macOS） | 53 | GPL-3.0 | 12/20 / 12/22 | User |
| imagine-art/CreativeWorkshop-for-Agents | オフラインのクリエイティブ系ツール集 | 44 | Apache-2.0 | 12/18 / 12/22 | Organization |
| minpeter/iosmux | コーディングエージェント向けApple開発ツール群 | 36 | MIT | 12/20 / 12/22 | User |

新着はStar数が短期間で急増しているものもあり、数値の伸びだけで信頼性は判断できない（筆者の見立て）。URLは https://github.com/<リポジトリ名> 。

**今週更新・Star多数（急上昇側）**

| リポジトリ | 概要 | Star | ライセンス | 最終更新 | owner |
|---|---|---|---|---|---|
| n8n-io/n8n | AI機能つきワークフロー自動化 | 214,984 | 不明（NOASSERTION） | 12/22 | Organization |
| google-gemini/gemini-cli | 端末で動くGeminiエージェント | 110,191 | Apache-2.0 | 12/22 | Organization |
| upstash/context7 | AI向け最新ドキュメント提供 | 66,820 | MIT | 12/22 | Organization |

## 🛡 MCPの安全面

公式 `servers` の `git`・`filesystem` に対する勧告修正（上記）と、レジストリの不正登録・マルウェア参照の検出強化が今週の注目点。公式サーバ・サードパーティ製とも、更新と権限の最小化（アクセス可能なフォルダ・リポジトリの限定）を。脆弱性の詳細とスコアは、金曜のAIセキュリティ動向記事を参照。

## 🔧 使いどころ(筆者の見立て)

- `filesystem`・`git` サーバを使っているなら、v2.9.0 以降への更新を優先。
- 自作サーバをレジストリに公開しているなら、パッケージ・公開URLの到達性と内容の正当性が自動点検の対象になる前提で保守する。
- Swift SDK が Tier 1 になったため、Apple系アプリへのMCP組み込みの選択肢が実務水準に近づいた。

## ℹ この記事の見方

- 取得方法：GitHub公式APIから、各リポジトリのコミット・リリース・メタ情報を取得（情報源15件すべて成功）。
- 数値（Star数等）は取得時点（2026-12-22）の値。
- 補助のWeb検索は今回は実施せず、取得データのみに基づく。コミット題名・リリース題名からの要約のため、詳細は出典で確認を。
- 取得できなかった情報源：なし。

## 出典

- https://github.com/modelcontextprotocol/modelcontextprotocol
- https://github.com/modelcontextprotocol/servers/releases/tag/v2.9.0
- https://github.com/modelcontextprotocol/registry/releases
- https://github.com/modelcontextprotocol/typescript-sdk/releases
- https://github.com/modelcontextprotocol/python-sdk/releases
- https://api.github.com/ （各リポジトリ・検索API）

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
