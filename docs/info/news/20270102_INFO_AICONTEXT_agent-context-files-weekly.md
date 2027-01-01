作成日: 2027-01-02 / STATUS: INFO / TOPIC: AICONTEXT / 対象期間: 2026-12-26〜2027-01-02

# AIエージェント設定ファイル（CLAUDE.md / AGENTS.md / MEMORY.md）週次ウォッチ

CLAUDE.md / AGENTS.md は「AIエージェントに毎回読ませる指示書」、MEMORY.md は「AIが学んだことを書き溜める記憶ファイル」です。

## 📌 今週のハイライト
- **今週は小さな動き**です。Claude Code の新リリースはなく、最新は v2.1.358（2026-12-24）のままです。
- OpenAI Codex はプレリリース（alpha版＝試験版）のみで、正式版の最新は v0.180.0（2026-12-23）です。
- AGENTS.md 規格の本体リポジトリもコミット（変更の記録）はありません。
- そこで今週は、これまで取り上げていなかった業界連合「Interoperable Context」（12/7公開）と、書き方の基本を公式ドキュメントと研究で整理します。

## 📝 Claude Code の更新（設定ファイル・メモリ・フック・サブエージェント関連）
- 対象期間中の新リリースは確認できませんでした（公式のリリースAPIと変更履歴で確認）。
- 前週からの続報（未対応の方向け）:
  - v2.1.354（12/21）以降は、MEMORY.md が自動読み込みの上限（200行 または 25KB）を超えると、起動時の警告と `/status` で分かります。
  - 同じ版で既定モデルが 5.6 系になり、effort（思考の深さ）は medium 開始です。5.5 で保存した設定は引き継がれないため、`/effort`・`/autocompact` で再設定します。
- https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md

## 🤖 OpenAI Codex の更新
- 対象期間は rust-v0.181.0-alpha.23〜alpha.34 のプレリリースのみです（12/26〜12/28）。取得データに設定・メモリ関連の要約はありません。
- 正式版の最新は rust-v0.180.0（12/23、前週号で紹介済み）です。本番利用なら正式版を待つのが無難です。
- https://github.com/openai/codex/releases

## 📐 AGENTS.md 規格の動き
- agentsmd/agents.md（Organization、MIT、作成 2025-08-19、Star 26,331、Fork 2,076）は今週コミットなし。最終 push は 2026-09-10 です。
- **期間外だが本連載で未掲載の動き**: 2026-12-07、OpenAI・Microsoft・NVIDIA・Notion が「Interoperable Context」という公開書簡を出しました。指示書・スキル（手順をまとめた再利用パーツ）・プラグインを、どのAIエージェントでも使い回せるようにする方針です。土台として MCP（AIと外部ツールをつなぐ共通規格）、AGENTS.md、Agent Skills、Agent Plugins が挙げられています。
  - 注意: 現時点では「方針の表明」です。複数の解説によると、新しい仕様書や期限は示されていません。会話履歴やメモリは、各サービス内に留めてよいものとされています。
  - https://interoperable-context.org/en/letter
- 対応状況（前提知識）: Claude Code は v2.1.277 以降、AGENTS.md を直接読めます。ただし既定では、作業ディレクトリやその上位に CLAUDE.md や CLAUDE.local.md が**ある場合は AGENTS.md を読みません**。個人用の CLAUDE.local.md を足しただけで共有の AGENTS.md が読まれなくなるため、両方読ませるには `/config` の「Project instructions」を `claude-md-and-agents-md` にします。
  - https://code.claude.com/docs/ja/memory

## 🧭 書き方・運用のベストプラクティス
1. **200行以下を目安に短く**: 公式は CLAUDE.md 1ファイルあたり200行以下を目標にするよう勧めています。長いほど守られにくくなります。なお、インポート（別ファイルの取り込み）は整理には役立ちますが、読み込み量は減りません。特定の場所だけで使う指示は、パス指定のルールに移します。
   - https://code.claude.com/docs/ja/memory
2. **コードを読めば分かることは書かない**: AGENTS.md などの効果を調べた研究では、こうしたファイルは一般にタスク成功率を上げず、推論コストを平均20%以上増やしました。指示自体はよく守られる一方、リポジトリの概要説明は役立たなかったと報告されています。独自のルールに絞るのがよさそうです。
   - https://arxiv.org/abs/2602.11988
3. **例外を許さないルールは文章でなく設定で**: 指示書は「お願い」であり、強制ではありません。「秘密情報のファイルを読まない」などは、deny ルール（操作の禁止設定）やフック（決まったタイミングで自動実行される処理）に移します。強調表現を足しても守られない行は、移すサインです。
   - https://code.claude.com/docs/en/best-practices
4. **古い指示・矛盾を定期的に監査する**: `/doctor prompt-audit`（v2.1.283以降）は、古いモデル向けの指示、存在しないファイルへの参照、矛盾を報告します。依頼するまでファイルは変更されません。
   - https://code.claude.com/docs/ja/memory
5. **指示書と記憶ファイルは「攻撃の入口」になり得る**: 研究では、記憶ファイルに仕込まれた悪意ある指示が、現在と将来のセッションに影響し得ると報告されています（プロンプトインジェクション＝文章に紛れた命令でAIを操る攻撃）。出所の分からない文章を貼り付けない、CLAUDE.md / AGENTS.md の変更は人がレビューする、といった対策が有効です。
   - https://arxiv.org/pdf/2607.14611v1

### 参考: 話題のハーネス系リポジトリ
ハーネスは、AIモデルを動かすための周辺の仕組みのことです。数値は取得時点の値です。いずれも第三者が公開しているものなので、**導入前に信頼性チェック（コード目視・作者・ライセンス）を**してください。

| リポジトリ | owner種別 | ライセンス | Star | 作成日 | 最終push |
|---|---|---|---|---|---|
| affaan-m/ECC | User | MIT | 333,048 | 2026-01-18 | 2027-01-01 |
| deepseek-ai/deepseek-harness | Organization | MIT | 303,683 | 2026-08-13 | 2027-01-01 |
| NousResearch/hermes-agent | Organization | NOASSERTION（自動判定不可） | 278,749 | 2025-07-22 | 2027-01-01 |
| Graphify-Labs/graphify | Organization | Apache-2.0 | 167,973 | 2026-04-03 | 2027-01-01 |
| garrytan/gstack | User | MIT | 146,787 | 2026-03-11 | 2027-01-01 |

## 🔧 活用の示唆
筆者の見立てとして、更新の少ない週は指示書の棚卸しに向いています。まず行数と矛盾を確認し、「必ず守らせたい行」を deny ルールやフックへ移すと効果が出やすいでしょう。複数のツールを併用するなら AGENTS.md を正本にし、CLAUDE.md を使う場合はそこから取り込む形が、内容のずれを防ぎやすいと考えます。

次に見るべき点は、Codex 0.181.0 の正式版、Claude Code の次のリリース、Interoperable Context の具体的な仕様や参加企業の追加です。

## ℹ この記事の見方
- 取得方法: GitHub の公式API（リリース、リポジトリ情報、コミット）をスクリプトで取得し、公式ドキュメント・公開書簡・論文・Web検索で補いました。全文転載はしていません。
- Star数などの数値は取得時点（2027-01-02）の値です。
- 研究結果は、調査時点のモデルと条件でのものです。論文2本は要旨や抜粋の範囲で紹介しています。
- 取得できなかった情報源: データ取得は全6件成功です。

## 出典
- https://github.com/anthropics/claude-code/releases
- https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- https://github.com/openai/codex/releases
- https://github.com/agentsmd/agents.md
- https://interoperable-context.org/en/letter
- https://audiotale.net/articles/interoperable-context-openai-microsoft-nvidia-and-notion-back-mcp-agents-md-and
- https://code.claude.com/docs/ja/memory
- https://code.claude.com/docs/en/best-practices
- https://arxiv.org/abs/2602.11988
- https://arxiv.org/pdf/2607.14611v1
- https://api.github.com/repos/ （各リポジトリのメタ情報）

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
