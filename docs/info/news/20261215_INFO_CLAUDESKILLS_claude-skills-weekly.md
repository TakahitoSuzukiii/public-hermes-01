作成日: 2026-12-15 / STATUS: INFO / TOPIC: CLAUDESKILLS / 対象期間: 2026-12-08〜2026-12-15

# Claude Skills(Agent Skills)週次ウォッチ 2026-12-15

## 📌 今週のハイライト
- **公式リポジトリ(anthropics/skills)と規格(agentskills)は今週コミット・リリースなし**。「今週は小さな動き」です(anthropics/skills 最終更新 2026-12-04、agentskills 最終更新 2026-11-04)。
- 一方、**Claude Code 本体は 12/7〜12/11 に 2.1.339〜2.1.346 が出て、スキル周りの不具合修正・挙動変更が多数**入りました(公式更新履歴より)。
- 特に注意: `claude -p`(非対話実行)で、スキルの実行準備(シェルコマンド等)が失敗した場合に**終了コードが 1(失敗)になる**よう変更。自動化に組み込んでいる場合は影響を確認してください。
- 安全面: 「auto mode(自動承認モード)」がスキル/コマンド/エージェント内に書かれたフックの承認を無視するようになり、フロントマター(SKILL.md 冒頭の設定部)が 64KB を超えるスキルは読み込まれなくなりました。

## 🧩 公式の動き
**リポジトリ(取得時点の値)**
- anthropics/skills: コミット0件、リリースなし。最終更新(pushed)2026-12-04。Star 208,034 / Fork 24,370 / ライセンス明記なし / Organization。前週(12/1〜12/4)の `claude-api` スキル更新からの続報は無し。
- agentskills/agentskills(規格): 更新なし。最終更新 2026-11-04。Star 28,143 / Fork 2,125 / Apache-2.0 / Organization。

**Claude Code 側の更新(公式の更新履歴ページの記載に基づく。各項目がどのバージョンかの特定はできていません)**
- 不具合修正:
  - `/login` など組み込みコマンドを `/` メニューから選ぶと、同名のスキルが実行されてしまう問題を修正。
  - `context: fork`(別の作業枠でスキルを実行する設定)のスキルが、`maxTurns`(最大ターン数)に達しても「成功」とだけ報告する問題を修正。
  - Write/Edit で保存した直後のスキルを呼ぶと「Unknown skill」になる問題を修正。
  - テレメトリ(利用状況送信)をオフにしていると claude.ai アカウントのプラグイン/スキルが同期されない問題を修正。
- 挙動変更:
  - プロジェクト/プラグイン由来のスキル・コマンド・エージェントは、冒頭のフロントマターが 64KB 超だと読み込まれない(`/status` で対象ファイルを確認可能)。
  - auto mode は、スキル・コマンド・エージェント内のフックによる承認を無視(設定ファイルやプラグインのフックは引き続き承認可)。
  - Windows: Bash の `\`(バックスラッシュ)の扱いが Git Bash に合わせて変更。スキル内に `\\` を含むコマンドがある場合は要確認。
- 周辺: `claude mcp get` が認証トークン等を `[REDACTED]` に伏せるように。プラグイン削除時に保存済みの秘密情報が残る可能性の警告が追加。
- 出典: https://code.claude.com/docs/en/changelog (最終更新表示 2026-12-12)

**Web検索での補足**: 公式ブログ「Unhobbling agent harnesses」(エージェント基盤=ハーネスに過剰な指示を足さず、モデルの邪魔をしない設計の考え方)が公開されていました(本文は未精読。表題・概要のみ確認)。https://claude.dev/blog/unhobbling-agent-harnesses/

## 🌱 注目のスキル集・新着リポジトリ
(候補から、用途が偏る・中身の確認が難しい・スキルとの関係が薄いものを除き8件。除外: 逆コンパイル系で Star 数が突出しているもの、業務管理アプリ、動画編集アプリ等。Star数は取得時点、前週とほぼ同顔ぶれで微増)
- **affaan-m/ECC** — エージェント性能最適化(スキル・記憶・セキュリティ等)の仕組み。Star 322,842 / MIT / 作成 2026-01-18 / 最終更新 2026-12-14 / User。https://github.com/affaan-m/ECC
- **nextlevelbuilder/ui-ux-pro-max-skill** — UI/UX設計の知見を与えるスキル。Star 163,715 / MIT / 作成 2025-11-30 / 最終更新 2026-12-14 / Organization。https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- **Graphify-Labs/graphify** — コードや文書・設定を検索可能な知識グラフにする `/graphify`。Star 160,905 / Apache-2.0 / 作成 2026-04-03 / 最終更新 2026-12-13 / Organization。https://github.com/Graphify-Labs/graphify
- **garrytan/gstack** — レビュー・QA・破壊的コマンドのガード等でエージェント生成コードの信頼性を高める。Star 144,015 / MIT / 作成 2026-03-11 / 最終更新 2026-12-14 / User。https://github.com/garrytan/gstack
- **Leonxlnx/taste-skill** — 参考画像とブラウザ確認でデザイン品質を上げる。Star 129,261 / MIT / 作成 2026-02-19 / 最終更新 2026-12-14 / User。https://github.com/Leonxlnx/taste-skill
- **pbakaus/impeccable** — デザイン用語でエージェントを操作・レビュー。Star 126,510 / Apache-2.0 / 作成 2025-11-16 / 最終更新 2026-12-14 / User。https://github.com/pbakaus/impeccable
- **tt-a1i/archify** — アイデアやコードを図や1ページ回答にする(10種類の図)。Star 110,230 / Apache-2.0 / 作成 2026-04-15 / 最終更新 2026-12-14 / User。https://github.com/tt-a1i/archify
- **mvanhorn/last30days-skill** — Reddit・YouTube等を横断し直近30日の話題を調査。Star 84,416 / MIT / 作成 2026-01-23 / 最終更新 2026-12-14 / User。https://github.com/mvanhorn/last30days-skill

⚠ 第三者製です。導入前に信頼性チェック(コード目視・作者・ライセンス)を。Star数が極端に多い/短期間で急増したものも、数値だけで信頼せず中身を確認してください。

## 🛡 安全に使うために
- スキルは「指示書(SKILL.md)+実行スクリプト」。野良スキルは **任意コード実行・不審な外部通信・認証情報(トークン等)の窃取** の入口になり得ます。
- 今週の公式変更は、スキル内フックの承認を auto mode が無視する、フロントマター 64KB 制限など、**スキル由来の暴走・肥大を抑える方向**です(筆者の見立て)。ただし完全な防御ではなく、導入側の確認は引き続き必要です。
- 導入前チェック: ①Star/Fork(急増の有無) ②作者(Organization/実績/アカウント作成日) ③最終更新日 ④ライセンス(anthropics/skills のように明記がない例もある) ⑤`scripts/`とSKILL.mdの目視(難読化、curl等の外部送信、環境変数・秘密鍵の参照、フックの定義がないか)。
- 導入後も、更新で中身が変わり得るため、コミットを固定して取り込むのが安全です。

## 🔧 活用の示唆(Hermes/Claude Code)
(筆者の見立て)
- `claude -p` の終了コード変更は、スキルを定期ジョブで呼ぶ運用では「失敗がきちんと検知できる」改善です。一方で既存の自動化が急に失敗扱いになる可能性があるため、ジョブ側の失敗通知を確認しておくと安心です。
- スキルを自作・管理する場合は、フロントマターを短く保ち(64KB は十分に余裕を持つ)、`context: fork` を使うなら最大ターン到達時の挙動を確認しましょう。
- 次に見るべき点: anthropics/skills の次回更新(`claude-api` スキルの追随)、規格(agentskills)の更新、Skills over MCP(MCPサーバ経由のスキル配布)の正式版化。

## ℹ この記事の見方
- 取得方法: GitHub 公式API(リポジトリのメタ情報・コミット・リリース・検索)。Claude Code 側は公式更新履歴ページとWeb検索の抜粋で確認(各項目のバージョン対応は未特定)。
- Star数等は取得時点(2026-12-15)の値。
- 取得できなかった情報源: なし(8/8 成功)。

## 出典
- https://github.com/anthropics/skills
- https://github.com/agentskills/agentskills
- https://code.claude.com/docs/en/changelog
- https://claude.dev/blog/unhobbling-agent-harnesses/

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
