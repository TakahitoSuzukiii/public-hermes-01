作成日: 2026-12-05 / STATUS: INFO / TOPIC: AWSAUTO

# AWS 業務自動化ナレッジ（週次）2026-12-05 号

## 今週のテーマ

今週は **「AIエージェントによる運用自動化」と「マルチクラウド運用」** です（re:Invent 2026 直後＋11月の新機能）。前週までの Config／cdk-nag／コスト自動化とは別ジャンルとして、次の3本柱で紹介します。

- Systems Manager Automation が Azure／Google Cloud も操作可能に
- AWS DevOps Agent が **AWS Ops Agent** に進化（運用・FinOps・Well-Architected）
- Security Hub／Continuum によるセキュリティ運用の自動化

※ 以下は出典の内容を筆者が要約したものです。詳細は各出典URLをご確認ください。一部は「プレビュー」（正式提供前の試用段階）です。

## 1. ITインフラ運用保守の自動化

### 1-1. Systems Manager Automation がマルチクラウド対応（2026/11/23）
- **何か:** Systems Manager（SSM、AWSのサーバ運用管理サービス）の Automation（手順書＝Runbook を自動実行する機能）が、Azure と Google Cloud のリソースも操作できるようになりました。
- **ポイント:** 「Cloud Connector」経由で短期認証情報を使うため、他クラウドの鍵を AWS に保存しなくて済みます。段階実行（一度に N 台まで）、承認での一時停止、エラー閾値での停止が可能。例: 開発用VMを夜間に停止、ルール違反のストレージ修正。
- **実務Tips:** 最初は「状態確認のみ」の読み取り専用Runbookで対象の絞り込みを検証し、少数台から始めるのが安全です。
- 出典: https://aws.amazon.com/about-aws/whats-new/2026/11/systems-manager-multicloud-automation/
- 補足: Google Cloud VM のSSM Agent自動導入も対応（11/13）https://aws.amazon.com/about-aws/whats-new/2026/11/systems-manager-google-cloud-support/

### 1-2. CloudWatch Omni と「Observations」（プレビュー）
- **何か:** CloudWatch Omni は AI 活用の新しい監視体験。11/21 に Azure のログ・メトリクス・トレース収集に対応、11/25 に PagerDuty 連携（アラートから自動でインシデント作成）、11/29 に Observations（しきい値を決めなくても「普段と違う」を学習して検知する機能、プレビュー・追加費用なし）が登場。
- **嬉しい点:** アラーム設計の手間が減り、障害の初動（調査の起点）が自動で整理されます。
- 出典: https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-cloudwatch-observations-preview/ ／ https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-cloudwatch-omni-pagerduty/

### 1-3. AWS Ops Agent for FinOps（プレビュー、12/2）
- コストの質問への回答、ライトサイジング（適正サイズ化）、アイドルリソース、Savings Plans 推奨、コスト異常調査を AWS Organizations 全体で1つのエージェントで実施。棚卸し・コストレポート自動化の延長として有望です。
- 出典: https://aws.amazon.com/about-aws/whats-new/2026/12/aws-ops-agent-adds-domain-expertise/

## 2. セキュリティ／脆弱性管理の自動化

### 2-1. AWS Continuum（自律型セキュリティ）の拡張（re:Invent）
- **何か:** 脆弱性の発見→優先付け→検証→修正を自動で行うサービス。修正パッチは隔離サンドボックスで「実際に攻撃が防げるか」を検証し、証拠付きのプルリクエストとして届きます。Security Hub と検知結果を共有。
- 新規: ソフトウェアサプライチェーン版（悪性パッケージをビルド前にブロック、プレビュー）／脅威版（GuardDuty アラートを調査し、事前許可した範囲でEC2隔離等を実施、限定プレビュー）／エージェント版。
- 出典: https://aws.amazon.com/blogs/aws/aws-is-making-a-higher-standard-of-security-possible/

### 2-2. Security Hub の「修復プラン」と SBOM 在庫
- **修復プラン（10/1）:** 根本原因が同じ複数の指摘をまとめ、1つ直せば複数解消。優先度付きで AWS CLI／Terraform／CloudFormation／CDK の手順例つき。APIで取得でき自動修復の入力にも使えます。https://aws.amazon.com/about-aws/whats-new/2026/10/aws-security-hub-remediation-plans/
- **SBOM 在庫（11/6）:** SBOM（Software Bill of Materials＝ソフトウェア部品表）を、Inspector が生成した EC2／ECR／Lambda の情報から組織横断で一覧化。ゼロデイ（未知の脆弱性）発覚時に「そのパッケージはどこにあるか」を即座に検索できます。追加費用・追加設定なし。https://aws.amazon.com/about-aws/whats-new/2026/11/security-hub-sbom-inventory/

## 3. IaC・CI/CD・SRE

### 3-1. AWS Ops Agent（旧 DevOps Agent）の進化（12/2）
- **コード変更のリスク分析（GA）:** デプロイ前にPRを検査し、アラーム破壊・IAM権限不足・データフロー不整合を SAFE／CAUTION／BLOCK で判定。
- **Constellations:** 複数チームのエージェントが連携してインシデント調査。
- **Directed mitigation plans:** 緩和策を提案し、承認した操作だけ実行（人間が判断を握る設計）。
- Terraform／CDK／CloudFormation での導入ガイドも公式に用意されています。
- 出典: https://aws.amazon.com/blogs/mt/aws-ops-agent-evolution-of-aws-devops-agent/ ／ https://docs.aws.amazon.com/devopsagent/latest/userguide/getting-started-with-aws-devops-agent-getting-started-with-aws-devops-agent-using-terraform.html

## 4. ベストプラクティス（Well-Architected）

### 4-1. Well-Architected optimization × Ops Agent（12/2）
- コスト・セキュリティ・性能・信頼性の観点で診断し、事業目標・影響度・工数で優先付け。対応可能な項目には **すぐ使える SSM Runbook** が付属。CloudFormation／Terraform／CDK ファイルをアップロードするとIaCの具体的な修正案も得られます。組織全体の導入、定期再診断も可。Business+／Enterprise／Unified Operations サポートでは追加費用なし。
- 出典: https://aws.amazon.com/about-aws/whats-new/2026/12/well-architected-optimization/ ／ https://aws.amazon.com/ops-agent/well-architected/

## 5. 今週の実践ヒント
1. **自動化は「読み取り→承認付き→自動」の順で段階導入**（Automation の承認ステップ／Ops Agent の承認フローが好例）。
2. Security Hub の修復プランAPI＋SBOM在庫で「ゼロデイ発覚→影響範囲特定→修正」の流れを手順書化。
3. 新機能の多くはプレビューのため、料金・リージョン・SLAを必ず公式で確認してから本番投入を。

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
