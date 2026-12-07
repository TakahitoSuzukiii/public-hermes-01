作成日: 2026-12-08 / STATUS: INFO / TOPIC: CLAUDESKILLS / 対象期間: 2026-12-01〜2026-12-08

# Claude Skills(Agent Skills)週次ウォッチ 2026-12-08

## 📌 今週のハイライト
- **anthropics/skills に2件の更新**: `claude-api` スキルが12/1に新モデル・API版(2026-10-21)対応、12/4に「ハーネス監査(harness audit)・画像入力(vision)・SDKサンプル」を追加(コミットメッセージに基づく要約)。
- **Claude Code 2.1.337(12/4)**: 実行中のスキルを「Run in background(バックグラウンド実行)」できるように(Desktop/クラウド/Remote Controlセッション)。`/plugin install` にgitアドレスを直接貼ってプラグインを導入可能に。
- 規格リポジトリ agentskills/agentskills は今週も更新なし(最終更新 2026-11-04)。
- 前週の「Skills over MCP(ベータ)」は、2.1.337 でも「MCPサーバ由来スキルが、レート制限時に消える不具合の修正」が入るなど改善が続く。

## 🧩 公式の動き
**リポジトリ(取得時点の値)**
- anthropics/skills: コミット2件、リリースなし。最終更新(pushed)2026-12-04。Star 205,471 / Fork 24,078 / ライセンス明記なし / Organization。
  - 12/4「Update claude-api skill: harness audit, vision, and SDK examples (#2335)」: Claude APIアプリ開発用スキルに、エージェントの実行基盤(ハーネス)の点検、画像入力、SDK利用例が追加された。https://github.com/anthropics/skills/commit/c82f95bc9d46711013adb11f692bcd915f559ce0
  - 12/1「Update claude-api skill: Claude Fable 5.2, API version 2026-10-21, and new guides (#2327)」(前週からの続報。詳細は前週記事参照)。https://github.com/anthropics/skills/commit/6e83444ffacecd38b93d1be8381967de84a427f6
- agentskills/agentskills(規格): 更新なし。最終更新 2026-11-04。Star 27,968 / Apache-2.0 / Organization。

**Claude / Claude Code 側の機能更新(公式の更新履歴ページの記載に基づく。本文全体は未確認の部分あり)**
- Claude Code 2.1.337(12/4): スキルの「Run in background」(フロントマターの `background: false` で従来どおり会話内実行に固定可能)。`/plugin install` にgit/`owner/repo`アドレスを指定して即導入。`/plugin` 利用状況ページがプラグインのスキルとそのコンテキスト消費量を表示。
- Claude Code 2.1.335(12/3): クラウドセッションがリポジトリの `.claude/skills` 内のスキル・プラグインを読み込めるように。
- 組織管理: 組織がブロックしているプラグインに対しては、設定オプション指定も拒否される挙動に変更。
- Skills over MCP(11/24〜ベータ): MCPサーバがスキルを配布できる。Team/Enterpriseでは管理者が有効化するまでオフ。

## 🌱 注目のスキル集・新着リポジトリ
(取得した候補のうち、スキルとの関係が薄い・用途が偏る・内容が不透明なものを除き8件。除外例: Star数が突出して高いが用途が逆コンパイル系で中身の確認が必要なもの等。Star数は取得時点。前週とほぼ同顔ぶれ)
- **affaan-m/ECC** — エージェント性能最適化(スキル・メモリ・セキュリティ等)の仕組み。Star 318,308 / MIT / 作成 2026-01-18 / 最終更新 2026-12-07 / User。https://github.com/affaan-m/ECC
- **nextlevelbuilder/ui-ux-pro-max-skill** — UI/UX設計の知見を与えるスキル。Star 160,428 / MIT / 作成 2025-11-30 / 最終更新 2026-12-07 / Organization。https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- **Graphify-Labs/graphify** — コードや文書を検索可能な知識グラフにする `/graphify`。Star 158,131 / Apache-2.0 / 作成 2026-04-03 / 最終更新 2026-12-06 / Organization。https://github.com/Graphify-Labs/graphify
- **garrytan/gstack** — レビュー・QA・破壊的コマンドのガード等でエージェント生成コードの信頼性を高める。Star 142,815 / MIT / 作成 2026-03-11 / 最終更新 2026-12-07 / User。https://github.com/garrytan/gstack
- **Leonxlnx/taste-skill** — 参考画像とブラウザ確認でデザイン品質を上げる。Star 126,732 / MIT / 作成 2026-02-19 / 最終更新 2026-12-04 / User。https://github.com/Leonxlnx/taste-skill
- **addyosmani/agent-skills** — 実務的なエンジニアリングスキル集。Star 123,262 / MIT / 作成 2026-02-15 / 最終更新 2026-12-03 / User。https://github.com/addyosmani/agent-skills
- **pbakaus/impeccable** — デザイン用語でエージェントを操作・レビュー。Star 123,482 / Apache-2.0 / 作成 2025-11-16 / 最終更新 2026-12-07 / User。https://github.com/pbakaus/impeccable
- **mvanhorn/last30days-skill** — Reddit・YouTube等を横断し直近30日の話題を調査。Star 81,847 / MIT / 作成 2026-01-23 / 最終更新 2026-12-07 / User。https://github.com/mvanhorn/last30days-skill

⚠ 第三者製です。導入前に信頼性チェック(コード目視・作者・ライセンス)を。Star数が極端に多い/短期間で急増したものも、数値だけで信頼せず中身を確認してください。

## 🛡 安全に使うために
- スキルは「指示書(SKILL.md)+実行スクリプト」。野良スキルは **任意コード実行・不審な外部通信・認証情報(トークン等)の窃取** の入口になり得ます。
- 今週はスキルを「バックグラウンドで自動実行」できる機能や、gitアドレスからの即時プラグイン導入が追加されました。便利な反面、**内容を確認せずに実行されるまでの距離が縮まる**ため、導入前の確認がより重要です(筆者の見立て)。
- 導入前チェック: ①Star/Fork(急増の有無) ②作者(Organization/実績/アカウント作成日) ③最終更新日 ④ライセンス(anthropics/skills のように明記がない例もある) ⑤`scripts/`とSKILL.mdの目視(難読化、curl等の外部送信、環境変数・秘密鍵の参照がないか)。
- 組織で使う場合は、公式が用意するブロック/許可ルールで導入元を制限できます。

## 🔧 活用の示唆(Hermes/Claude Code)
(筆者の見立て)
- 公式の `claude-api` スキルは、モデル名・API版・サンプルに追随して頻繁に更新される。AIエージェント基盤では、公式スキルの差分を定期確認する仕組みがあると、古い手順の使い続けを防げる。
- 長時間かかる処理を行うスキルは、バックグラウンド実行を前提に「結果の受け取り方」を設計しておくと運用しやすい。
- 外部スキルは「必要なものだけ・コミット固定」で取り込むのが、安全性とコンテキスト消費の両面で有利。
- 次に見るべき点: 規格(agentskills)の更新有無、Skills over MCP の正式版化、`claude-api` スキルの次回更新。

## ℹ この記事の見方
- 取得方法: GitHub 公式API(リポジトリのメタ情報・コミット・リリース・検索)。Claude側の更新は公式の更新履歴ページ等をWeb検索で確認(検索結果の抜粋ベース)。
- Star数等は取得時点(2026-12-08)の値。
- 取得できなかった情報源: なし(8/8 成功)。

## 出典
- https://github.com/anthropics/skills
- https://github.com/anthropics/skills/commit/c82f95bc9d46711013adb11f692bcd915f559ce0
- https://github.com/anthropics/skills/commit/6e83444ffacecd38b93d1be8381967de84a427f6
- https://github.com/agentskills/agentskills
- https://code.claude.com/docs/en/changelog
- https://github.com/anthropics/claude-code/releases
- https://claude.com/changelog?product=claude-code
- https://api.github.com/ (リポジトリ・検索API)

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
