作成日: 2026-12-12 / STATUS: INFO / TOPIC: AICONTEXT / 対象期間: 2026-12-05〜2026-12-12

# AIエージェント設定ファイル（CLAUDE.md / AGENTS.md / MEMORY.md）週次ウォッチ

## 📌 今週のハイライト
- Claude Code が v2.1.339〜v2.1.345 の範囲で4リリース（12/7〜12/10）。**CLAUDE.md の読み込み不具合の修正**（`@import` の直後に句読点があると読めない問題、SessionStart フックが作る CLAUDE.md が読まれない問題）が入った。
- 管理者向け設定が拡充：`lockedEffortLevel`（推論の強さを組織で固定）、`permissions.webFetchAllowRulesSkipAsk`（許可したサイトは確認なしで取得）、フックが受け取る情報に `model` と `context_window_size` を追加。
- 設定の安全面：スキル／コマンド／エージェントの冒頭定義（frontmatter）が 64 KB 超だと読み込まれなくなった。
- OpenAI Codex は正式版 v0.175.0・v0.177.0 など。プラグインがフックを宣言可能に、プロジェクト指示（AGENTS.md 等）の読み込み待ち時間を5分に延長。
- AGENTS.md 規格リポジトリは今週もコミットなし（最終更新 2026-09-10）。前週（12/5号）の「フック／圧縮の堅牢化」の流れは継続。

## 📝 Claude Code の更新（設定ファイル・メモリ・フック・サブエージェント関連）
リリース一覧: https://github.com/anthropics/claude-code/releases

- **v2.1.345（12/10）**
  - 管理設定に `permissions.webFetchAllowRulesSkipAsk` を追加。他のサイトは確認を求めつつ、許可したサイトだけ確認なしで取得できる。
  - ツール／権限／Stop フックが受け取る情報に `model` と `context_window.context_window_size` を追加。モデルや残り容量に応じた分岐がフックで書ける。
  - 修正: フックの失敗が無言になる問題（失敗が表示され、終了コード2の `async` フックのメッセージが Claude に届く）、`/cd` 後にプロジェクト設定のフックの `$CLAUDE_PROJECT_DIR` がずれる問題、**SessionStart フックが作った CLAUDE.md が読まれない問題**、サブエージェントが通常の Bash（ループや `source`）を拒否する問題、スケジュールタスク内のサブエージェントがタスク全体を実行してしまう問題。
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.345
- **v2.1.341（12/9）**
  - 修正: 管理／ユーザー設定の `"defaultMode": "default"` なのに auto モードで始まる問題（手動モードで始まるように）、画像や大きなファイルが多い会話で圧縮が失敗する問題、Claude が `settings.json` への他プログラムの編集を巻き戻す問題、打ち間違えた権限ルールが警告前に消える問題。
  - 改善: 圧縮（コンパクション。長い会話を要約してコンテキストを節約する処理）が高速化（`/compact`・自動圧縮・`/rewind` が下書きなしで直接要約を書く）。
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.341
- **v2.1.340（12/8）**
  - 管理設定 `lockedEffortLevel`（組織で effort＝推論の強さを固定）を追加。管理者向けの警告も追加（組織設定のプラグインを入れられない時など）。
  - 変更: 第三者マーケットプレイスのプラグインは、一覧の編集が新バージョンか再インストールまで反映されない。**スキル／コマンド／エージェントの frontmatter が 64 KB を超えると読み込まれない**（`/status` で対象ファイルが分かる）。
  - 修正: auto モードがフックで変更された操作を拒否する問題、`localhost` の HTTP フックが拒否される問題。
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.340
- **v2.1.339（12/7）**
  - 修正: **CLAUDE.md の Markdown `@import` が、直後にカンマやピリオドがあると読み込まれない問題**、Stop フックの `last_assistant_message` に前のターンの返信が入る問題、日本語などの入力が権限確認画面で失われる問題。
  - 改善: サブエージェント起動時に、頼んでいないのに高価なモデルを選びにくくなった。大量のファイルがあるフォルダでのメモリ使用量を改善。
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.339

**運用への影響:** 「CLAUDE.md に書いたのに効いていない」現象の原因（import 記法、フック生成ファイル、巨大な定義ファイル）が複数修正された。以前に効かなかった設定は再確認する価値がある。

## 🤖 OpenAI Codex の更新
- **rust-v0.177.0（12/11・正式版）**: 導入済みプラグインを `/plugins` で検索・メンション可能（Cloud）。自動圧縮中に送ったステアリング（途中の指示）が次のリクエストに確実に届く。**プロジェクト指示の読み込みに5分まで待つ**（遅い環境での早すぎるタイムアウトを防止）。フックで制御されるシェル／パッチ引数がモデルのメタデータへ漏れないよう修正。 https://github.com/openai/codex/releases/tag/rust-v0.177.0
- **rust-v0.175.0（12/9・正式版）**: Agent Plugins が `plugin.json` でフックを宣言可能（既存のフック承認フローを使用）。`-c` / `--config` は非推奨化され旧設定キー専用に（他は専用フラグか `config.toml` で）。初期の環境コンテキストにサブエージェント一覧を含める。 https://github.com/openai/codex/releases/tag/rust-v0.175.0
- rust-v0.176.1・v0.177.1（12/11）は小規模な修正版（取得データに要約なし）。v0.178.0 のアルファ版が日次で出ている。アルファは実験用のため通常利用は正式版を。

## 📐 AGENTS.md 規格の動き
- agentsmd/agents.md（Organization、MIT、Star 25,961、作成 2025-08-19、最終 push 2026-09-10）は**今週もコミットなし**。規格は安定期とみられる（筆者の見立て）。次に見る点：対応ツールの追加や、Claude Code 側の AGENTS.md 読み込み挙動の変更。
- 前週の整理では、Codex・Cursor・Copilot CLI・OpenCode は既定で読み込み、Gemini CLI は設定が必要。Codex は合計 32 KiB で読み込みを打ち切る。 https://learn.chatgpt.com/docs/agent-configuration/agents-md

## 🧭 書き方・運用のベストプラクティス
今週は新規の調査をせず、取得データに基づく更新点と公式ドキュメントの定番知見を整理する。
1. **import 記法は句読点に注意。** v2.1.339 の修正前は、`@path.md,` のように直後に句読点があると読み込まれなかった。古いバージョンでは import の直後を空白か改行にするのが無難。 https://github.com/anthropics/claude-code/releases/tag/v2.1.339
2. **定義ファイルは小さく。** スキル等の frontmatter は 64 KB 超で無効化される。本文を長くするより、参照ファイルへ分離する。 https://github.com/anthropics/claude-code/releases/tag/v2.1.340
3. **コードから分かることは書かず、200行未満を目安に。** 長いと遵守率が下がる。 https://code.claude.com/docs/en/best-practices / https://code.claude.com/docs/en/memory
4. **守らせたい規則は文章ではなくフック／権限ルールで。** 今週はフックが `model`・コンテキスト容量を受け取れるようになり、強制の幅が広がった。 https://code.claude.com/docs/en/best-practices
5. **安全面:** 認証情報・接続文字列は CLAUDE.md に書かない（システムプロンプトの一部になる）。Web 取得は許可サイトを限定する運用（`webFetchAllowRulesSkipAsk` など）が、外部ページ内の悪意ある指示（プロンプトインジェクション）に触れる機会を減らす。 https://claude.com/resources/articles/using-claude-md-files

### 人気のコンテキスト／ハーネス系リポジトリ（取得時点）
- affaan-m/ECC — Star 321,279 / MIT / 作成 2026-01-18 / 最終更新 2026-12-10 / User
- deepseek-ai/deepseek-harness — Star 293,532 / MIT / 作成 2026-08-13 / 最終更新 2026-12-11 / Organization
- NousResearch/hermes-agent — Star 270,652 / ライセンス表示 NOASSERTION（API が判定できず。前週は MIT 表示） / 作成 2025-07-22 / 最終更新 2026-12-11 / Organization
- DietrichGebert/ponytail — Star 209,200 / MIT / 作成 2026-06-12 / 最終更新 2026-12-11 / User
- Graphify-Labs/graphify — Star 159,855 / Apache-2.0 / 作成 2026-04-03 / 最終更新 2026-12-09 / Organization
- garrytan/gstack — Star 143,582 / MIT / 作成 2026-03-11 / 最終更新 2026-12-11 / User

※ 第三者製のスキル／ツールです。**導入前に信頼性チェック（コード目視・作者・ライセンス）を。** Star数が多くても安全の保証にはなりません。

## 🔧 活用の示唆
- （筆者の見立て）設定が「効かない」時は、文面を強めるより先に、import 記法・ファイル生成のタイミング・サイズ上限といった**読み込み側の条件**を疑う方が早い。
- フックがモデル名と残りコンテキスト量を受け取れるようになったため、「容量が逼迫したら警告」「高価なモデルでは重い処理を止める」といった運用ルールを仕組みにしやすい。
- 管理設定（`lockedEffortLevel` 等）が増えており、チーム運用では個人設定と組織設定の優先関係を定期的に確認したい。

## ℹ この記事の見方
- 取得方法: GitHub 公式API（リリース・リポジトリ情報）で取得した latest.json を一次情報とし、公式ドキュメントで補足。数値（Star数等）は取得時点（2026-12-12）の値。
- リリースノートの要約は筆者による意訳。詳細は各リリースページで確認を。
- 取得できなかった情報源: なし。今週は補助の Web 検索を行っていない。

## 出典
- https://github.com/anthropics/claude-code/releases
- https://github.com/openai/codex/releases
- https://github.com/agentsmd/agents.md
- https://code.claude.com/docs/en/best-practices
- https://code.claude.com/docs/en/memory
- https://claude.com/resources/articles/using-claude-md-files
- https://learn.chatgpt.com/docs/agent-configuration/agents-md

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
