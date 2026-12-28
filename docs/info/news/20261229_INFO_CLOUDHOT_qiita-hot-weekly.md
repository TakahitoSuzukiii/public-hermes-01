作成日: 2026-12-29 / STATUS: INFO / TOPIC: CLOUDHOT / 対象期間: 2026-12-22〜2026-12-29

# Qiita クラウド人気記事 週報（2026-12-29）

## 📌 今週のハイライト

- **生成AIの「使いすぎ」対策**が目立ちました。AWSでは監視で暴走に気づく検証、Google Cloudでは費用を「気づく・止める・絞る」機能の整理が上位です。
- **AIエージェント**（目的に向けて自分で手順を進めるAI）は、作る段階に加えて、操作の制限・監視・評価を扱う記事が増えています。
- Google Cloudでは **Spanner**（複数サーバーにデータを分けて持つデータベース）の「つまずきどころ」を扱う記事がまとまって上位に入りました。
- Azureは振り返りと資格の話題、Cloudflareは個人開発とセキュリティの実測記事が中心でした。

## 🔥 今週これだけ読む3本

1. [【New Relic】わざと暴走させたBedrockに4分で気づけた！直すとコストは約91%減](https://qiita.com/KyoyaNishida/items/2456b6a79bdca11a61b1)（いいね49 / ストック23）
   - 選んだ理由: 費用の暴走を、検知から修正まで実際の数値で追えるためです。
2. [生成 AI の使いすぎ、Google Cloud ではどう防ぐ? 気づく・止める・絞るで整理した](https://qiita.com/ta-ito0611/items/16e9df0af3c04e80c1e9)（いいね31 / ストック6）
   - 選んだ理由: 費用対策の全体像を、他クラウドにも応用しやすい3分類で学べるためです。
3. [ハニーポット作ってどう攻撃されるか見てみた](https://qiita.com/krystasis/items/a901cef1963933f92143)（いいね9 / ストック5）
   - 選んだ理由: 公開直後からアクセスが来る様子が実測されており、個人で公開するサービスの守りを考える材料になるためです。
   - ハニーポットは、攻撃を観察するためのおとりサイトです。

## 📝 タグ別ホット記事（直近7日）

### AWS

新着300件から選定しています。

| タイトル | いいね | ストック | 公開日 | 一言要約 |
|---|---:|---:|---|---|
| [【New Relic】わざと暴走させたBedrockに4分で気づけた！直すとコストは約91%減](https://qiita.com/KyoyaNishida/items/2456b6a79bdca11a61b1) | 49 | 23 | 12-22 | Bedrock（AWSの生成AI基盤サービス）の呼び出しを監視し、約4分でアラートを受けた検証です。 |
| [【Terraform】applyしても差分が消えない！CloudWatch Logsの保持期間ポリシーと併用してみた](https://qiita.com/KyoyaNishida/items/8c0198a6c415cf8faa73) | 45 | 22 | 12-23 | Terraform（構成をコードで管理するツール）の設定と、アカウント側のログ保存期間ポリシーが食い違う現象を確かめています。 |
| [Amazon Bedrock で、モデルごとに「入出力が AWS 側に保持されるか」を確かめる](https://qiita.com/k-morita412/items/6d884d56d294f862b146) | 34 | 3 | 12-23 | AIに送った内容と返答がAWS側に残るかは、モデルごとに違うという調査です。 |
| [AWS Greenlight for Agentsの公式サンプルを動かして、作られたポリシーを読んでみた](https://qiita.com/ohina/items/e491fd22dd3509cb9504) | 15 | 1 | 12-24 | AIエージェントの操作をポリシー（許可ルール）で制限する、プレビュー版機能の試用です。 |
| [ChatGPTとAWS SAPを勉強したら、教員時代に憧れた学習環境がそこにあった](https://qiita.com/N_oka/items/8eb6634cda47587cb9de) | 13 | 2 | 12-22 | SAP（Solutions Architect – Professional、AWSの上位認定資格）の学習にAIを使った体験談です。 |

### Google Cloud

別のクラウド（OCI＝Oracle Cloud Infrastructure）が主題の記事1件を除外しました。

| タイトル | いいね | ストック | 公開日 | 一言要約 |
|---|---:|---:|---|---|
| [生成 AI の使いすぎ、Google Cloud ではどう防ぐ? 気づく・止める・絞るで整理した](https://qiita.com/ta-ito0611/items/16e9df0af3c04e80c1e9) | 31 | 6 | 12-23 | 予算アラートや利用上限など、費用を抑える機能を整理しています。 |
| [新モデルGemini Heliumは本当に安くて速いのか、Gemini 4シリーズと比べてみた](https://qiita.com/y-miyake/items/54a945ff6df1babaaf05) | 29 | 3 | 12-22 | 新しいAIモデルの速度と費用を、同シリーズと実測で比べています。 |
| [Spannerを初めて使って分かった、普通のRDBとは違う癖をまとめてみた](https://qiita.com/k-nakatani/items/806293d454190e72ee92) | 24 | 1 | 12-23 | RDB（リレーショナルデータベース、表形式のデータベース）の感覚との違いを4つ紹介しています。 |
| [Spannerのトランザクションの中と外に何を書くべきか、自動の再実行から考える](https://qiita.com/k-nakatani/items/94abc7a6207942e75a2f) | 24 | 1 | 12-23 | トランザクション（一まとまりの処理）が自動で再実行されるときの注意点です。 |
| [ADK？LangGraph？今さら聞けないAIエージェントのフレームワーク11種を比べてみた【Google Cloud】](https://qiita.com/na-tamura/items/f5df5b80a3ecc6fce4f4) | 21 | 0 | 12-24 | ADK（Agent Development Kit、Googleのエージェント開発キット）などの開発用の土台を比較しています。 |

### Microsoft Azure

クラウドとの関連が薄いと判断した記事1件を除外しました。

| タイトル | いいね | ストック | 公開日 | 一言要約 |
|---|---:|---:|---|---|
| [2026年振り返り：コミュニティでもらった Give を、今度は自分から【一人アドカレ最終日】](https://qiita.com/shahin0809/items/c699a9bdd69c1b6e5960) | 16 | 12 | 12-25 | Microsoft系の技術コミュニティに参加した1年の振り返りです。 |
| [IPAの新しい試験とMicrosoft認定資格の対応表（高度情報技術試験・データマネジメント試験）](https://qiita.com/katohiro_fi/items/519bb6c7d458e886c21a) | 10 | 11 | 12-23 | IPA（情報処理推進機構）の試験再編の公表を受け、分野が近いMicrosoft認定を表にしています。 |
| [Microsoftが描くAIエージェントの未来【Ignite 2026体験レポート】](https://qiita.com/sayu_hana/items/d20a038ec47b739b837e) | 12 | 1 | 12-23 | Microsoftの大型イベントIgniteの現地参加レポートです。 |
| [🗣「Hey Siri、VM を止めて」](https://qiita.com/Olivia_0707/items/d3227cd4ca4e6f9dc19e) | 4 | 1 | 12-23 | VM（仮想マシン）をiPhoneの音声操作で停止する仕組みを作っています。 |
| [ガチガチの閉域Azure環境で、GitHub Copilotに何ができるか試してみた](https://qiita.com/koton_ru/items/360c003e026dca7b0f66) | 3 | 1 | 12-22 | 外向き通信を許可先だけに絞った環境で、AIコーディング支援の動作を確かめています。 |

### Cloudflare

| タイトル | いいね | ストック | 公開日 | 一言要約 |
|---|---:|---:|---|---|
| [ハニーポット作ってどう攻撃されるか見てみた](https://qiita.com/krystasis/items/a901cef1963933f92143) | 9 | 5 | 12-25 | おとりサイトに届いたアクセスを78日間数えた記録です。 |
| [【個人開発】JISOU・JISSENのQiita記事を一括表示するアプリを作りました！【TypeScript/Hono/Cloudflare Workers/D1/GitHub Actions】](https://qiita.com/keikeigo/items/c82f675a3e7b70488381) | 9 | 1 | 12-25 | Workers（サーバー管理なしでコードを動かす仕組み）とD1（Cloudflareのデータベース）を使った記事一覧アプリです。 |
| [AI時代のサイバー攻撃は何が変わったのか？Cloudflareが公開した攻撃事例から考える企業の対策](https://qiita.com/kawbow/items/20edfb40ce08a6f6554c) | 3 | 0 | 12-25 | Cloudflareが公開した事例をもとに、AIで攻撃が速くなる点と対策を整理しています。 |
| [【個人開発】第4回：Cloudflareで独自ドメインのWebメールを作る ～自作画面からのメール送信とD1への送信履歴の保存～](https://qiita.com/kando61/items/a4208660c2d485f2d18d) | 1 | 1 | 12-28 | 自作のWebメールに、送信と送信履歴の保存を追加しています。 |
| [開いた後のWebページの通信を、CSPで止める。止まるもの・止まらないものを実測した](https://qiita.com/sumifuse/items/80287a7310c74b87f8ec) | 2 | 0 | 12-25 | CSP（Content Security Policy、ページの通信などを制限する仕組み）の効き方を実測しています。 |

脆弱性の話題の詳細・スコアは、CISA（米サイバーセキュリティ・社会基盤安全保障庁）やJPCERT/CC（日本の緊急対応組織）の週報を参照してください。

## 📚 定番（直近30日・ストック20以上）

### AWS

- [【Google Cloud】AWSの感覚で触るとずれる！プロジェクト・API・VPC・IAMの違い早見表](https://qiita.com/KyoyaNishida/items/12528d550cf92a24f678)（ストック29）
- [【VIVANT×AWS・前編】1000万ドルのつもりが1億ドル！誤送金システムを作ってみた](https://qiita.com/KyoyaNishida/items/6a6bbfefabd8b40cd5a0)（ストック29）
- [microCMS初体験！Claude Code × microCMS MCPでAWS障害対応Runbook（手順書）の自動起票パイプラインを作ってみた](https://qiita.com/KyoyaNishida/items/50e272692d795cac4fce)（ストック25）

### Google Cloud

- [【Google Cloud】AWSの感覚で触るとずれる！プロジェクト・API・VPC・IAMの違い早見表](https://qiita.com/KyoyaNishida/items/12528d550cf92a24f678)（ストック29）
- [【Oracle AI Database@マルチクラウド】3つの認定で比較したクラウドとの繋ぎ方](https://qiita.com/KyoyaNishida/items/ba8cb9222d6af6dfed5f)（ストック23）
- [【Nano Banana 3】構成図の文字崩れから卒業！SVGで出して手で書き換えてみた](https://qiita.com/KyoyaNishida/items/73d4bc60863bf8275587)（ストック23）

### Microsoft Azure

- [【Oracle AI Database@マルチクラウド】3つの認定で比較したクラウドとの繋ぎ方](https://qiita.com/KyoyaNishida/items/ba8cb9222d6af6dfed5f)（ストック23）

### Cloudflare

該当なし

## ℹ この記事の見方

- 「いいね」は読者の評価、「ストック」は後で読むための保存の数です。
- ホット記事は直近7日の新着を「いいね＋ストック」の多い順に並べた候補から選び、定番は直近30日でストック20以上の記事をストック順に並べています。
- 数値はすべて取得時点の値です。人気の目安であり、記事内容の正確性を保証しません。
- 一言要約はタイトルと本文から読み取れる範囲のもので、内容の追試はしていません。
- 取得できなかった情報源: なし

## 出典

Qiita API v2（公式API）。取得条件は「タグ指定・作成日が2026-12-22以降」（定番は直近30日・ストック20以上）です。

- https://qiita.com/api/v2/items?query=tag%3Aaws
- https://qiita.com/api/v2/items?query=tag%3Agooglecloud
- https://qiita.com/api/v2/items?query=tag%3Aazure
- https://qiita.com/api/v2/items?query=tag%3Acloudflare

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
