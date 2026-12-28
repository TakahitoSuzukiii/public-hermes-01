作成日: 2026-12-29 / STATUS: INFO / TOPIC: AWSAUTO

# AWS 業務自動化ナレッジ（週次）2026-12-29 号

## 今週のテーマ

今週は **「安全にデプロイする IaC」** が中心です。IaC（Infrastructure as Code）は、サーバなどの構成をコードで書いて管理する手法です。AWS CloudFormation（AWS 標準の IaC サービス）の新機能に加え、棚卸し・コストレポート、AWS CLI の脆弱性、Well-Architected（AWS の設計ベストプラクティス集）の改訂を紹介します。

※ 本記事は検索で得た各ページの内容・抜粋をもとに、要約したものです。導入前に出典で最新情報を確認してください。

## 1. ITインフラ運用保守の自動化（棚卸し・コストレポート）

### 1-1. aws-auto-inventory で棚卸しを自動化（aws-samples）
- 何か: 複数のリージョン（地域）やアカウントを走査し、リソース一覧を JSON（データ記述形式）で保存するコマンドラインツールです。AWS 公式のサンプル集で公開されています（検索時点で Star 257、Apache 2.0 ライセンス）。
- 使い方の型: 調べたい API を定義ファイルに書き、定期実行して差分を確認します。監査や移行計画の時点記録に向きます。
- 注意: README によると、動作するのは `scan.py`（JSON 出力）です。Excel 出力を想定した書き直し版はまだ出力できません。Excel 化は自作の変換処理を足してください。
- 出典: https://github.com/aws-samples/aws-auto-inventory

### 1-2. Cost Optimization Hub の推奨事項を S3 へ定期出力（定番手順）
- 何か: Cost Optimization Hub（コスト削減の推奨をまとめて表示する機能）の内容を、Data Exports（請求データの定期書き出し機能）で Amazon S3（ファイル保管サービス）へ CSV または Parquet（分析向けの列指向形式）で出力できます。2024年からある機能です。
- 活用: 出力ファイルを起点に、Lambda（サーバを持たずにコードを動かすサービス）などで Excel／PowerPoint の月次レポートを作る流れが組めます。
- 出典: https://aws.amazon.com/blogs/aws-cloud-financial-management/generate-your-cost-optimization-reports-with-data-exports-for-cost-optimization-hub/

## 2. セキュリティ／脆弱性管理の自動化

### 2-1. Windows 版 AWS CLI v2 の更新コマンドに脆弱性（CVE-2026-151629、12/15 公表）
CVE（Common Vulnerabilities and Exposures）は、脆弱性に付く共通の識別番号です。
- 製品: Windows 版の AWS CLI v2（AWS を操作するコマンドラインツール）
- 条件と操作: 更新コマンドが PowerShell や cmd.exe を探す際、作業中のフォルダに置かれたファイルを本物より先に選ぶ可能性があります。
- 起こりうること: 不正に置かれたプログラムが実行されるおそれがあります。
- 対処: **2.39.1 以降へ更新**してください。運用端末やビルド用 Windows サーバのバージョンを棚卸しし、`aws --version` の収集を自動化すると漏れを防げます。
- 出典: https://aws.amazon.com/security/security-bulletins/2026-220-aws/

## 3. IaC・CI/CD・SRE

CI/CD は、テストから配布までを自動で流す仕組みです。SRE（Site Reliability Engineering）は、ソフトウェアの手法でシステムの信頼性を保つ活動です。

### 3-1. 削除事故を防ぐ 88 個の事前チェック（11/30 発表）
- 何か: CloudFormation と AWS CDK（プログラミング言語で IaC を書くツール）に、データ保護と事業継続のための proactive control（リソースを変更する前に検査する仕組み）が 88 個追加されました。
- 例: 直近に読み書きがある DynamoDB（データベースサービス）のテーブルを削除しようとすると、指摘が出ます。
- **注意**: 利用中かを調べるデータ保護の control は、既定で有効ですが **Warn（警告のみ）** です。デプロイは止まりません。止めたいものは **Fail** に変更してください。
- 限界: 「利用中」の判定は直近の活動に基づきます（多くは24時間、IAM ロールと S3 バケットポリシーは7日間）。週次・四半期にしか使わないものは見逃される可能性があります。重要なデータは `DeletionPolicy: Retain`（削除せず残す指定）や削除保護も併用してください。
- AI エージェントや CI/CD には、検査を飛ばす `DisableValidation` を IAM（権限管理）で禁止する方法も公式ブログで紹介されています。
- 追加料金: なし（中国リージョンを除く）
- 出典: https://aws.amazon.com/about-aws/whats-new/2026/11/cloudformation-cdk-proactive-controls/ ／ https://aws.amazon.com/blogs/devops/guardrails-for-ai-agents-aws-managed-proactive-controls-in-cloudformation-and-cdk/

### 3-2. スタックに別名を付けられる「stack alias」（12/17）
- 何か: スタック（CloudFormation で一括管理するリソースのまとまり）に、リソースを作り直さずに別名を付けられます。別名は何度でも変更できます。
- **注意**: これは別名であり、本当の改名ではありません。元のスタック名と ARN（AWS のリソース固有の識別子）は変わりません。IAM ポリシーやスクリプトが何を参照しているかは確認してください。
- 出典: https://aws.amazon.com/about-aws/whats-new/2026/12/cloudformation-stack-aliases/ ／ https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stack-aliases.html

### 3-3. StackSets の展開進捗が段階別に見える（11/19）
- 何か: StackSets（1つのテンプレートを複数アカウント・リージョンへ配る機能）で、「権限の準備」と「スタックの展開」の進捗を件数で確認できます。
- **落とし穴**: 全アカウントで権限の準備に失敗すると、展開はすべてスキップされるのに、全体の状態は `SUCCEEDED`（成功）になる場合があります。自動化では全体の状態だけでなく、段階ごとの結果とスキップ件数も確認してください。
- 利用条件: AWS CLI v2、または 2026/11/18 以降の SDK（開発キット）が必要です。
- 出典: https://aws.amazon.com/blogs/devops/track-aws-cloudformation-stacksets-deployments-with-progress-visibility/

## 4. ベストプラクティス

### 4-1. Well-Architected Framework の改訂（11/16）
- 何か: 内容が「Cloud Foundations（アカウント・組織全体の土台）」と「Cloud Workloads（個々のシステム）」の2つに整理されました。
- 件数: Foundations は7分野45項目、Workloads は307項目から216項目になりました。
- 運用への影響: 組織共通の項目は一度評価すれば済むため、システムごとのレビューが軽くなります。監視の一元化やリソース台帳の項目もあり、棚卸し自動化の設計基準に使えます。
- 既存のチェックリストを旧版で作っている場合は、対応表の見直しをおすすめします。
- 出典: https://aws.amazon.com/blogs/architecture/announcing-updates-to-the-aws-well-architected-framework-3/

## 5. 今週の実践ヒント

1. 本番の DynamoDB と IAM ロールの利用中チェックを、検証後に Fail へ変更する。
2. Windows 端末の AWS CLI が 2.39.1 以降か確認する。
3. StackSets を使う自動化に、スキップ件数のチェックを追加する。

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
