作成日: 2026-12-16 / STATUS: INFO / TOPIC: MCP / 対象期間: 2026-12-09〜2026-12-16

# MCP（Model Context Protocol）週次動向 2026-12-16

> MCP（Model Context Protocol）＝AIアプリと外部ツール・データをつなぐ共通の接続規格。

## 📌 今週のハイライト

- **公式サーバ集 servers v2.8.0（12/11）**：`mcp-server-fetch`（Webページ取得用）の脆弱性1件を修正し、前週 v2.7.0 で不完全だった2件の修正を完了。**fetch は 2026.12.11、filesystem は 2.4.3 への更新を推奨**。
- **公式レジストリ v1.8.24〜v1.8.33（12/11〜12/15）**：公開時のエラー表示の詳細化、CI再実行への配慮、実験的な「AI Catalog」（稼働中のリモートMCPサーバ一覧）の提供開始、自動モデレーション（不正登録の検出）の試験運用など。
- **仕様本体の変更は無し**（ドキュメント整備のみ）。SDKの新リリースも今週は無し。
- 新着リポジトリは、Androidスマホを遠隔MCPサーバ化する `droidpod` など。急上昇側は定番サーバの更新が中心。

## 📐 仕様・公式の動き

**仕様リポジトリ（modelcontextprotocol/modelcontextprotocol）**：コミット3件、リリースなし。仕様の変更・破壊的変更は見当たらず。
- 拡張機能の対応クライアント表に Kiro を追加（前週からの続報）。
- コードブロックの書式（コメント入りJSONを jsonc 表記に）の整備、Swift SDK のメンテナ名誉職（emeritus）移行などの運営面の更新。
- サーバ／クライアント開発者の対応：**今週は不要**。

**レジストリ（modelcontextprotocol/registry）**：リリース10本（v1.8.24〜v1.8.33）。テーマ別に要点をまとめます。
- **公開者向け改善**：公開（publish）が拒否された理由を分類して返し、項目ごとの検証エラーを `mcp-publisher`（公開用CLI）に表示。トークン期限の確認、npm 側のリリース反映待ちのリトライ、同一バージョンが既に有効なら `--skip-existing` で成功扱いにする選択肢が追加（重複投稿は既定では失敗のまま）。CIで自動公開している方は挙動を確認。
- **AI Catalog（実験的）**：稼働中のリモートMCPサーバの一覧を提供する機能が本番で有効化。
- **モデレーション**：署名付きの巡回（sweep）結果をもとに、不正・不要な登録を検出する仕組みを「プレビュー（実行はせず予行）」モードで観察中。公開者の名前空間（namespace）ブロックの管理APIも追加。
- 開発者がやること：レジストリへ自動公開している場合、`server.json` の記述不備が従来より詳しく指摘されるため、エラーメッセージに沿って修正。

**SDK**：TypeScript SDK・Python SDK とも今週のリリースなし（TypeScript の前週リリースは 2.5.0。最終push 2026-12-15）。

## 🖥 公式サーバ集（servers）の動き

**v2.8.0（2026-12-11）** の公開パッケージ：
- `@modelcontextprotocol/server-filesystem` 2.4.3（npm）
- `mcp-server-fetch` 2026.12.11（PyPI）
- `mcp-server-git` 2026.12.11（PyPI）
- 他（everything / memory / sequential-thinking / time）は変更なし。

**セキュリティ修正**：fetch は「圧縮された応答が空に展開される場合に、サイズ上限なく読み込み続けてしまう問題」などを修正（2026.12.5 までが影響）。filesystem は 2.4.2 までが対象で、前週の修正の取りこぼし分を完了。詳細は公式リリースノート参照。
**その他**：filesystem の `edit_file` が改行コード（CRLF/LF）を保つよう修正、検索中にサブディレクトリが外部リンクへ差し替えられるケースへの対処、複数プロセス間での `edit_file` が調停されない旨のドキュメント追記、TypeScript SDK 2.5.0 への更新、適合性テスト（conformance suite）をゲート／CIから外す変更。
**対処**：利用中の方は `npx`／`uvx` 等で最新版に更新。

## 🌱 新着・急上昇のMCPサーバ

> ⚠ 第三者製です。導入前に信頼性チェック（コード目視・作者・ライセンス）を。Star数は急増でも内容が薄い・便乗型の可能性があります。

**新着（今週作成）**
- **HyunSeob/droidpod**：余ったAndroid端末をリモートMCPサーバ化し、AIエージェントに「実機のスマホ」を操作させる。★353 / MIT / 作成2026-12-10・最終更新12-15 / User / https://github.com/HyunSeob/droidpod
- **EschatiaLabs/localdive**：音声でPCを操作する「audio computer use」のOSS実装（Mac/Windows/Linux、ローカル完結をうたう）。★166 / Apache-2.0 / 作成12-15・最終更新12-15 / Organization / https://github.com/EschatiaLabs/localdive
- **bimproxy/bimproxy-mcp**：Autodesk Revit（建築BIM＝建物の3次元情報モデル）にAIをつなぐMCPサーバ。★95 / Apache-2.0 / 作成12-10・最終更新12-12 / Organization / https://github.com/bimproxy/bimproxy-mcp
- **xsser/agx**：Gemini の Web エージェントを Antigravity のサブエージェントへ橋渡しし、クォータ（利用枠）を増やすと称するツール。★636 / MIT / 作成12-12・最終更新12-15 / User / https://github.com/xsser/agx（利用枠の回避を目的とする可能性があり、各サービスの利用規約に注意。筆者の見立て）
- 注意：新着上位には、SQL Server 向け商用ツール名を冠した低品質・便乗の疑いがあるリポジトリ（Star数のわりにForkが0等）も並んでいます。Star数だけで判断しないでください。

**急上昇（今週更新・Star多数）**
- **upstash/context7**：AIエージェント向けに最新ドキュメントを供給。★66,461 / MIT / 2024以降の定番・最終更新12-15 / Organization / https://github.com/upstash/context7
- **ChromeDevTools/chrome-devtools-mcp**：Chrome DevTools をエージェントから操作。★63,727 / BSD-3-Clause / 作成2025-09-11・最終更新12-15 / Organization / https://github.com/ChromeDevTools/chrome-devtools-mcp
- **DeusData/codebase-memory-mcp**：コードベースを永続グラフ化するローカル知識基盤。★50,048 / MIT / 作成2026-02-24・最終更新12-15 / User / https://github.com/DeusData/codebase-memory-mcp
- **koala73/worldmonitor**：地政学等のリアルタイム情報ダッシュボード＋MCPサーバ。★94,962 / AGPL-3.0 / 作成2026-01-08・最終更新12-15 / User / https://github.com/koala73/worldmonitor

## 🛡 MCPの安全面

- 今週も公式 fetch／filesystem サーバに脆弱性修正があり、**MCPサーバ自体も定期更新が必要**な点が改めて示されました（前週からの続報）。
- 新規登録の不正対策として、レジストリ側で自動モデレーションの試験運用が始まっています（現状は予行モード）。
- CVE個別の解説・スコアは、金曜の「AIセキュリティ動向」記事を参照してください。

## 🔧 使いどころ（筆者の見立て）

- ファイル操作・Web取得・Git操作のMCPサーバを使っている場合、**今週は最新版への更新が最優先**。バージョン固定している環境は見直しを。
- 自作サーバをレジストリへ公開する方は、エラー詳細化と `--skip-existing` で、CIの再実行運用が楽になる見込み。
- 新着サーバは話題性で選ばず、ライセンス・作者・コードを確認してから検証環境で試すのが安全。

## ℹ この記事の見方

- GitHub 公式API（リポジトリ情報・コミット・リリース）から取得した値を整理しています。Star数等は取得時点（2026-12-16 早朝）の値です。
- 補助のWeb検索は今回行っていません。取得できなかった情報源：なし（15件すべて成功）。
- 「筆者の見立て」は推測を含みます。

## 出典

- https://github.com/modelcontextprotocol/modelcontextprotocol
- https://github.com/modelcontextprotocol/servers/releases/tag/v2.8.0
- https://github.com/modelcontextprotocol/registry/releases
- https://github.com/modelcontextprotocol/typescript-sdk
- https://github.com/modelcontextprotocol/python-sdk
- 各MCPサーバのリポジトリ（本文中のURL）

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
