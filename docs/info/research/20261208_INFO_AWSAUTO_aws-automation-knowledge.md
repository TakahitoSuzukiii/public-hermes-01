作成日: 2026-12-08 / STATUS: INFO / TOPIC: AWSAUTO

# AWS 業務自動化ナレッジ（週次）2026-12-08 号

## 今週のテーマ
先週は「運用エージェント」中心でした。今週は **(1) 「本当に危ない脆弱性」を自動で絞り込む仕組み** と **(2) IaC（Infrastructure as Code＝インフラをコードで管理する手法）の新機能（CDK Blocks GA・express mode）** に注目します。re:Invent 2026（11/30〜12/4）直後で新発表が多い週です。※要約は筆者の言葉。詳細は各出典を参照してください。

## 1. ITインフラ運用保守の自動化
### 1-1. Systems Manager Automation を CDK で「コードとして」作る
- Automation（SSMの手順自動実行機能）の Runbook（手順書）を、CDK（AWS Cloud Development Kit＝プログラミング言語でインフラを書く道具）のライブラリで書けます。TypeScript等で記述→YAML/JSONに出力、ローカルでのシミュレーションテストも可能。手順書のレビュー・テストをコード開発と同じ流れに乗せられるのが利点です。
- 出典: https://aws.amazon.com/blogs/mt/build-aws-systems-manager-automation-runbooks-using-aws-cdk/
- EventBridge（イベント連携サービス）のルールのターゲットに Automation を指定でき、「イベント発生→Runbook自動実行」が組めます。https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-automation.html

## 2. セキュリティ／脆弱性管理の自動化
### 2-1. Security Hub：「実際に動いている」脆弱ソフトを検知（2026/11/16）
- 対象: EC2。既知の脆弱性を持つソフトが**実際に稼働中**だと、露出（Exposure）finding に専用の特徴が付き、重大度が上がります。GuardDuty Runtime Monitoring と Inspector VM Scanner の情報を突き合わせる仕組みです。
- 何が嬉しいか: 数千台規模でも「入っているだけ」と「動いている」を区別でき、パッチ優先順位付けを自動化できます。Security Hub Essentials プランで追加費用なし。
- 出典: https://aws.amazon.com/about-aws/whats-new/2026/11/security-hub-detects-vulnerable-software/

### 2-2. GuardDuty Extended Threat Detection に5つの新指標
- 弱い兆候（単独では判断しにくい検知）を、Inspector（VULNERABILITY／MALICIOUS_PACKAGE）、VPC Reachability Analyzer（REACHABILITY＝インターネットから到達可能か）、Macie（SENSITIVE_DATA）、Security Hub（MISCONFIGURATION）の情報と組み合わせ、1本の CRITICAL な「攻撃シーケンス」にまとめます。
- 運用ポイント: パッチ優先度は CVSS（深刻度）だけでなく EPSS（今後30日で悪用される確率、0〜1）も見る。到達可能＋脆弱なホストは隔離、関連IAM認証情報はローテーション。前提サービスを有効化済みなら自動で反映されます。
- 出典: https://aws.amazon.com/blogs/security/guardduty-extended-threat-detection-has-added-five-new-indicators-to-surface-attack-sequences/

### 2-3. AWS Continuum for threats / Web app（ゲート付きプレビュー、12/1）
- GuardDuty・CloudTrail・Config の情報を相関させ、脅威の調査と対応を自律的に行うサービス。最初は「learn mode（毎回人が承認）」で、信頼できる対応種別だけ「enforce mode（自動実行）」へ段階移行。プレビューでは侵害されたIAM認証情報の隔離とEC2隔離に対応。対象リージョンは米東部・米西部・フランクフルト（Web appはアイルランドも）。
- 出典: https://aws.amazon.com/about-aws/whats-new/2026/12/aws-continuum-for-threats-gated-preview/ ／ https://aws.amazon.com/about-aws/whats-new/2026/12/aws-continuum-web-app-gated-preview/

## 3. IaC・CI/CD・SRE
### 3-1. AWS CDK Blocks が GA（2026/11/20）
- データ保存・バックグラウンドジョブ・AIエージェント構築など、よくあるアプリ機能の「部品」を本番品質で提供するCDKの拡張。構成の標準化に有効です。
- 出典: https://aws.amazon.com/about-aws/whats-new/2026/11/aws-cdk-blocks-ga/

### 3-2. CloudFormation / CDK の express mode（2026/6）
- スタック操作を「設定が適用された時点」で完了扱いにし、安定化待ちを省略。内部ベンチマークで最大4倍高速。CDKでは `cdk deploy --express`。開発環境の反復には便利ですが、本番は安定化待ちの有無を理解した上で使い分けを。
- 出典: https://aws.amazon.com/about-aws/whats-new/2026/06/aws-cloudformation-cdk/ ／ https://dev.to/pahud/cdk-update-july-2026-20fe （CDK Language Server や `cdk validate --watch` も紹介）

### 3-3. 注意: CDK for Terraform（CDKTF）は非推奨化
- Terraform利用者向けの動向として、CDKTFの非推奨化、OpenTofuのCNCF参加などが整理されています（第三者記事のため、公式発表も要確認）。https://encore.dev/articles/terraform-2026

## 4. ベストプラクティス・参考
- re:Invent 2026 全体像（AIエージェント、IAM for agents など）: https://www.infoq.com/news/2026/12/aws-reinvent-2026-highlights/
- IaC選定の比較ガイド（第三者）: https://dev.to/alpeshkumbhare/terraform-vs-aws-cdk-vs-cloudformation-the-definitive-iac-decision-guide-for-2026-3one

## 5. 今週の実践ヒント
1. 脆弱性対応は「稼働中か」「EPSSが高いか」「外部から到達できるか」の3軸で優先度付けし、Security Hub/GuardDutyの出力をチケット化する。
2. 自動対応は learn（人が承認）→enforce（自動）の段階導入。
3. SSM Runbook もCDKでコード化し、レビューとテストを経て運用に載せる。
4. プレビュー機能は料金・リージョン・SLAを公式で確認してから本番へ。

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
