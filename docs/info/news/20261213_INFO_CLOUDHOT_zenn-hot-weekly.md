作成日: 2026-12-13 / STATUS: INFO / TOPIC: CLOUDHOT / 対象期間: 2026-12-06〜2026-12-13

# Zenn クラウド人気記事 週報（AWS / Google Cloud / Azure / Cloudflare）

## 📌 今週のハイライト
- 全分野で「AIエージェント」（AIが自分で道具を使って作業する仕組み）関連が目立ちました。Google Cloud のSkill/MCP、Azure の Foundry Hosted Agent、AWS の Bedrock 連携などです。
- AWS は re:Invent 2026 の発表まとめ・AWS Context（AIにAWSの知識を与える仕組み）の検証記事が複数出ています。
- Google Cloud はソフトウェアファクトリー（開発の自動化基盤）やエージェントのID管理など、実運用寄りの話題が上位でした。
- Cloudflare は Workers を使った自作ゲートウェイ・プリレンダリング基盤など、「自分で作る」系が人気です。
- Azure は他3分野よりいいね数が小さく、全体に控えめでした。

## 🔥 今週これだけ読む3本
1. **Skill / MCP と計測でたわむれる**（Google Cloud・いいね32）— 今週全分野で最多のいいね。AIに道具（Skill/MCP）を持たせ、効果を測る話題。 https://zenn.dev/google_cloud_jp/articles/8a7c677525092b
2. **Google Cloud で作るソフトウェアファクトリー #1：エージェントの実行基盤構築編**（Google Cloud・27）— 公式系の連載初回で、GKE上にエージェント実行基盤を作る入口。 https://zenn.dev/google_cloud_jp/articles/software-factory-gke-01
3. **K8sで数百Podのローリングアップデートを、最悪30分超から約2分に縮めるまでにやったこと全部**（AWS・15）— 数値の改善幅が具体的で、運用現場で再利用しやすい題材。 https://zenn.dev/kubell/articles/24ee426fe76eca

## 💬 トピック別ホット記事
※ 注: 各節は「週間トレンド」と「新着のいいね順」を統合・重複除去したものです。宣伝色が強い、クラウドとの関連が薄い、またはタイトルから関連を判断できない記事は除外しています（除外数は各節末尾）。要約はタイトルから読み取れる範囲です。

### AWS（新着100件から選定）
- **K8sで数百Podのローリングアップデートを…約2分に縮めるまで**（いいね15・2026-12-09）— Kubernetes（コンテナ運用基盤）の更新時間短縮の工夫。 https://zenn.dev/kubell/articles/24ee426fe76eca
- **AWS Emulator と floci を docker compose で使ってみて感じた設計思想の違い**（15・12-05）— AWSをローカルで模擬するツールの比較。 https://zenn.dev/handy_inc/articles/2b9076b97c68b6
- **AWS Context を試してみた：オントロジーありとなしで、エージェントの答えはどう変わるか**（13・12-05）— AWS公式系アカウントによる検証記事。 https://zenn.dev/aws_japan/articles/aws-context-ontology-handson
- **本番トラフィックを止めずに Deployment から Argo Rollouts へ移行した記録**（12・12-09）— 段階的リリース（Argo Rollouts）への無停止移行。 https://zenn.dev/kubell/articles/c61970c57c2396
- **AWS re:Invent 2026の発表まとめ**（11・12-11）— 年次カンファレンスの発表整理。 https://zenn.dev/gemcook/articles/aws-reinvent-2026-summary
- 除外: 約10件（クラウド固有か判断しづらい記事など）

### Google Cloud（新着57件から選定）
- **Skill / MCP と計測でたわむれる**（32・12-05）— https://zenn.dev/google_cloud_jp/articles/8a7c677525092b
- **Google Cloud で作るソフトウェアファクトリー #1**（27・12-07）— GKE上のエージェント実行基盤構築。 https://zenn.dev/google_cloud_jp/articles/software-factory-gke-01
- **我思う、故に我あり。エージェントアイデンティティ入門**（15・12-10）— AIエージェントの身元・権限管理の入門。 https://zenn.dev/mkj/articles/a793ac52d2183b
- **医療SaaSのセキュリティ改善の一部を振り返る**（13・12-10）— 実運用でのセキュリティ改善の振り返り。 https://zenn.dev/yusekita/articles/ffebd3e304035a
- **Spanner Graph で開発のフィードバックループを回す**（11・12-09）— Cloud Spanner（分散DB）のグラフ機能の活用。 https://zenn.dev/kauche/articles/7d12db5db18345
- 除外: 約3件（他クラウドとの重複掲載の記事など）

### Microsoft Azure（新着20件から選定・母数が少ない）
- **Microsoft Foundry の閉域構成を図解して…通信経路や会話履歴の保存先を理解する**（10・12-07）— 社内ネットワーク限定でAI基盤を使う構成の解説。 https://zenn.dev/microsoft/articles/f1e3bca0b567fe
- **Microsoft 365 Copilot のカスタムエンジンエージェント入門**（9・12-05）— Teamsから自前AIエージェントを呼ぶ方法。 https://zenn.dev/exwzd/articles/20261201-custom-engine-agent
- **Entra Domain Services 利用時の AD の脅威に関する個人の見解**（6・12-06）— ID基盤のセキュリティ考察（脆弱性の詳細はCISA/JPCERT週報を参照）。 https://zenn.dev/microsoft/articles/entra-domain-services-ad-threat-boundaries
- **Docker も ACR も要らない？Foundry Hosted Agent で始めるマネージドなクラウド Agent 実行**（5・12-07）— https://zenn.dev/nttdata_tech/articles/2bebd2d558711c
- **誰の権限で動かす？Hosted Agentで実務データを扱う認可設計**（4・12-07）— https://zenn.dev/nttdata_tech/articles/cc8159cc5a1208
- 除外: 約10件（関連の薄い記事・いいね数が極小の記事など）

### Cloudflare（新着71件から選定）
- **Cloudflare Gateway + Workers：欲しい機能を「自分で書ける」セキュア Web ゲートウェイ**（13・12-07）— https://zenn.dev/oymk/articles/689cb2a60f2a92
- **週刊Cloudflare - 2026/12/06週**（10・12-10）— 1週間のCloudflare更新まとめ。 https://zenn.dev/gemcook/articles/weekly-cloudflare_2026_1129-1205
- **プリレンダリング基盤をつくりました**（9・12-05）— https://zenn.dev/moshjp/articles/46f1b6fcdbcabb
- **Cloudflare Workers + R2 + Queuesで画像投稿APIを設計した話**（5・12-05）— https://zenn.dev/markun4649/articles/14d4ec24643a02
- **Cloudflare Workersから外部DBを使ってみた**（5・12-07）— https://zenn.dev/mogami/articles/cf-workers-ext-db
- 除外: 約10件（Cloudflareと関連の薄い個人制作記事など）

## ℹ この記事の見方
- いいね数は**取得時点（2026-12-13）の値**です。人気の目安であり、記事の正確性・品質を保証しません。
- 各記事の内容はタイトル等から読み取れる範囲の紹介で、本文の詳細は未検証です。
- 取得できなかった情報源: なし。
- 個人著者名は掲載していません。

## 出典
- Zenn 公式トピックフィード・API（https://zenn.dev/topics/<topic> 系、取得スクリプト fetch-hot.mjs 経由）
- 各記事URLは本文中に記載

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
