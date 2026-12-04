作成日: 2026-12-05 / STATUS: INFO / TOPIC: CLOUDHOT / 対象期間: 2026-11-28〜2026-12-05

# Zenn クラウド人気記事 週報（2026-12-05）

## 📌 今週のハイライト
- **Google Cloud**: 公式Organizationが出した、AIコーディング環境「Antigravity」のエージェントスウォーム（複数のAIエージェントを並列で動かす手法）の前編・後編が上位を占めました。
- **AWS**: 「GitHub ActionsからPAT（個人アクセストークン）等の長期認証情報をなくす」系のセキュリティ運用記事が最多いいねでした。AWS公式のKiro / Strands 関連のAIエージェント記事も目立ちます。
- **Azure**: 全体にいいね数は控えめ。AIエージェント（SRE Agent、A2A）関連が上位に並びました。
- **Cloudflare**: Workersを使った「無料で動かす／最短デプロイ」系や、ゼロトラスト移行事例が人気でした。
- 全分野で「AIエージェント」が共通キーワードです。

## 🔥 今週これだけ読む3本
1. **Antigravity で始めるエージェントスウォーム開発（前編）**（いいね 41）— 今週の4分野で最多。Google Cloud公式発で、新しい開発手法の入口として読みやすいため。
   https://zenn.dev/google_cloud_jp/articles/antigravity-agent-swarm-part1
2. **GitHub ActionsからPATもGitHub App Private Keyも駆逐する**（いいね 40）— 認証情報の管理を見直す実務的なテーマで、クラウド運用者に広く関係するため。
   https://zenn.dev/tmknom/articles/github-app-token-exchange-system
3. **無料のCloudflareでMinecraftサーバーを動かす**（いいね 35）— Cloudflare Workers（エッジで動くサーバーレス実行環境）の応用例として、発想が面白いため。
   https://zenn.dev/yadokani389/articles/workers-ws-minecraft-20261202

## 💬 トピック別ホット記事
（いいね数は取得時点の値。要約はタイトルから読み取れる範囲です）

### AWS（新着100件から選定）
- **GitHub ActionsからPATもGitHub App Private Keyも駆逐する**（いいね 40 / 2026-11-27）— GitHub Actionsで使う長期認証情報を減らす仕組みの紹介。 https://zenn.dev/tmknom/articles/github-app-token-exchange-system
- **Kiroと Lambda MicroVMs で Software Factory を作る（準備編）**（いいね 23 / 2026-11-29）— AWS公式。AI開発ツールKiroとAWS上の実行環境でソフト開発の自動化基盤を作る準備手順。 https://zenn.dev/aws_japan/articles/kiro-factory-manual-aws-setup
- **Cloudflare と Vercel で AWS と同等の運用はできるのか**（いいね 23 / 2026-12-01）— AWSの運用をCloudflare/Vercelで置き換えられるかの検討。 https://zenn.dev/edash_tech_blog/articles/4de537f2d10ba0
- **踏み台 EC2 を使い捨てにしてメンテナンスを減らす**（いいね 19 / 2026-12-02）— 踏み台サーバー（内部ネットワークへの中継用サーバー）を使い捨てにする運用。 https://zenn.dev/babyjob/articles/ephemeral-bastion-ec2
- **Amazon CloudFrontで固定IPあるいは証明書を持つユーザーのみのアクセスを許可する構成**（いいね 15 / 2026-11-28）— AWS公式。CloudFront（CDN＝配信高速化サービス）でIPまたはクライアント証明書によるアクセス制限を行う構成。 https://zenn.dev/aws_japan/articles/cloudfront-mtls-ip-or-cert
- 除外: 1件（AWS専用ではなくDatabricksが主題の記事）

### Google Cloud（新着35件から選定）
- **Antigravity で始めるエージェントスウォーム開発（前編）**（いいね 41 / 2026-12-03）— スウォームの意義と /swarm コマンドでできること。 https://zenn.dev/google_cloud_jp/articles/antigravity-agent-swarm-part1
- **2027年、AI をどう捉えるか**（いいね 26 / 2026-12-01）— Google Cloud公式。AIとの向き合い方についての考察。 https://zenn.dev/google_cloud_jp/articles/how-to-think-about-ai-in-2027
- **Antigravity で始めるエージェントスウォーム開発（後編）**（いいね 18 / 2026-12-03）— 12時間ベンチマークと playbook の紹介。 https://zenn.dev/google_cloud_jp/articles/antigravity-agent-swarm-part2
- **SKILL.md の肥大化に効く Knowledge Studio 紹介**（いいね 16 / 2026-12-01）— 社内ナレッジとデータ基盤をつなぐ方法の紹介。 https://zenn.dev/google_cloud_jp/articles/knowledge-studio-skills-consolidation
- **FirebaseとAntigravityで始めるガバナンスの効いたアプリ量産の仕組み**（いいね 10 / 2026-12-02）— ルールを効かせつつアプリを量産する仕組み。 https://zenn.dev/google_cloud_jp/articles/antigravity-firebase-guardrail
- 除外: 1件（クラウドとの関連が薄い趣味系の記事）

### Microsoft Azure（新着20件から選定）
- **Azure SRE Agent 同士を A2A でおしゃべりさせる**（いいね 9 / 2026-12-04）— Microsoft公式。エージェント間通信規格A2Aで複数のAzure SRE Agentを連携させる試み。 https://zenn.dev/microsoft/articles/sreagent-a2a
- **【AIレッドチーミング入門 #1】Microsoft公式ラボをAzure無料クレジットで動かして…**（いいね 3 / 2026-12-04）— AIの安全性を攻撃側視点で試す入門。 https://zenn.dev/zuck3r/articles/31e52b4474edad
- **AIエージェントに生の鍵を渡さない。Azure Container Apps Sandboxes GA実機検証…**（いいね 2 / 2026-12-01）— 秘密情報をエージェントに直接渡さない検証環境づくり。 https://zenn.dev/yotan/articles/aca-sandbox-harness
- **自宅NASのバックアップをAzure Storageに逃がしてみた**（いいね 1 / 2026-11-28）— 実際の運用コストの報告。 https://zenn.dev/yotan/articles/hyperbackup-azure-storage-real-cost
- **AKS FlexノードでGPUの選択肢を広げる**（いいね 1 / 2026-12-04）— AKS（AzureのKubernetes）でNVIDIA B200との連携を検証。 https://zenn.dev/softbank/articles/7e4ae9c0cad388
- 除外: 2件（Azureとの関連が薄い／汎用的すぎるもの）。Azureはいいね数が全体に少ない週でした。

### Cloudflare（新着74件から選定）
- **自宅PCを格安ファイルサーバーとして構築してみた**（いいね 67 / 2026-11-27）— 自宅PCをファイルサーバー化する構築記。Cloudflareフィードで取得されたもので、タイトルのみからの判断のためCloudflare利用の程度は未確認です。 https://zenn.dev/nextbeat/articles/7c820845a91d7d
- **無料のCloudflareでMinecraftサーバーを動かす**（いいね 35 / 2026-12-02）— Workers上でMinecraftサーバーを動かす試み。 https://zenn.dev/yadokani389/articles/workers-ws-minecraft-20261202
- **Cloudflare Pages はもういらない、HTML を Workers で最短デプロイ**（いいね 24 / 2026-12-03）— Workersだけで静的HTMLを公開する手順。 https://zenn.dev/sora_kumo/articles/cloudflare-workers-plain
- **Cloudflare と Vercel で AWS と同等の運用はできるのか**（いいね 23 / 2026-12-01）— AWS節と重複掲載。 https://zenn.dev/edash_tech_blog/articles/4de537f2d10ba0
- **全社のゼロトラストプロキシとSSL VPNをCloudflare One に移行した話**（いいね 13 / 2026-12-04）— ゼロトラスト（社内外を区別せず常に検証する考え方）への移行事例。 https://zenn.dev/mixi/articles/6ac0b875241771
- 除外: 0件

## ℹ この記事の見方
- いいね数は**取得時点の値**です。人気の目安であり、正確性・内容の品質を保証するものではありません。
- 「trending」はZenn公式の週間トレンド、「新着」は直近7日の記事をいいね順にしたものを統合しています。
- 要約はタイトルと概要から読み取れる範囲で記載しており、本文の詳細は未確認です。
- 脆弱性に関する話題の詳細・スコアは、CISA／JPCERTの週報を参照してください。
- 取得できなかった情報源: なし

## 出典
- Zenn トピック別フィード／公式API（zenn.dev のトピック: aws / googlecloud / azure / cloudflare）: https://zenn.dev/topics/aws , https://zenn.dev/topics/googlecloud , https://zenn.dev/topics/azure , https://zenn.dev/topics/cloudflare

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
