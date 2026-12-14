作成日: 2026-12-15 / STATUS: INFO / TOPIC: AWSAUTO

# AWS 業務自動化ナレッジ（週次）2026-12-15 号

## 今週のテーマ
先週までは Systems Manager・Security Hub・CDK が中心でした。今週は **「コスト管理（FinOps）の自動化」「Lambda×EventBridge のイベント駆動運用」「AWS Config による継続コンプライアンス」** という、これまで扱いが薄かった領域を紹介します。
※ FinOps（フィンオプス）＝クラウド費用を可視化し、組織全体で最適化していく運用手法。

## 1. ITインフラ運用保守の自動化（コスト／イベント駆動）

### 1-1. AI コストダッシュボードと「AI budgets」（re:Invent 2026）
- 出典: https://aws.amazon.com/blogs/aws-cloud-financial-management/aws-cloud-financial-management-key-2026-reinvent-launches-to-turbocharge-your-finops-practice/
- AWS のコスト管理チームが、re:Invent 2026 で出た FinOps 関連の新機能をまとめた記事です。
- **AI cost dashboard**：Bedrock・Quick・Kiro の AI 利用費を、利用から数分で、モデル別・アカウント別・IAM（権限管理）プリンシパル別などに分解表示します。
- **AI budgets**：日次／週次／月次の上限を組織・アカウント・ユーザー単位で設定でき、Bedrock ではアカウント単位で上限到達時に新規支出をブロックできます。
- 運用ポイント：「請求が確定してから気づく」ではなく、予算超過を即時に止める／通知する仕組みを自動化に組み込めます。

### 1-2. Lambda が状態変化イベントを EventBridge に発行（2026/11/20）
- 出典: https://aws.amazon.com/about-aws/whats-new/2026/11/aws-lambda-function-state-events/
- Lambda の関数（現在の呼称は「Event Function」）が作成・更新・公開・削除などで状態遷移するたび、EventBridge（イベントの仲介サービス）にイベントが流れます。
- これまで「関数の更新完了」を API でポーリング（定期的に問い合わせ）していた CI/CD やデプロイ後処理を、**EventBridge ルール → Step Functions／Lambda／SNS／SQS** のイベント駆動に置き換えられます。API 呼び出し枠の節約や再試行ロジックの削減が期待できます。
- 関連：Lambda のオンデマンド Event Function は最大 **30分** のタイムアウトに対応（2026/11/19）。https://aws.amazon.com/about-aws/whats-new/2026/11/aws-lambda-30-minute-ondemand-event-functions/ 棚卸し・レポート生成のような長めのバッチ処理を Step Functions から呼びやすくなります。

## 2. セキュリティ／脆弱性管理の自動化（コンプライアンス）

### 2-1. AWS Config に管理ルール 191 件追加（2026/7/9）
- 出典: https://aws.amazon.com/about-aws/whats-new/2026/07/aws-config-additional-managed-rules/
- Bedrock・SageMaker・ECS・EKS・RDS・Redshift・S3・CloudTrail 等の設定を評価する「マネージドルール（AWS 提供の既製チェック）」が増え、AI ワークロードを含めた設定逸脱の自動検知範囲が広がりました。

### 2-2. Config ＋ 適合パック ＋ SSM Automation の継続コンプライアンス
- 出典（実務解説・第三者）: https://www.factualminds.com/blog/aws-continuous-compliance-automation-config-audit-manager-2026/ ／ https://hidekazu-konishi.com/entry/aws_config_rules_conformance_packs_and_remediation_guide.html
- 役割分担：Config＝設定ドリフト（本来の状態からのズレ）検知、**Conformance Pack（適合パック：ルールと修復アクションの束）**＝組織全体へ一括展開、SSM Automation＝安全な範囲の自動修復、Security Hub＝統制状況の証跡。
- 公式ドキュメント: https://docs.aws.amazon.com/config/latest/developerguide/conformance-packs.html
- 注意：AWS Audit Manager は新規顧客の受付を終了（2026/4/30）と案内されています。新規に証跡管理を設計する場合は Config／Security Hub 側で組む前提が安全です。https://docs.aws.amazon.com/audit-manager/latest/userguide/audit-manager-availability-change.html

### 2-3. re:Invent 2026 のセキュリティ発表（概観）
- 出典: https://aws.amazon.com/blogs/aws/aws-is-making-a-higher-standard-of-security-possible/
- AWS Continuum（自律型セキュリティ）のソフトウェアサプライチェーン／脅威／エージェント向け拡張、AWS Assurance の開始、WAF・Certificate Manager の機能追加が紹介されています（詳細・提供状況は個別発表で要確認。先週号の Continuum 解説も参照）。

## 3. IaC・CI/CD・SRE
- 今週は新規テーマを絞り、上記 1-2 のイベント駆動化（Lambda 状態イベント → デプロイ後検証の自動実行）を「CI/CD の後段自動化」の実践候補として挙げます。
- IaC 比較の最新整理（第三者・2026/11）: https://encore.dev/articles/aws-cdk-vs-terraform

## 4. ベストプラクティス
- Well-Architected のコスト最適化の柱に沿い、「可視化 → 予算（上限）→ 自動アクション」の順で FinOps を段階導入するのが定石です（出典は 1-1 の公式ブログ参照）。

## 5. 今週の実践ヒント
1. 既存の Cost Anomaly Detection／Budgets の通知先を EventBridge 経由で Lambda や Slack/Discord に集約し、週次コストレポート自動生成の入口にする。
2. デプロイ後の「関数更新完了待ち」ポーリング処理があれば、状態変化イベントのルールに置換できないか確認する。
3. Config の既存ルールに新規 191 件のうち自環境で使うサービス分がないか棚卸しする。

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
