作成日: 2026-12-04 / STATUS: INFO / TOPIC: CLAUDESKILLS / 対象期間: 2026-11-27〜2026-12-04

# Claude Skills(Agent Skills)週次ウォッチ 2026-12-04

## 📌 今週のハイライト
- **anthropics/skills に1件の更新**: `claude-api` スキルが新しいモデル名・API版(2026-10-21)・新ガイドに対応(12/1)。
- 規格リポジトリ agentskills/agentskills は今週更新なし(最終更新 2026-11-04)。
- 前週の「Skills over MCP(公開ベータ)」「Plugins ページ統合」の続報は、公式の更新履歴ページで確認できる範囲では目立った追加なし(本文までは未確認)。
- 人気スキル集は引き続き活発(多くが数日以内に更新)。全体として「今週は小さな動き」。

## 🧩 公式の動き
**リポジトリ(取得時点の値)**
- anthropics/skills: コミット1件、リリースなし。最終更新(pushed)2026-12-03。Star 204,274 / Fork 23,935 / ライセンス明記なし / Organization。
  - 12/1「Update claude-api skill: Claude Fable 5.2, API version 2026-10-21, and new guides (#2327)」: Claude API を使うアプリ開発用スキルが、最新モデルと API バージョンに追随し、ガイドが追加された。(コミットメッセージに基づく要約。詳細な中身は未確認)
  - https://github.com/anthropics/skills/commit/6e83444ffacecd38b93d1be8381967de84a427f6
- agentskills/agentskills(規格の仕様書): 更新なし。最終更新 2026-11-04。Star 27,875 / Apache-2.0 / Organization。

**Claude 側の機能更新**
- 前週に紹介した Skills over MCP・Plugins 統合の続報として、公式の更新履歴(release notes)には、MCP の「tasks」(長時間処理の背景実行)がチャットや Claude Code on the web で使えるようになった旨の記載が検索結果の抜粋で確認できた(詳細未確認)。
- 今週、Skills 機能そのものの大きな新規発表は、確認できた範囲ではなし。

## 🌱 注目のスキル集・新着リポジトリ
(取得した候補から、スキルと直接関係しない・宣伝色や用途の偏りが強いものを除き8件。Star数は取得時点)
- **affaan-m/ECC** — エージェントの性能最適化(スキル・メモリ・セキュリティ等)をまとめた仕組み。Star 316,309 / MIT / 作成 2026-01-18 / 最終更新 2026-12-01 / User。https://github.com/affaan-m/ECC
- **nextlevelbuilder/ui-ux-pro-max-skill** — UI/UX設計の知見を与えるスキル。Star 158,602 / MIT / 作成 2025-11-30 / 最終更新 2026-12-04 / Organization。https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- **Graphify-Labs/graphify** — コードやドキュメントを検索可能な知識グラフにする `/graphify` スキル。Star 156,935 / Apache-2.0 / 作成 2026-04-03 / 最終更新 2026-12-03 / Organization。https://github.com/Graphify-Labs/graphify
- **garrytan/gstack** — レビュー・QA・破壊的コマンドのガードなどで、エージェントが書いたコードの信頼性を上げる仕組み。Star 142,481 / MIT / 作成 2026-03-11 / 最終更新 2026-12-04 / User。https://github.com/garrytan/gstack
- **Leonxlnx/taste-skill** — 参考画像とブラウザ確認でデザインの質を上げるスキル。Star 125,477 / MIT / 作成 2026-02-19 / 最終更新 2026-12-04 / User。https://github.com/Leonxlnx/taste-skill
- **addyosmani/agent-skills** — コーディングエージェント向けの実務的エンジニアリングスキル集。Star 122,573 / MIT / 作成 2026-02-15 / 最終更新 2026-12-03 / User。https://github.com/addyosmani/agent-skills
- **pbakaus/impeccable** — デザイン用語でエージェントを操作・レビューするスキル。Star 121,871 / Apache-2.0 / 作成 2025-11-16 / 最終更新 2026-12-04 / User。https://github.com/pbakaus/impeccable
- **mvanhorn/last30days-skill** — Reddit・YouTube等を横断して直近30日の話題を調べるスキル。Star 80,541 / MIT / 作成 2026-01-23 / 最終更新 2026-12-04 / User。https://github.com/mvanhorn/last30days-skill

⚠ 第三者製です。導入前に信頼性チェック(コード目視・作者・ライセンス)を。個人(User)運営のものは特に scripts/ の中身を確認してください。なお、Star数が極端に多く短期間で急増したリポジトリは、数値だけで信頼せず中身を確認するのが無難です。

## 🛡 安全に使うために
- スキルは「指示書(SKILL.md)+実行スクリプト」。野良スキルは **任意コード実行・不審な外部通信・認証情報(トークン等)の窃取** の入口になり得ます。
- 今週のように人気スキル集が連日更新される状況では、「以前確認した版」と「今の版」が別物になり得ます。更新のたびに自動で取り込む設定は避け、バージョン(コミット)を固定する運用が安全です。
- 導入前チェック: ①Star/Fork(極端な急増がないか) ②作者(Organization/実績/アカウント作成日) ③最終更新日 ④ライセンス(anthropics/skills のように明記がない例もあるため確認) ⑤`scripts/` と SKILL.md の目視(難読化、curl等の外部送信、環境変数・秘密鍵の参照がないか)。

## 🔧 活用の示唆(Hermes/Claude Code)
(筆者の見立て)
- `claude-api` のように、公式スキルは API の版やモデル名の変更に追随して更新される。AIエージェント基盤では、公式スキルの更新を定期的に差分確認する仕組みがあると、古い手順のまま使い続けるリスクを減らせる。
- 外部スキル集は「全部入れる」より、必要なものだけを固定バージョンで取り込む方が、安全性とコンテキスト消費の両面で有利。
- 次に見るべき点: 規格(agentskills)の更新有無、Skills over MCP の正式版(GA)化、Plugins の Verified ラベルの運用。

## ℹ この記事の見方
- 取得方法: GitHub 公式API(リポジトリのメタ情報・コミット・リリース・検索)。Claude側の更新は公式の更新履歴ページ等をWeb検索で確認(検索結果の抜粋ベースで、本文全体は未確認の部分あり)。
- Star数等は取得時点(2026-12-04)の値。
- 取得できなかった情報源: なし(8/8 成功)。

## 出典
- https://github.com/anthropics/skills
- https://github.com/anthropics/skills/commit/6e83444ffacecd38b93d1be8381967de84a427f6
- https://github.com/agentskills/agentskills
- https://support.claude.com/en/articles/12138966-release-notes
- https://code.claude.com/docs/en/changelog
- https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview
- https://api.github.com/ (リポジトリ・検索API)

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
