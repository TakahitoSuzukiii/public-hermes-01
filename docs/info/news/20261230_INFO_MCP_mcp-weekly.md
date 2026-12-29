作成日: 2026-12-30 / STATUS: INFO / TOPIC: MCP / 対象期間: 2026-12-23〜2026-12-30

# MCP（Model Context Protocol）週次動向 2026-12-30

> MCP（Model Context Protocol）＝AIアプリと外部ツール・データをつなぐ共通の接続規格。

## 📌 今週のハイライト

- **公式サーバ集 servers v2.10.0（12/25）**：`mcp-server-git` で、エラーメッセージに含まれる認証情報（トークン）がAIモデルに渡る恐れがある問題を修正。2026.12.25 への更新が必要で、**Python 3.11以上**が条件です。
- **`filesystem` サーバ 2.6.0**：テキストファイル全体の読み込みに4MiB（約4MB）の上限が付くなど、動作が変わります。
- **仕様の下書き（draft＝次版に向けた作業版）を明確化**：エラー番号の扱い、ツール再実行の注意、古い通信方式の削除時期の表記など。
- **公式レジストリ v1.8.42〜v1.8.55**：登録サーバの自動点検が拡充。消えたnpmパッケージは措置の対象になりました。
- TypeScript・Python SDK（開発キット）は、今週の新規リリースはありません。

## 📐 仕様・公式の動き

### 仕様リポジトリ（modelcontextprotocol/modelcontextprotocol）

リリースはなく、ドキュメントとスキーマ（データ形式の定義）の整備が中心です。開発者に関係する点は次のとおりです。

| 変わった点 | 開発者がすること |
|---|---|
| `tools/call`（ツール実行）の応答が失われた場合、ツールは実行済みかもしれず、再実行で効果が二重になりうると注意書きを追加 | クライアントは無条件に再試行しない。信頼できるサーバなら `readOnlyHint`（読み取り専用）・`idempotentHint`（繰り返しても結果が同じ）を判断材料にする |
| エラー番号 `-32000`〜`-32019` を「legacy（過去の経緯で使われる範囲）」とし、新しい番号を割り当てないと記載 | 独自エラー番号を新設する場合はこの範囲を避ける |
| `outputSchema`（出力形式の定義）は `isError: true` の結果には適用しないと明確化 | 検証処理でエラー結果を除外しているか確認 |
| リソースの `listChanged` 通知は、リソーステンプレートの一覧変更も対象と明確化 | 対応サーバはテンプレート変更時も通知する |
| `schema.json` が小数と `null` を受け付けるよう修正（`schema.ts` に合わせた） | `schema.json` で検証している場合は取り込み直す |
| `https:` の `$id` の下にある相対 `$ref`（参照先指定）も、自動で取得してはいけないと明確化 | JSON Schema の参照解決を確認する |
| 旧通信方式 HTTP+SSE の削除時期の表記を「2026-09-03以降に公開される版」に変更 | まだ使っている場合は Streamable HTTP への移行を進める（削除が決定したという意味ではありません） |

このほか、サーバの説明文（server instructions）と、elicitation（処理の途中でユーザーに確認・追加入力を求める仕組み）の使いどころの解説が追加されました。MCP Apps のチュートリアルは v2 SDK 向けに更新されています。

**次の仕様版**：公式ロードマップでは **2027-03-30** が目標です（以前の2026年12月目標から変更。ロードマップの最終更新は2026-11-16で、今週の新情報ではありません）。

### レジストリ（modelcontextprotocol/registry＝公開サーバの登録簿）

前週からの続報です。v1.8.42〜v1.8.55 がリリースされました。

- **適用開始**：存在しないことが確認されたnpmの版は「壊れたパッケージ」のルールで扱う（v1.8.42）。
- **改名への対応**：GitHubの名前や大文字小文字を変えた後も、サインインし直せば登録済みのサーバ名を使い続けられる（v1.8.47）。新しいサーバには現在の名前を使います。
- **公開権限の強化（任意設定）**：運用者がアカウントIDに加えて正確なGitHubの権限指定を要求し、サーバ名ごとに公開者を予約できる（v1.8.48）。既定の動作は変わりません。
- **試験（プレビュー）段階**：コンテナイメージ（Docker Hub・GHCR）の欠落確認、公開URLの使い回し確認、ソースリポジトリの存在確認、ローカル実行型サーバの導入手順の代替案提示など。

公開者は、パッケージ・コンテナのタグ・公開URL・リポジトリを到達可能な状態に保っておくと安全です（筆者の見立て）。

### SDK

TypeScript SDK・Python SDK とも、対象期間のリリースはありません。直近の版は前週の記事を参照してください。

## 🖥 公式サーバ集(servers)の動き

**v2.10.0（12/25）**。最終更新は12/26です。

| サーバ（版） | 主な変更 |
|---|---|
| `mcp-server-git`（2026.12.25） | 認証情報の漏えい修正（GHSA-wmqp-mjqx-wrvr。GHSA＝GitHub Security Advisory、脆弱性の公開情報）。`git_checkout`・`git_reset`・`git_create_branch` の不具合修正 |
| `server-filesystem`（2.6.0） | ファイル全体のテキスト読み込みを4MiBに制限。シンボリックリンク（別の場所を指すファイル）を移動元にした `move_file` と、`edit_file` の空の `oldText` を拒否。`--compact-tree` オプション追加 |
| `server-everything`（2.5.1） | 旧方式（2025年版）のHTTPセッションを、開始した利用者に紐づける修正 |
| `fetch` / `time` / `git` | MCP Python SDK 2.4.1 へ更新 |

**注意**：`mcp-server-git` と `mcp-server-time` は Python 3.11以上が必要になりました。Python 3.10で `pip` を使うと旧版が入り続け、**今回の修正が適用されません**。Pythonを更新するか、適切なPythonを取得できる `uvx` で実行してください（リリースノートの案内）。

## 🌱 新着・急上昇のMCPサーバ

※いずれも第三者製です。導入前に信頼性チェック（コード目視・作者・ライセンス）を。端末・スマートフォン・外部サービスを操作するものは、与える権限を特に絞ってください。

**今週作成の新着**

| リポジトリ | 用途 | Star | ライセンス | 作成日 / 最終更新 | owner |
|---|---|---|---|---|---|
| [andrew-babo/gflow4ai](https://github.com/andrew-babo/gflow4ai) | AIエージェント向けのWindows制作スタジオ | 2,062 | MIT | 12/29 / 12/29 | User |
| [Abomination81/magic-scraper](https://github.com/Abomination81/magic-scraper) | Webサイト・APIからJSON/CSVを抽出 | 626 | MIT | 12/24 / 12/24 | User |
| [lusor-ai/phone-cli](https://github.com/lusor-ai/phone-cli) | 実機のiPhone・Androidをコマンド/MCPで操作 | 153 | MIT | 12/25 / 12/29 | Organization |
| [dilmithjone/ninjaone-mcp-katalan](https://github.com/dilmithjone/ninjaone-mcp-katalan) | 端末管理サービスNinjaOneの警告確認・スクリプト実行・再起動 | 132 | 不明（未明記） | 12/25 / 12/29 | User |
| [farrashaykar/AnywhereMCP](https://github.com/farrashaykar/AnywhereMCP) | 開発機・サーバへの範囲限定アクセスを与える自己運用型ゲートウェイ（人の承認つき） | 111 | MIT | 12/25 / 12/29 | User |
| [blackshrub/wavepost](https://github.com/blackshrub/wavepost) | 自己運用型のWhatsApp API（MCPサーバを含む） | 39 | LGPL-3.0 | 12/25 / 12/29 | User |

作成直後にStarが急増しているものもあります。Star数だけでは信頼性を判断できません（筆者の見立て）。

**今週更新・Star多数**

| リポジトリ | 用途 | Star | ライセンス | 作成日 / 最終更新 | owner |
|---|---|---|---|---|---|
| [upstash/context7](https://github.com/upstash/context7) | AI向けに最新の技術ドキュメントを提供 | 67,128 | MIT | 2025-03-26 / 2026-12-29 | Organization |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | コーディングエージェントからChromeの開発者ツールを利用 | 64,956 | BSD-3-Clause | 2025-09-11 / 2026-12-29 | Organization |

## 🛡 MCPの安全面

- `mcp-server-git` の 2026.12.18 以前を使っている場合は更新してください。認証情報入りのリモートURLを使っていた環境では、トークンの再発行も検討を（筆者の見立て）。
- 認証情報はURLに埋め込まず、認証情報ヘルパーなどで管理するのが安全です（筆者の見立て）。
- 脆弱性の詳細とスコアは、金曜のAIセキュリティ動向記事を参照してください。

## 🔧 使いどころ(筆者の見立て)

- 公式の `git`・`filesystem` サーバを使っている場合は、版とPythonのバージョンを確認して更新。大きいファイルを丸ごと読ませる運用は、更新後に動作確認を。
- 自作クライアントでは、書き込み系ツールの自動再試行を見直すと、二重登録や二重送信を防げます。

## ℹ この記事の見方

- 取得方法：GitHub公式APIで各リポジトリのコミット・リリース・基本情報を取得（情報源15件すべて成功）。仕様の変更内容はコミットの差分、次版の日程は公式ロードマップ、公式ブログは配信フィードで補足しました。
- 対象期間の公式ブログに、新しい記事は確認できませんでした（直近は12/17のSwift SDKの告知）。
- 数値（Star数等）は取得時点（2026-12-30）の値です。
- 取得できなかった情報源：なし。

## 出典

- https://github.com/modelcontextprotocol/modelcontextprotocol/commit/450c57594cee209b626f2fa339f621eeb5caec3e
- https://github.com/modelcontextprotocol/modelcontextprotocol/commit/de10e9ade14b9ba96c6dbc2f08f25818eadae5cc
- https://github.com/modelcontextprotocol/modelcontextprotocol/commit/e630c552ba6cbf3f6f19ebb887361a5fc874c8b8
- https://github.com/modelcontextprotocol/modelcontextprotocol/commit/58078a86cf6366f87a472f90364019fd52756466
- https://modelcontextprotocol.io/development/roadmap
- https://blog.modelcontextprotocol.io/
- https://github.com/modelcontextprotocol/servers/releases/tag/v2.10.0
- https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-wmqp-mjqx-wrvr
- https://github.com/modelcontextprotocol/registry/releases
- https://github.com/modelcontextprotocol/typescript-sdk/releases
- https://github.com/modelcontextprotocol/python-sdk/releases
- https://api.github.com/ （各リポジトリ・検索API）

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
