作成日: 2026-12-26 / STATUS: INFO / TOPIC: AICONTEXT / 対象期間: 2026-12-19〜2026-12-26

# AIエージェント設定ファイル（CLAUDE.md / AGENTS.md / MEMORY.md）週次ウォッチ

## 📌 今週のハイライト
- Claude Code は v2.1.353〜v2.1.358 の6リリース（12/18〜12/24）。**MEMORY.md が自動読み込みの上限（200行 または 25KB）を超えると、起動時警告と `/status` 表示で気づける**ようになった（v2.1.354）。
- 新モデル系列 5.6 への移行：保存済みの Opus 5.5／Sonnet 5.5 の選択が 5.6 へ移り、effort（思考の深さ）は medium から開始（v2.1.354）。
- MCP（Model Context Protocol＝AIと外部ツールをつなぐ共通規格）サーバー由来のスキルが一般提供（GA）に（v2.1.353）。
- フックまわりの修正：`SubagentStop` フックがサブエージェントを止められない問題、`FileChanged` フックが発火しなくなる問題を修正。
- OpenAI Codex は正式版 v0.180.0。AGENTS.md 規格リポジトリは今週もコミットなし（小さな動き）。

## 📝 Claude Code の更新（設定ファイル・メモリ・フック・サブエージェント関連）
リリース一覧: https://github.com/anthropics/claude-code/releases

- **v2.1.354（12/21）**
  - MEMORY.md（auto memory＝AIが自動で書き溜める記憶ファイル）が 200行／25KB の読み込み上限を超えると、起動時警告と `/status` に表示。上限超過分は読まれないため、定期的な整理の目安になる。
  - 保存済みモデル選択が 5.5 → 5.6 へ移行。戻すには `/model claude-opus-5-5`。effort や自動圧縮ウィンドウは 5.5 の設定が引き継がれないため、`/effort`・`/autocompact` で再設定。
  - 修正: 読み取り専用（Read/Grep/Glob のみ）のサブエージェントに直近メッセージが渡る問題、worktree 付きバックグラウンドサブエージェントが本体のチェックアウトを編集してしまう問題、`claude -p` がバックグラウンドのサブエージェント完了前に終了する問題。
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.354
- **v2.1.353（12/18）**
  - MCPサーバー由来のスキルがGA。
  - `claude doctor` が、Windows形式のサンドボックスパス、および管理設定の `sandbox.enabled: false` が自分の設定を無効化している状態を警告。
  - 修正: `SubagentStop` フックが `SubagentHandback` 経由のサブエージェントをブロックできない問題（`last_assistant_message` に報告内容が入る）、`FileChanged` フックの不発火、巨大な指示ファイルが多いセッションでアイドル圧縮が無駄に繰り返される問題、`claude purge` が名前の似た別プロジェクトのメモリを消す問題（今後は残して一覧表示）、システムプロンプトが空白のみだと毎ターン400エラーになる問題。
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.353
- **v2.1.355〜v2.1.358（12/22〜12/24）**: 取得データに設定・メモリ関連の要約なし（軽微な更新とみられる）。

運用への影響: MEMORY.md を育てている場合、**まず警告が出ていないか確認し、200行／25KBに収める**のが最優先。モデル更新後は effort 設定の再確認を。

## 🤖 OpenAI Codex の更新
- **rust-v0.180.0（12/23・正式版）**: https://github.com/openai/codex/releases/tag/rust-v0.180.0
  - `codex exec`（非対話実行）で、サービス階層・承認レビュア・Web検索・メモリ読み取りを直接指定可能に。
  - 実行中でも新規セッション開始、スレッドの名前／ID指定での再開、設定を開ける。
  - 自動コンテキスト圧縮が、これから送る入力テキストを考慮するようになり、コンテキスト溢れが減る。
  - Linuxサンドボックスの権限適用（シンボリックリンク／bind mount越え）と並行実行時の不具合を修正。
- rust-v0.181.0 は alpha.5〜alpha.22 のプレリリースが連続（12/23〜12/25）。次の正式版待ちで、個別追跡は不要。

## 📐 AGENTS.md 規格の動き
- agentsmd/agents.md（Organization、MIT、作成 2025-08-19、Star 26,225）は今週コミットなし。最終 push は 2026-09-10。
- 規格自体は安定期で、動きは各ツール側の対応（読み込み挙動の修正など）に移っている。今週は新たな対応ツールの発表は確認できず。
- https://github.com/agentsmd/agents.md

## 🧭 書き方・運用のベストプラクティス
今週は web 検索を使わず、取得データ（公式リリースノート・人気リポジトリ）の範囲でまとめる。
1. **記憶ファイルは上限内に**: MEMORY.md は200行／25KBを超えると読まれない。古い項目は日次ログ等へ退避し、要点だけ残す（出典: v2.1.354 リリースノート）。
2. **巨大な指示ファイルは圧縮を空回りさせる**: 指示ファイルが大きいとアイドル圧縮が効果なく繰り返された（v2.1.353 で修正）。指示は短く、詳細は別ファイル参照に（同上）。
3. **フックで機械的に守らせる**: `SubagentStop`・`FileChanged` 等のフックは、文章の指示より確実なガードレール。修正が続いており、使う際は最新版で。
4. **権限は設定ファイルで明示**: 前週追加の MCP 引数単位 deny／ask と合わせ、「書いてお願い」でなく設定で拒否するほうがプロンプトインジェクション（外部文書に仕込まれた悪意ある指示）に強い。
5. **話題のハーネス系リポジトリ（参考）**: 下記は取得時点の人気上位。いずれも第三者製のため、導入前に信頼性チェック（コード目視・作者・ライセンス）を。
   - affaan-m/ECC（User、MIT、Star 328,735、作成 2026-01-18、最終 push 2026-12-23）
   - deepseek-ai/deepseek-harness（Organization、MIT、Star 300,289、作成 2026-08-13、最終 push 2026-12-23）
   - NousResearch/hermes-agent（Organization、ライセンス判定 NOASSERTION、Star 276,189、作成 2025-07-22、最終 push 2026-12-25）
   - Graphify-Labs/graphify（Organization、Apache-2.0、Star 164,912、作成 2026-04-03、最終 push 2026-12-23）
   - garrytan/gstack（User、MIT、Star 145,787、作成 2026-03-11、最終 push 2026-12-25）

## 🔧 活用の示唆
筆者の見立てとして、今週は「記憶ファイルの健康診断」の週。MEMORY.md の行数・サイズを確認し、上限に近ければ要約・退避を。5.6 系への自動移行で effort が変わるため、重いタスクを回す人は設定を見直すとよい。フックの不具合修正が続いているので、フックでガードを組んでいる場合は 2.1.353 以降への更新が無難。

## ℹ この記事の見方
- 取得方法: GitHub の公式API（リリース、リポジトリ情報、コミット）をスクリプトで取得。リリースノートは要約・日本語化しており、全文転載ではない。
- Star数などの数値は取得時点（2026-12-26）の値。
- 取得できなかった情報源: なし（6/6成功）。
- 前週（12/19号）からの続報: MCP引数単位の権限、Codexの継続リリース。

## 出典
- https://github.com/anthropics/claude-code/releases
- https://github.com/openai/codex/releases
- https://github.com/agentsmd/agents.md
- https://api.github.com/repos/（各リポジトリのメタ情報）

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
