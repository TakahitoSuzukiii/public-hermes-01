作成日: 2026-12-22 / STATUS: INFO / TOPIC: CLAUDESKILLS / 対象期間: 2026-12-15〜2026-12-22

# Claude Skills(Agent Skills)週次ウォッチ 2026-12-22

## 📌 今週のハイライト
- **「MCPサーバー経由のスキル」が正式版(GA: 一般提供)に**(12/18)。MCP(Model Context Protocol、AIと外部ツールをつなぐ共通規格)サーバーが、ツールと一緒に「作業のやり方の手順書(スキル)」をClaudeへ届けられます。Pro/Max/Ultraでは標準オン、Team/Enterpriseは初期オフで、2027-01-21に対象メンバーで標準オンになる予定です。
- 公式リポジトリ(anthropics/skills)と規格(agentskills)は**今週コミット・リリースなし**。リポジトリ側は「小さな動き」でした(最終更新: anthropics/skills 2026-12-17、agentskills 2026-11-04)。
- 関連: Claude Codeの「auto mode(自動承認モード)」は**2027-02-16から、サーバー側の安全確認が必須**になります。ゲートウェイやCIを使う場合は事前の更新確認が必要です。
- 人気リポジトリは「デザイン系」「開発ワークフロー系」のスキル集が引き続き上位を占めています。

## 🧩 公式の動き
**リポジトリ(取得時点の値)**
- anthropics/skills: コミット0件、リリースなし。最終更新(pushed)2026-12-17。Star 210,523 / Fork 24,593 / ライセンス明記なし / Organization。
- agentskills/agentskills(規格): コミット0件、リリースなし。最終更新 2026-11-04。Star 28,330 / Fork 2,126 / Apache-2.0 / Organization。
- 前週(12/15号)に取り上げたClaude Code側のスキル関連修正からの続報として、今週は下記の機能面の動きがありました。

**Claude側の動き(公式Changelogより)**
- **Skills from MCP servers がGA(12/18)**: MCPサーバーを接続すると、そのサーバーが提供するスキルをClaudeが使えるようになります。「ツールだけ渡す」から「ツール+使い方の手順」まで配布できる点が変化です。設定スイッチなしで Pro/Max/Ultra は有効。Team/Enterpriseは管理者が有効化でき、2027-01-21に対象メンバーで標準オンとなります。管理者は、それまでに2つの設定を変更すればオフのまま維持できると案内されています。
- **auto mode の変更予告(12/18)**: 2027-02-16以降、auto modeはサーバー側の安全確認が前提となり、クライアント側の確認だけでは動かなくなります。Claude Code 2.1.345以降への更新、LLMゲートウェイ(中継プロキシ)がリクエスト/応答を改変せずClaudeモデルへ通すこと、CIや`claude -p`を使う環境の更新(Agent SDK TypeScript 0.3.345以降/Python 0.2.192以降、GitHub Actionsは@v1)が案内されています。更新しないと明確なエラーなく失敗する場合があるとのことです。
- 同週のまとめ(12/14〜18)では、Claude Codeのフルスクリーン表示でのキーボード操作、VS Codeでの過去メッセージ表示、ゲートウェイ経由の社内サインイン設定などが挙げられています(スキル直結ではありません)。

## 🌱 注目のスキル集・新着リポジトリ
取得データ上位から、スキル集として中身が確認しやすい8件を選びました(アプリ本体・一般リスト・用途がスキルと言いにくいものは除外。取得した約20件のうち重複を除く約17件から選定)。Star数は取得時点の値です。

| 名前 | 一言説明 | Star | ライセンス | 作成日/最終更新 | owner |
|---|---|---|---|---|---|
| affaan-m/ECC | エージェント実行環境の最適化(スキル・記憶・セキュリティ等) | 326,198 | MIT | 2026-01-18 / 2026-12-21 | User |
| nextlevelbuilder/ui-ux-pro-max-skill | UI/UX設計の知見を与えるスキル | 166,417 | MIT | 2025-11-30 / 2026-12-21 | Organization |
| Graphify-Labs/graphify | コードやドキュメントを検索可能な知識グラフ化(/graphifyスキル) | 163,542 | Apache-2.0 | 2026-04-03 / 2026-12-20 | Organization |
| garrytan/gstack | レビュー・QA・破壊的コマンドのガード等、信頼できるコード出荷の流れ | 145,258 | MIT | 2026-03-11 / 2026-12-21 | User |
| Leonxlnx/taste-skill | デザインの「センス」を与えるスキル(参考画像・ブラウザ確認) | 132,017 | MIT | 2026-02-19 / 2026-12-21 | User |
| pbakaus/impeccable | デザイン用語でエージェントを操作・レビューするスキル | 129,207 | Apache-2.0 | 2025-11-16 / 2026-12-21 | User |
| addyosmani/agent-skills | 本番品質のエンジニアリング用スキル集 | 126,058 | MIT | 2026-02-15 / 2026-12-19 | User |
| mvanhorn/last30days-skill | 複数SNS/サイトを横断して調査するスキル | 86,436 | MIT | 2026-01-23 / 2026-12-21 | User |

URL: https://github.com/<上記の名前> (例: https://github.com/garrytan/gstack)

※Star数が数十万規模のものは、人気の指標として参考にしつつも、**Star数だけで安全性は判断できません**。導入前に信頼性チェック(コード目視・作者・ライセンス)を行ってください。

## 🛡 安全に使うために
- スキルは単なる文章ではなく、`scripts/`の実行ファイルを同梱できます。悪意ある/不備のあるスキルは、**任意コード実行・不審な外部通信・認証情報(APIキー等)の窃取**につながり得ます。
- 今週はMCP経由のスキルがGAになり、**接続したサーバーから手順書が届く**経路が増えました。接続先MCPサーバーの信頼性確認も、スキル導入と同じ重要度で行ってください。
- 導入前チェック: ①Star/Forkと作成時期(急増していないか) ②作者(個人/組織、他の実績) ③最終更新日(放置されていないか) ④ライセンスの明記 ⑤`scripts/`とSKILL.mdの目視(難読化、外部URLへの送信、環境変数の読み取り)。
- 組織では、Team/Enterpriseの標準オン化(2027-01-21)前に、管理者がMCP由来スキルを許可するか決めておくのが安全です。

## 🔧 活用の示唆(Hermes/Claude Code)
- (筆者の見立て)MCP経由でスキルを配れるようになると、社内ツールの「接続口」と「使い方手順」を1か所で管理でき、手順書の配り忘れや版のズレが減らせそうです。
- 一方で、自作エージェント基盤でも「スキルの出所を固定(信頼するサーバー/リポジトリのみ許可)」「実行権限を最小化」する設計が重要になると考えます。
- auto modeのサーバー側確認必須化は、自動化(CI・定期実行)を持つ場合の確認事項です。2027-02-16までに更新計画を立てておくと安心です。

## ℹ この記事の見方
- 取得方法: GitHub公式APIでリポジトリ情報(Star・ライセンス・日付等)を取得し、Claude公式のChangelogページを補助的に確認しました。
- 数値は取得時点の値で、変動します。公式Changelogの内容は要約で、全文転載ではありません。
- 取得できなかった情報源: なし(8件中8件成功)。

## 出典
- https://github.com/anthropics/skills
- https://github.com/agentskills/agentskills
- https://claude.com/changelog
- https://claude.com/changelog/skills-from-mcp-servers-are-generally-available
- https://claude.com/changelog/auto-mode-changes-february-16
- https://code.claude.com/docs/en/changelog
- GitHub REST API(https://api.github.com/)のリポジトリ検索・取得

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
