作成日: 2026-12-19 / STATUS: INFO / TOPIC: AICONTEXT / 対象期間: 2026-12-12〜2026-12-19

# AIエージェント設定ファイル（CLAUDE.md / AGENTS.md / MEMORY.md）週次ウォッチ

## 📌 今週のハイライト
- Claude Code が v2.1.346〜v2.1.352 の範囲で7リリース（12/11〜12/17）。**メモリ（MEMORY.md）の上書き事故、AGENTS.md の読み込み漏れ、巨大な CLAUDE.md による「Prompt is too long」失敗**など、設定・記憶まわりの修正が目立つ。
- 権限設定が細かくなった：MCP（Model Context Protocol＝AIと外部ツールをつなぐ共通規格）ツールの**引数単位で deny（拒否）／ask（確認）ルール**を書ける（v2.1.352）。
- 組織向け管理設定の追加：`pluginRedirects`（プラグインを組織が審査したコピーへ誘導）、`inferenceIdpOidc`（会社のログイン基盤経由でサインイン）など。
- OpenAI Codex は正式版 v0.178.0・v0.179.0。サブエージェントの動きの可視化、ホストが渡す指示のセッション分離が入った。
- AGENTS.md 規格リポジトリは今週もコミットなし（最終 push 2026-09-10）。

## 📝 Claude Code の更新（設定ファイル・メモリ・フック・サブエージェント関連）
リリース一覧: https://github.com/anthropics/claude-code/releases

- **v2.1.352（12/17）**
  - MCP ツールの1つの引数に対する deny／ask ルールを設定ファイルに書ける（例: `mcp__github__create_pull_request(repo:acme*)` のようにリポジトリ名で絞る）。
  - OpenTelemetry（OTel＝観測データの標準形式）に `OTEL_LOG_TOOL_NAMES` を追加。ツール入力は含めず、MCP／スキル／プラグインの名前だけ記録できる。
  - 修正: 非常に長いセッションの記録（transcript）が圧縮のたびに肥大しGB級になる問題、`claude purge` が名前の似た別プロジェクトのセッションを消す問題、`X=1; ls` のような Bash が起動直後に余計な確認を出す問題。
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.352
- **v2.1.349〜v2.1.351（12/16）**
  - v2.1.349: 内蔵プラグイン「Claude Platform」（API ドキュメント検索、有料プランの対話端末で有効。`/plugin` で無効化可）を追加。
  - 修正: アイドル圧縮を切っているのに会話が要約される問題、サブエージェントが大きな初期プロンプトを自動圧縮で失う問題、サブエージェントが自分で起動したバックグラウンドエージェントを止められない問題、`.claude/settings.local.json` の `permissions.additionalDirectories` にある信頼済みフォルダのスキル／エージェントが読まれない問題。
  - v2.1.350・v2.1.351 は取得データに要約なし。
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.349
- **v2.1.348（12/15）**
  - `UserPromptSubmit` フックの入力に `attachments`（添付した画像・文書。画像はファイルパス付き）を追加。管理フックが失敗した場合に `claude -p` が stderr へ警告を出す。
  - 修正: 「覚えて」と頼んだパスワードや認証コードが auto memory から消される問題（2.1.341〜2.1.346 で開始した会話）、圧縮直後に再開するとファイルのバックアップが上書きされ巻き戻しが誤る問題、マーケットプレイス更新が手元の未 push 変更を消す問題（今後は `~/.claude/plugins/.trash` へ退避）。
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.348
- **v2.1.347（12/14）**
  - 機器管理（MDM）経由で会社のログイン基盤（IdP）からサインインする設定（`inferenceIdpOidc`）を追加。MCP サーバー由来スキル（ベータ）を、管理者が `disableDirectMcpSkills` を `false` にした場合に Bedrock／Vertex／Foundry 等で利用可能に。
  - 修正: **保存済みメモリや、別セッションが `MEMORY.md` に追記した行を、読まずに上書きする問題**。`/resume` が古い `CLAUDE.md` を渡す問題。サブエージェントが `report`・`summary` などで始まる名前の `.md` を書けない問題。スキル内の `$20` のような金額が引数で置換される問題（`$N` は1桁のみ。10番目以降は `$ARGUMENTS[10]`）。
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.347
- **v2.1.346（12/11）**
  - `OTEL_LOG_SYSTEM_PROMPTS`（カスタム／追加のシステムプロンプトを観測データへ出力。既定はオフ）を追加。
  - 修正: **大きな CLAUDE.md を変更した後、長い会話が「Prompt is too long」で失敗する問題**、`/cd` 後にそのフォルダの `AGENTS.md` が渡されない問題、サブフォルダの `AGENTS.md` を読んでも `InstructionsLoaded` フックが発火しない問題。
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.346

**運用への影響:** MEMORY.md を複数セッションで共有している場合の上書き事故が修正された。一方で `OTEL_LOG_SYSTEM_PROMPTS` を有効にすると、システムプロンプト（CLAUDE.md 等の内容を含みうる）が観測基盤へ流れる。機密を書かない方針に加え、有効化の可否を確認したい。

## 🤖 OpenAI Codex の更新
- **rust-v0.179.0（12/17・正式版）**: `$openai-docs` スキルの移行・プロンプト指針を更新。ホストが渡す指示にセッション単位の明示的な分離を追加。`skills.list` がローカルパスを出さずにホストのスキルを列挙できる。 https://github.com/openai/codex/releases/tag/rust-v0.179.0
- **rust-v0.178.0（12/15・正式版）**: `codex exec --json` が従来欠けていたツール呼び出し・フックのプロンプト・サブエージェントの動きを出力し、警告とエラーを区別可能に。チャットの切替・再開・分岐で権限とワークスペースを保持。 https://github.com/openai/codex/releases/tag/rust-v0.178.0
- v0.180.0 のアルファ版（プレリリース）が連日出ている。実験用のため通常利用は正式版を。

## 📐 AGENTS.md 規格の動き
- agentsmd/agents.md（Organization、MIT、Star 26,105、作成 2025-08-19、最終 push 2026-09-10）は**今週もコミットなし**。規格は安定期とみられる（筆者の見立て）。
- 周辺の動き：Claude Code が `/cd` 後の `AGENTS.md` 読み込みと関連フックを修正（v2.1.346）、Codex はホスト指示の分離を追加。ツール側の読み込み挙動の作り込みが続いている。
- 次に見る点：対応ツールの追加、規格側の更新再開。

## 🧭 書き方・運用のベストプラクティス
今週は補助の Web 検索を行わず、取得データと公式ドキュメントの定番知見に基づく。
1. **メモリは並行編集に注意。** 複数セッションが同じ MEMORY.md を触ると上書きが起き得た（v2.1.347 で修正）。古いバージョンでは1セッション運用が安全。 https://github.com/anthropics/claude-code/releases/tag/v2.1.347
2. **CLAUDE.md は小さく保つ。** 大きな変更後に会話が失敗した事例が修正された（v2.1.346）。コードから分かることは書かず、200行未満が目安。 https://code.claude.com/docs/en/memory
3. **細かい権限は文章でなくルールで。** MCP ツールの引数単位の deny／ask（v2.1.352）で「特定リポジトリだけ許可」のような制御が仕組み化できる。 https://github.com/anthropics/claude-code/releases/tag/v2.1.352
4. **安全面:** 認証情報・接続文字列は設定ファイルに書かない。外部ページ経由のプロンプトインジェクション（悪意ある指示の混入）対策として、取得先の許可リストと権限ルールで防ぐ。 https://claude.com/resources/articles/using-claude-md-files
5. **スキル内の `$数字` に注意。** 金額表記が引数に置換され得る（v2.1.347）。 https://github.com/anthropics/claude-code/releases/tag/v2.1.347

### 人気のコンテキスト／ハーネス系リポジトリ（取得時点）
- affaan-m/ECC — Star 324,671 / MIT / 作成 2026-01-18 / 最終更新 2026-12-18 / User
- deepseek-ai/deepseek-harness — Star 297,183 / MIT / 作成 2026-08-13 / 最終更新 2026-12-17 / Organization
- NousResearch/hermes-agent — Star 274,208 / ライセンス表示 NOASSERTION（API が判定できず） / 作成 2025-07-22 / 最終更新 2026-12-18 / Organization
- DietrichGebert/ponytail — Star 215,948 / MIT / 作成 2026-06-12 / 最終更新 2026-12-14 / User
- Graphify-Labs/graphify — Star 162,418 / Apache-2.0 / 作成 2026-04-03 / 最終更新 2026-12-18 / Organization
- garrytan/gstack — Star 144,832 / MIT / 作成 2026-03-11 / 最終更新 2026-12-18 / User

※ 第三者製のスキル／ツールです。**導入前に信頼性チェック（コード目視・作者・ライセンス）を。** Star数が多くても安全の保証にはなりません。

## 🔧 活用の示唆
- （筆者の見立て）メモリ上書き・AGENTS.md 読み込み漏れ・巨大 CLAUDE.md の失敗が続けて直った。「記憶が消えた／指示が効かない」場合は、まず最新版への更新を試す価値がある。
- 観測基盤（OTel）へ出す情報が増えている。システムプロンプトの出力は既定オフだが、有効化する前に機密が含まれないか確認したい。
- 引数単位の権限ルールは、外部サービス連携の「やってよい範囲」を最小にする手段として有効。

## ℹ この記事の見方
- 取得方法: GitHub 公式API（リリース・リポジトリ情報）で取得した latest.json を一次情報とし、公式ドキュメントで補足。数値（Star数等）は取得時点（2026-12-19）の値。
- リリースノートの要約は筆者による意訳。詳細は各リリースページで確認を。
- 前週（12/12号）の v2.1.339〜345 の続報として、v2.1.346 以降を扱った。
- 取得できなかった情報源: なし。今週は補助の Web 検索を行っていない。

## 出典
- https://github.com/anthropics/claude-code/releases
- https://github.com/openai/codex/releases
- https://github.com/agentsmd/agents.md
- https://code.claude.com/docs/en/memory
- https://claude.com/resources/articles/using-claude-md-files

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
