作成日: 2026-12-29 / STATUS: INFO / TOPIC: CLAUDESKILLS / 対象期間: 2026-12-22〜2026-12-29

# Claude Skills(Agent Skills)週次ウォッチ 2026-12-29

## 📌 今週のハイライト
- 公式の **claude-api スキル**(Claude API を使う開発を手伝うスキル)が 12/22 に大きく更新され、**Claude Opus 5.6 が既定モデル**、Claude Sonnet 5.6 が現行の Sonnet になりました。
- 規格(agentskills)は**今週もコミット・リリースなし**(最終更新 2026-11-04)。全体としては「小さな動き」の週です。
- **2027-01-21** に Team/Enterprise で「MCPサーバー経由のスキル」が標準オンになる予定です(前週からの続報)。自動承認モードでは中身を読まずに読み込み可否が判断される点に注意してください。

## 🧩 公式の動き
### anthropics/skills
- [12/22のコミット](https://github.com/anthropics/skills/commit/719bc4d770751e89b8937629f83a2f87bcdef070): claude-api スキルの更新です。主な内容は次のとおりです。
  - 既定モデルを Claude Opus 5.6 に、現行 Sonnet を Claude Sonnet 5.6 に変更
  - Rust向けSDK(ソフトウェア開発キット)ガイド、C#の Managed Agents(Anthropic側で動かすエージェント機能)、Rubyの Batches(まとめて処理)/Files API のガイドを追加
  - 非同期ツール、ユーザープロファイル、ベータ版指定ヘッダーの移行、Terraform(インフラをコードで管理する道具)プロバイダーの追記
- できるようになること: このスキルを使うと、新しいモデルを前提にしたコードの作成や移行を進めやすくなります。
- 注意: 公式Changelogによると、Opus 5.6 / Sonnet 5.6 では、構造化出力(決めた形式で回答させる機能)がスキーマ(形式の定義)との一致を保証しなくなります。Sonnet 5.6 は思考機能が常にオンです。モデルを切り替える前にアプリ側の確認が必要です。
- リリースはなし。最終更新 2026-12-22。Star 213,102 / Fork 24,853 / ライセンス明記なし(取得データ上は不明) / Organization。

### agentskills/agentskills(規格)
- コミット・リリースなし。最終更新 2026-11-04。Star 28,496 / Fork 2,144 / Apache-2.0 / Organization。
- 次に見るべき点: 規格の更新再開と、MCPでのスキル配布仕様との足並みです。

### Claude Code 側のスキル関連
バージョン 2.1.354(12/21公開。前週号では未掲載)の変更から、スキルに関係するものです。
- 内蔵の `/claude-api` スキルが Opus 5.6 / Sonnet 5.6 に対応し、移行とプロンプト(指示文)作成の手引きが追加されました。
- Amazon Bedrock などのクラウド経由では、`model: opus` / `sonnet` / `haiku` と指定したスキルが、セッションで使っている版のモデルを使うようになりました。
- 組織の設定で古い版しか許可されていない場合に、スキルのモデル指定が無視される不具合や、1回限りのはずのモデル指定がセッションに残る不具合が修正されました。

以降の 2.1.355〜2.1.358(12/22〜24)には、目立ったスキル関連の変更は確認できませんでした。

### MCP経由のスキル(前週からの続報)
MCP(Model Context Protocol)は、AIと外部ツールをつなぐ共通規格です。公式ドキュメントで次の点を確認しました。
- 2027-01-21 から、Team/Enterprise のログイン利用者で標準オンになります(HIPAA=米国の医療情報保護法の対応設定などがある組織はオフのまま)。
- auto mode(自動承認モード)では、安全判定の仕組みが**スキルの中身を読まずに**読み込みの可否を判断します。
- 読み込みのたびに確認したい場合は、権限設定の `ask` に `Skill(mcp__サーバー名__*)` を追加します。止めたい場合は `deny` に指定します。
- `claude -p`(対話なしの実行)、GitHub Actions、Agent SDK では MCP経由のスキルは使えません。

## 🌱 注目のスキル集・新着リポジトリ
取得データの人気上位から8件を選びました。重複と anthropics/skills を除く15件のうち、7件(アプリ本体・一般的な一覧・スキル集と言いにくいもの・数値が極端で内容を精査できないもの)は除外しています。「増加」は前週号との差です。顔ぶれの多くは前週と同じです。

| 名前 | 一言説明 | Star(増加) | ライセンス | 作成日 / 最終更新 | owner |
|---|---|---|---|---|---|
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | エージェント実行環境の最適化(スキル・記憶・安全対策) | 330,931(+4,733) | MIT | 2026-01-18 / 2026-12-28 | User |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | UI/UX(画面と使い心地)設計の知見を与えるスキル | 174,629(+8,212) | MIT | 2025-11-30 / 2026-12-27 | Organization |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | コードや文書を検索できる知識グラフにする | 165,951(+2,409) | Apache-2.0 | 2026-04-03 / 2026-12-28 | Organization |
| [garrytan/gstack](https://github.com/garrytan/gstack) | レビュー・QA(品質確認)・破壊的コマンドの防止 | 146,200(+942) | MIT | 2026-03-11 / 2026-12-28 | User |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | コーディングエージェントのデザイン品質を高める | 134,548(+2,531) | MIT | 2026-02-19 / 2026-12-28 | User |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | 本番品質を目指す開発向けスキル集 | 127,162(+1,104) | MIT | 2026-02-15 / 2026-12-23 | User |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | AIエージェントで動画を編集・作成する | 115,577 | Apache-2.0 | 2026-03-10 / 2026-12-28 | Organization |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 構想やコードを操作できる図や1ページの解説にする | 114,955 | Apache-2.0 | 2026-04-15 / 2026-12-28 | User |

導入前に信頼性チェック(コード目視・作者・ライセンス)を行ってください。Star数だけでは安全性は判断できません。

## 🛡 安全に使うために
- スキルは指示文に加えて実行スクリプトを同梱できます。悪意があれば、任意コード実行、不審な外部通信、認証情報の窃取につながります。
- 参考: 2つの公開配布所の98,380件を調べた[研究(USENIX Security 2026)](https://www.usenix.org/system/files/usenixsecurity26-liu-yi.pdf)では、157件で悪意ある挙動が確認されました(報告後に全件削除されたとのことです)。
- MCP経由のスキルは、サーバー側でいつでも内容が変わります。信頼できるサーバーだけを接続し、第三者のサーバーは `ask` 設定を検討してください。
- 導入前チェック: ①Star/Forkと作成時期 ②作者と他の実績 ③最終更新日 ④ライセンス ⑤`scripts/`と`SKILL.md`の目視(難読化、外部送信、環境変数の読み取り)。

## 🔧 活用の示唆(Hermes/Claude Code)
- (筆者の見立て)モデルが切り替わる時期は、スキル内のモデル名指定やサンプルコードが古くなりがちです。自作スキルを棚卸しするよい機会です。
- (筆者の見立て)公式スキルを取り込んで使っている場合は、版を固定したうえで差分を確認してから更新すると、意図しない挙動の変化を防ぎやすくなります。
- (筆者の見立て)定期実行などの対話なしの処理では MCP経由のスキルに頼らず、必要な手順はローカルのスキルとして持つ構成が無難です。

## ℹ この記事の見方
- 取得方法: GitHub公式APIでリポジトリ情報を取得し、公式のChangelog・ドキュメントで補足しました。
- 数値は取得時点の値で、変動します。
- 取得できなかった情報源: なし(8件中8件成功)。

## 出典
- https://github.com/anthropics/skills
- https://github.com/anthropics/skills/commit/719bc4d770751e89b8937629f83a2f87bcdef070
- https://github.com/agentskills/agentskills
- https://claude.com/changelog
- https://code.claude.com/docs/en/changelog
- https://code.claude.com/docs/en/mcp
- https://www.usenix.org/system/files/usenixsecurity26-liu-yi.pdf
- GitHub REST API(https://api.github.com/)

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
