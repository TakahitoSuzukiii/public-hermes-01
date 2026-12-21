作成日: 2026-12-22 / STATUS: INFO / TOPIC: AWSAUTO

# AWS 業務自動化ナレッジ（週次）2026-12-22 号

## 今週のテーマ

今週は「運用エージェントの進化」「マルチクラウド運用の自動化」「セキュリティ費用の変化」の3点です。前週までのコスト／Config／CDK とは別の、AWS Ops Agent・Systems Manager Automation の拡張・Security Hub の料金改定を中心に紹介します。
なお今回は検索結果の概要（タイトル・要約）に基づく紹介です。詳細は各出典で必ずご確認ください。

## 1. ITインフラ運用保守の自動化

### 1-1. Systems Manager Automation が Azure / Google Cloud も操作可能に
- 何か: AWS Systems Manager（SSM、AWS の運用管理サービス）の Automation（手順を自動実行する機能）に、Azure や Google Cloud の API を呼ぶ新しい runbook（ランブック＝自動化手順書）アクション6種が追加されたとのこと。リソース状態の確認や、処理完了の待機もカスタムコード無しで書けます。
- 嬉しい点: AWS 以外も混在する環境の定型作業を、1つの runbook 形式にそろえられる可能性があります。
- 出典: AWS What's New「AWS Systems Manager Automation now automates operational tasks in Azure and Google Cloud」 https://aws.amazon.com/about-aws/whats-new/

### 1-2. runbook の基本を押さえ直す（2026/2 公開のガイド）
- 手順書（人が読む文書）を、実行できる runbook（Automation ドキュメント）に置き換える考え方の解説記事です。まず自作 runbook の作り方から確認したい方向け。
- 出典: AWS Systems Manager ユーザーガイド「Creating your own runbooks」 https://docs.aws.amazon.com/systems-manager/latest/userguide/automation-documents.html

## 2. セキュリティ／脆弱性管理の自動化

### 2-1. Security Hub の中核機能が追加料金なしに（2026/12/16）
- 何か: AWS Security Hub（セキュリティ検知結果を集約するサービス）の core capabilities（中核機能）が追加費用なしで使えるようになったと発表されました。Essentials プラン向けのコスト見積り機能（Cost Estimator）もコンソールにあります。
- 注意: 無料範囲と有料のまま残る範囲があります。導入・棚卸し前に自社の利用機能を確認してください（解説記事: DEV Community「Security Hub Core Capabilities Now Free: What Stays Paid…」）。
- 出典: AWS What's New「AWS Security Hub now includes core capabilities at no additional charge」 https://aws.amazon.com/about-aws/whats-new/

## 3. IaC・CI/CD・SRE

### 3-1. AWS DevOps Agent が「AWS Ops Agent」へ改名・拡張
- 何か: 2026年3月に GA（一般提供）された AWS DevOps Agent が AWS Ops Agent に改名され、対象が広がりました。re:Invent 2026（11/29〜12/2）で発表。
- code change risk analysis（コード変更のリスク分析）が GA：デプロイ前に変更の危険度を AI が評価します。CI/CD への組み込み候補です。
- ネットワーク障害調査、AI ワークロード監視、AWS Organizations 全体の FinOps（クラウド費用最適化）はプレビュー（試験提供）段階。本番導入は様子見が無難です。
- 出典: AWS Cloud Operations Blog「AWS Ops Agent: The Next Evolution of AWS DevOps Agent」 https://aws.amazon.com/blogs/mt/ ／ DevOps Society「AWS re:Invent 2026 for platform and SRE teams: what to try now and what to wait on」

### 3-2. CloudWatch の新機能（プレビュー）
- Amazon CloudWatch に profiles（プロファイル）などの新機能がプレビューで登場（11/29）。運用の可観測性（オブザーバビリティ＝システム内部状態の見える化）を人と AI エージェントの双方向けに強化する流れです。
- 出典: AWS Builder Center「My favorite launches of AWS re:Invent 2026」 https://builder.aws.com/

## 4. ベストプラクティス・参考

- 新しい自動化（特に AI エージェント）は「読み取り中心 → 承認付き実行」の順で段階導入する。
- 無料化・料金改定は定期的に見直す（棚卸しの自動化対象に「料金プラン確認」を入れる）。

## 5. 今週の実践ヒント

1. SSM Automation の runbook を1本、手作業の定型手順から作ってみる（まず読み取り系）。
2. Security Hub の Cost Estimator で現在の費用感を確認。
3. Ops Agent の code change risk analysis は検証環境の PR で試し、誤検知傾向を見る。

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
