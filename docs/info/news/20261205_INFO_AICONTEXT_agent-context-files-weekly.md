作成日: 2026-12-05 / STATUS: INFO / TOPIC: AICONTEXT / 対象期間: 2026-11-28〜2026-12-05

# AIエージェント設定ファイル（CLAUDE.md / AGENTS.md / MEMORY.md）週次ウォッチ

## 📌 今週のハイライト
- Claude Code が v2.1.333〜v2.1.337 の5リリース。最新の v2.1.337 では `/plugin install <gitアドレス>` が可能に。組織管理（Enterprise Admin Console）からの**フック配布**、新しい **`Interrupt` フック**、`allowedAdminConsoleOrgUUIDs` 設定が追加。
- 圧縮（コンパクション。長い会話を要約してコンテキストを節約する処理）まわりの修正が継続。`/import` が非UTF-8の既存 CLAUDE.md を壊す不具合も修正。
- OpenAI Codex は正式版 v0.174.0。`/status` の詳細レポート化、署名付きリモートプラグインの検証を追加。次版 v0.176 系のアルファが日次で量産中。
- AGENTS.md 規格リポジトリ自体は今週コミットなし（最終更新 2026-09-10）。ただし対応ツールは広く定着。
- 前週（11/26号）からの続報：フック／圧縮の堅牢化という流れが続いている。

## 📝 Claude Code の更新（設定ファイル・メモリ・フック・サブエージェント関連）
リリース一覧: https://github.com/anthropics/claude-code/releases

- **v2.1.337（12/4）**
  - ターミナルで `/plugin install <git アドレス>`（`git@`・`https://`・`owner/repo` 形式）によりプラグインを導入してすぐ使える。
  - フックが受け取る MCP サーバー情報に `built_in`（Desktop 自身のサーバーか）を追加。
  - 修正: `git status` が遅いフォルダで圧縮後に git のブランチ／状態を失う問題、worktree／サブエージェントが `tests/eval` のようなパスを含むコマンドを拒否する問題、圧縮前のメッセージがフルスクリーンで消える問題。
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.337
- **v2.1.336（12/3）**
  - 組織が Enterprise Admin Console で管理する設定に、**フックとステータスライン**を含められるように。
  - 管理設定 `allowedAdminConsoleOrgUUIDs` 追加。サインイン後に組織設定を適用しつつ、`forceLoginOrgUUID` と違い API キー／トークンの利用も許可する。
  - 自動圧縮が「諦めた」ことを表示する行を追加。`/clear` や圧縮後に古いツール結果がメモリに残る問題を修正。
  - git status が極端に遅いフォルダで、サブエージェントや `/clear` が30秒待つ問題を修正。
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.336
- **v2.1.335（12/3）**
  - **`Interrupt` フックイベント**追加: ターンが中断された際に発火し、人・別セッション・システムのどれが止めたかが分かる。
  - `/claude-api harness-audit`: 旧モデル向けに書かれたエージェント構成コード（ループ上限、サブエージェント、コンテキスト管理等）を探し、差分で修正案を出す。
  - 修正: `/import` が UTF-8 以外の既存 CLAUDE.md を壊す問題、起動時に `~/.claude.json` が I/O エラーで初期化される問題。
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.335
- **v2.1.334（12/1）**: `/config` に Auto-compact window 行を追加。圧縮関連の誤検知（不要な自動圧縮・誤った "Prompt is too long"）、`/context` の表示、`/cd` で worktree 出入り後に新フォルダの CLAUDE.md が読まれない問題などを修正。 https://github.com/anthropics/claude-code/releases/tag/v2.1.334
- **v2.1.333（11/30）**: プラグイン拡張（mods）向けのイベント／API追加が中心（`session.load`・`session.state` 等）。`claude plugin validate` の項目拡充。 https://github.com/anthropics/claude-code/releases/tag/v2.1.333

**運用への影響:** 組織でフックを配れるようになり、「守らせたいルール」を CLAUDE.md の文章ではなく仕組み（フック）で強制しやすくなった。

## 🤖 OpenAI Codex の更新
- **rust-v0.174.0（12/4・正式版）**
  - `/status` がタブ式レポートになり、利用状況・レート制限・現在のチャットで確定している権限を確認／コピーできる。
  - リモートプラグインの導入・更新時に、署名付きアーカイブのダイジェストと署名を**展開前に検証**（供給網攻撃への備え）。
  - サブエージェント向けの非同期メッセージ（オプトイン）など。
  - https://github.com/openai/codex/releases/tag/rust-v0.174.0
- プレリリース: rust-v0.175.0-alpha.24〜28、rust-v0.176.0-alpha.1〜9（12/3〜12/4）。アルファ版は実験用なので、通常利用は正式版を。

## 📐 AGENTS.md 規格の動き
- agentsmd/agents.md（Organization、MIT、Star 25,858、作成 2025-08-19、最終push 2026-09-10）は**今週コミットなし**。規格自体は安定期とみられる（筆者の見立て）。
- 対応状況（第三者の整理、各社公式ドキュメントを根拠としている）: Codex・Cursor・Copilot CLI・OpenCode は既定で読む。Claude Code は v2.1.277 以降で、プロジェクトに CLAUDE.md が無い場合に読む。Gemini CLI は `context.fileName` で追加設定が必要。
  - https://2prompt.app/compatibility/ / https://noteheld.com/guides/one-agents-md-for-every-agent
- Codex は合計 32 KiB（`project_doc_max_bytes`）に達すると以降のファイルを読み込まない。v0.168.0 で超過時の警告が追加済み。 https://learn.chatgpt.com/docs/agent-configuration/agents-md

## 🧭 書き方・運用のベストプラクティス
1. **コードから分かることは書かない。** 書くのは、テスト／型チェックのコマンド、紛らわしい箇所、リポジトリ外の決定事項、2回訂正したこと。 https://code.claude.com/docs/en/best-practices
2. **200行未満を目安に。** 長いと注意が薄まり遵守率が下がる。`@import` は整理に役立つが、読み込み量は減らない。一部にだけ効く規則はパス限定ルールやスキルへ。 https://code.claude.com/docs/en/memory
3. **「守らせたい」ことは文章でなくフック／権限ルールで。** CLAUDE.md は「コンテキスト」であり強制力はない。IMPORTANT と書き足しても効かない場合は、ルール自体をフックへ。 https://code.claude.com/docs/en/best-practices
4. **定期的な棚卸し。** `/doctor prompt-audit`（v2.1.283以降）で旧モデル向けの指示・存在しないファイルへの参照・矛盾を検出できる。学術調査（100リポジトリ）では、肥大化（Context Bloat）が42%、リンタで足りる規則の記述が62%のファイルに見られた。 https://arxiv.org/html/2606.15828v3
5. **安全面:** API キー・認証情報・接続文字列・詳細な脆弱性情報は CLAUDE.md に書かない（システムプロンプトの一部になるため）。 https://claude.com/resources/articles/using-claude-md-files また禁止事項は「Never ～」の禁止形で書くと意図が明確（出典: https://codexguild.com/blog/claude-md-agents-md-best-practices ）。

### 人気のコンテキスト／ハーネス系リポジトリ（取得時点）
- affaan-m/ECC — Star 316,486 / MIT / 作成 2026-01-18 / 最終更新 2026-12-01 / User
- deepseek-ai/deepseek-harness — Star 290,947 / MIT / 作成 2026-08-13 / 最終更新 2026-11-28 / Organization
- NousResearch/hermes-agent — Star 268,324 / MIT / 作成 2025-07-22 / 最終更新 2026-12-04 / Organization
- Graphify-Labs/graphify — Star 157,041 / Apache-2.0 / 作成 2026-04-03 / 最終更新 2026-12-03 / Organization
- garrytan/gstack — Star 142,510 / MIT / 作成 2026-03-11 / 最終更新 2026-12-04 / User

※ 第三者製のスキル／ツールです。**導入前に信頼性チェック（コード目視・作者・ライセンス）を。** Star数が多くても安全の保証にはなりません。

## 🔧 活用の示唆
- （筆者の見立て）フック配布が組織管理に広がったことで、「文章で頼む」から「仕組みで強制する」への移行が主流になりそう。厳守したい規則は洗い出してフック化を検討したい。
- 設定ファイルは「書き足す」より「削る」運用が効く。月1回は `prompt-audit` 等で棚卸しし、複数ツールを併用する場合は AGENTS.md を正本にして各ツール側に1行のアダプタ（import等）を置く形が重複・乖離を防ぎやすい。
- Codex併用なら 32 KiB 上限、Claude Code なら200行目安を意識する。

## ℹ この記事の見方
- 取得方法: GitHub 公式API（リリース・リポジトリ情報）で取得した latest.json を一次情報とし、公式ドキュメントと第三者の整理記事で補足。数値（Star数等）は取得時点（2026-12-05）の値。
- 第三者サイトの互換表は公式ドキュメントを根拠にしているが、最新状況は各公式ページで確認を。
- 取得できなかった情報源: なし。

## 出典
- https://github.com/anthropics/claude-code/releases
- https://github.com/openai/codex/releases
- https://github.com/agentsmd/agents.md
- https://code.claude.com/docs/en/best-practices
- https://code.claude.com/docs/en/memory
- https://claude.com/resources/articles/using-claude-md-files
- https://arxiv.org/html/2606.15828v3
- https://codexguild.com/blog/claude-md-agents-md-best-practices
- https://learn.chatgpt.com/docs/agent-configuration/agents-md
- https://2prompt.app/compatibility/
- https://noteheld.com/guides/one-agents-md-for-every-agent

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
