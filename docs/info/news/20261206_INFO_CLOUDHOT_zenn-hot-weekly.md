作成日: 2026-12-06 / STATUS: INFO / TOPIC: CLOUDHOT / 対象期間: 2026-11-29〜2026-12-06

# Zenn クラウド人気記事 週報（2026-12-06）

## 📌 今週のハイライト
- **AIエージェント開発**が4分野すべてで目立ちました。Google Cloud は Antigravity（Google のエージェント開発ツール）の「スウォーム（複数エージェントの並列協調）」連載が突出、AWS は Kiro・Strands・Bedrock AgentCore、Azure は SRE Agent の A2A（Agent2Agent、エージェント同士の通信規格）が話題です。
- **AWS**は re:Invent 前後ということもあり、Amplify Gen 3、ECS Gateway、Aurora のブランチ機能など新機能の「試してみた」系が多く出ています。一方で運用ノウハウ（使い捨て踏み台EC2、不要リソース整理）も安定して人気です。
- **Cloudflare** は「Pages から Workers へ」や、無料枠での Minecraft サーバー、企業のゼロトラスト移行事例が人気でした。
- **Azure** は他3分野よりいいね数が控えめで、Fabric や Foundry などデータ・AI基盤の検証記事が中心です。
- 「Cloudflare と Vercel で AWS と同等の運用はできるか」はAWS・Cloudflare両方で上位に入り、クラウド横断の比較への関心がうかがえます。

## 🔥 今週これだけ読む3本
1. **Antigravity で始めるエージェントスウォーム開発（前編）** — 👍51。全分野で最多のいいね。複数AIエージェントを並列に動かす開発スタイルの入門で、今週の流れを掴むのに最適。
   https://zenn.dev/google_cloud_jp/articles/antigravity-agent-swarm-part1
2. **Cloudflare と Vercel で AWS と同等の運用はできるのか** — 👍23。AWS・Cloudflare 両方のトレンドに入った比較記事。構成選定の判断材料になります。
   https://zenn.dev/edash_tech_blog/articles/4de537f2d10ba0
3. **踏み台 EC2 を使い捨てにしてメンテナンスを減らす** — 👍19。すぐ実務に活かせる運用改善のアイデア。
   https://zenn.dev/babyjob/articles/ephemeral-bastion-ec2

## 💬 トピック別ホット記事
※いいね数は取得時点（2026-12-06）の値。トレンドと新着いいね順を重複除去して統合しています。

### AWS（新着100件から選定／クラウド関連度の低い記事を除外: 2件）
- **Kiroと Lambda MicroVMs で Software Factory を作る（準備編）** 👍23 / 2026-11-29 — AI開発環境 Kiro を使い、AWS上にソフト開発の自動化基盤を作る準備手順。 https://zenn.dev/aws_japan/articles/kiro-factory-manual-aws-setup
- **Cloudflare と Vercel で AWS と同等の運用はできるのか** 👍23 / 2026-12-01 — AWSの運用要件を他サービスで置き換えられるかの比較。 https://zenn.dev/edash_tech_blog/articles/4de537f2d10ba0
- **踏み台 EC2 を使い捨てにしてメンテナンスを減らす** 👍19 / 2026-12-02 — 踏み台（内部サーバーへの中継用）EC2 を都度作り直す運用の紹介。 https://zenn.dev/babyjob/articles/ephemeral-bastion-ec2
- **Amazon CloudFrontで固定IPあるいは証明書を持つユーザーのみのアクセスを許可する構成** 👍15 / 2026-11-28 — CDN（配信高速化の仕組み）の CloudFront で、IPまたはクライアント証明書によりアクセスを絞る構成。 https://zenn.dev/aws_japan/articles/cloudfront-mtls-ip-or-cert
- **3年運用したAWS開発環境、そのリソースそろそろ消していいですか？** 👍12 / 2026-12-02 — 長年放置された不要リソースの棚卸しの考え方。 https://zenn.dev/exwzd/articles/20261202_aws_resource_deletion

### Google Cloud（新着39件から選定）
- **Antigravity で始めるエージェントスウォーム開発（前編）** 👍51 / 2026-12-03 — 並列エージェント開発の考え方と /swarm コマンドでできること。 https://zenn.dev/google_cloud_jp/articles/antigravity-agent-swarm-part1
- **2027年、AI をどう捉えるか** 👍26 / 2026-12-01 — Google Cloud 公式による、来年に向けたAIの捉え方の解説。 https://zenn.dev/google_cloud_jp/articles/how-to-think-about-ai-in-2027
- **Antigravity で始めるエージェントスウォーム開発（後編）** 👍19 / 2026-12-03 — 12時間ベンチマークと playbook の紹介。 https://zenn.dev/google_cloud_jp/articles/antigravity-agent-swarm-part2
- **SKILL.md の肥大化に効く Knowledge Studio 紹介** 👍16 / 2026-12-01 — エージェント用の知識定義が膨らむ問題を、社内ナレッジ連携で解決する紹介。 https://zenn.dev/google_cloud_jp/articles/knowledge-studio-skills-consolidation
- **Skill / MCP と計測でたわむれる** 👍11 / 2026-12-05 — Skill や MCP（AIと外部ツールをつなぐ規格）を計測しながら試す記事。 https://zenn.dev/google_cloud_jp/articles/8a7c677525092b

### Microsoft Azure（新着21件から選定／無関係・低関連の記事を除外: 1件）
- **Azure SRE Agent 同士を A2A でおしゃべりさせる** 👍9 / 2026-12-04 — 運用支援AIエージェント同士を A2A で連携させる検証。 https://zenn.dev/microsoft/articles/sreagent-a2a
- **AIレッドチーミング入門 #1** 👍4 / 2026-12-04 — Microsoft公式ラボを無料クレジットで動かし、AIの弱点を試す入門。 https://zenn.dev/zuck3r/articles/31e52b4474edad
- **Microsoft 365 Copilot のカスタムエンジンエージェント入門** 👍3 / 2026-12-05 — Teams から自作AIエージェントを呼び出す方法。 https://zenn.dev/exwzd/articles/20261201-custom-engine-agent
- **TrustGraphをローカルで動かしてみる** 👍3 / 2026-11-30 — グラフ型RAG基盤をローカルで試した記録。 https://zenn.dev/headwaters/articles/67a260626b467c
- **Azure データセンターの裏側とインフラ進化の現在地（2026年）** 👍2 / 2026-12-05 — Azureのデータセンター・インフラの進化の解説。 https://zenn.dev/openjny/articles/157831dd3e5733

### Cloudflare（新着79件から選定／無関係・低関連の記事を除外: 2件）
- **無料のCloudflareでMinecraftサーバーを動かす** 👍39 / 2026-12-02 — Workers の WebSocket を使い、無料枠でゲームサーバーを動かす試み。 https://zenn.dev/yadokani389/articles/workers-ws-minecraft-20261202
- **Cloudflare Pages はもういらない、HTML を Workers で最短デプロイ** 👍25 / 2026-12-03 — 静的サイト公開を Workers だけで行う手順。 https://zenn.dev/sora_kumo/articles/cloudflare-workers-plain
- **全社のゼロトラストプロキシとSSL VPNをCloudflare One に移行した話** 👍17 / 2026-12-04 — 企業での移行事例（ゼロトラスト＝常に認証・認可を行うセキュリティ方式）。 https://zenn.dev/mixi/articles/6ac0b875241771
- **週刊Cloudflare - 2026/11/29週** 👍12 / 2026-12-03 — 1週間の Cloudflare ニュースまとめ。 https://zenn.dev/gemcook/articles/weekly-cloudflare_2026_1122-1128
- **プリレンダリング基盤をつくりました** 👍7 / 2026-12-05 — 事前描画の基盤を構築した事例。 https://zenn.dev/moshjp/articles/46f1b6fcdbcabb

## ℹ この記事の見方
- いいね数は**取得時点（2026-12-06）の値**です。人気の目安であり、正確性を保証しません。
- 要約はタイトルと内容の概要から読み取れる範囲で記載しています（全文は未確認の記事を含みます）。
- 新着の走査件数は分野により異なります（AWS 100件、Google Cloud 39件、Azure 21件、Cloudflare 79件）。
- 脆弱性に関する話題の詳細・スコアは CISA／JPCERT の週報を参照してください。
- 取得できなかった情報源: なし。

## 出典
- Zenn 公式API（週間トレンド順）: https://zenn.dev/api/articles?topicname=<トピック名>&order=weekly
- Zenn 公式API（新着順、いいね順に自前で並べ替え）: https://zenn.dev/api/articles?topicname=<トピック名>&order=latest&count=100
- 対象トピック: aws / googlecloud / azure / cloudflare

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
