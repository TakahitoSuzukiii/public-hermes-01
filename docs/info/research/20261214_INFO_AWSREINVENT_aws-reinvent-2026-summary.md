作成日: 2026-12-14 / STATUS: INFO / TOPIC: AWSREINVENT

# AWS re:Invent 2026 総まとめ(エージェント時代の発表を中心に)

- **記録日:** 2026-12-14
- **種別:** GUIDE(調査まとめ)
- **開催:** 2026年11月30日〜12月4日(米国ラスベガス)。基調講演は5本(Developer、CEO、Data & AI、Partner、Technical Innovations)。
- **確認範囲:** AWS公式ブログ・What's New・Amazonニュースルーム・Kiro公式と、国内外の整理記事。**実際に触って試したものはありません。** 状態(GA=一般提供、Preview=プレビュー)は2026-12-04時点の各記事の記載です。

## 0. 3行でいうと
1. 今年の主題は「**エージェントが新しい主要ユーザー**」。チップからセキュリティまで、エージェントが安全に動ける基盤に作り直す、という方向です。
2. 開発者向けは「**書く人から、エージェントが動く環境を作る人へ**」。AWSは社内実践をもとに、10原則「フロンティアエンジニアリング」を公開しました。
3. 統制も同時に出ました。エージェントごとのID、ルールの矛盾検査、隔離実行、費用の上限、といった「**信頼する対象は境界であり、エージェント本人ではない**」という設計です。

```mermaid
flowchart TD
  A["エージェントが主要ユーザー"] --> B["開発の進め方<br/>Kiro Crew / Amplify / 10原則"]
  A --> C["統制と安全<br/>IAM for Agents / Greenlight / Strands Box / Continuum"]
  A --> D["モデルと基盤<br/>Ergo / Bedrock Gateway / Trainium3SR / Nitro V7"]
  A --> E["データ<br/>DuckDB / AWS Context / Aurora branching"]
```

## 1. 開発者向け(Developerキーノート)
- **フロンティアエンジニアリング(10原則):** 手書きコードを1%未満に近づけ、意図の定義・検証の境界・エージェント環境の調整が主な仕事になる、という実践指針です。別記事(060)で詳しく扱います。AWSの主張として「社内で習慣を変えたチームは中央値で4倍、数十チームは2025年比で10倍以上速くリリース」とされています(自己申告)。
- **AWS Amplify(再構築、2026-11-30提供開始):** ホスティング、PostgreSQL、認証、自動生成のData APIを1つにまとめ、コードから公開URLまで1分未満をうたっています。エージェントが同じコマンドでデプロイ、ログ確認、ロールバックできます。東京を含む9リージョン。無料のBasicプラン(25アプリ、2バックエンド)があります。
- **Kiro Crew / Shared Kiro Crew:** 自分のハードウェアで動き続ける、オープンソースの常駐ワークスペースです。記憶とスキルを保持し、スケジュール実行ができます。共有版は、1人の修正がスキルとしてチーム全体に広がります。スキルはファイルなので、チームが読み・編集・廃止できます。
- **Kiro bots:** Crew内の常駐エージェント。コードレビューや課題の仕分けなど、長く続く役割を持ちます。
- **Project C2(限定公開):** エージェントと自動推論(ルール違反を数学的に検証する技術)を組み合わせ、まれな並行処理のバグを探します。AWSは「主要OSS22件で800件超のバグ」と述べています(自己申告)。
- **AWS Emulator:** AWSのAPIをローカルで再現し、AWSアカウントなしで動きます。エージェントの高速な試行に向きます。
- **Agent Toolkit for AWS / Strands harness / Strands Box:** エージェントにAWSの知識と安全柵を与える道具、1行で使える自作エージェントの枠組み、OSレベルの隔離とポリシーで動かす実行箱です。Strands harnessは、6つのベンチマークで他の枠組みよりトークンが28%少ない、とAWSは述べています(自己申告)。
- **Aurora DSQLの外部キー対応、AWS Continuum(脆弱性の検出と修正案の生成)** など、「本番に出す前に壊さない」ための機能も並びました。

## 2. CEOキーノート(基盤・モデル・統制)
- **Amazon Ergo(GA):** ソフトウェア開発とエージェント向けのオープンウェイトのモデルです。Bedrockで使え、SageMakerで微調整もできます。高速版のErgo Turboもあります。
- **Bedrock Gateway(限定プレビュー):** ユーザーやアプリ単位で、使えるモデルと利用額の上限(日・週・月)を管理します。上限に達したら別のモデルへ切り替えられます。
- **IAM for Agents(プレビュー):** エージェントとワークロードに、検証可能な独自IDを発行します。認証情報は短期間で自動更新され、CloudTrailでエージェントごとの操作を追えます。
- **AWS Greenlight(プレビュー):** 自動推論で、エージェントに課すルールの抜けと矛盾を見つけます。承認したルールは**エージェントの外側で強制**されます。
- **AWS Assurance(GA):** 監査の証跡を自動収集し、SOC 2やPCI DSSなど15以上の枠組みに対応づけます。
- **AWS Continuum(新機能はプレビュー):** サプライチェーン保護、未登録エージェントの検出、脅威対応が追加されました。
- **基盤:** Nitro V7(帯域1.6Tbps)、Nitro Sandboxes(EKS/ECSの単位で隔離)、Graviton5、EC2 P7(NVIDIA Rubin)、Trainium3SR(推論向け、プレビュー)、Trainium4(2027年後半予定)。

## 3. Data & AI キーノート
- **DuckDB:** Athenaの新エンジンになり(プレビュー)、AWSは「従来より最大2倍速く、費用は最大50%減」としています。EMR・Redshiftにも広がります。
- **AWS Context(GA):** 業務用語、指標、ルールをグラフにまとめ、エージェントがMCP経由で参照できます。
- **Aurora PostgreSQLのブランチ機能(プレビュー):** 本番データから分岐したDBで、本番に影響せず変更を試せます。エージェントによる変更の安全な試験場になります。
- **AWS Ops Agent(一部プレビュー):** 旧DevOps Agent。障害調査や改善提案を行います。
- **AgentCore:** エージェント単位とフリート単位の費用可視化、評価の低価格化などが追加されました。

## 4. 一歩引いて見ると
- **共通の設計思想:** 「エージェントを賢くする」より「**エージェントが失敗しても被害が出ない境界を作る**」に投資が寄っています(ID、隔離、ルールの外部強制、費用上限、DBブランチ)。
- **自己申告の数値に注意:** 4倍・10倍・800件・28%などはAWS自身の発表です。第三者による検証は、今回の確認範囲では見つかっていません。
- **導入の壁:** 業界アナリストは、AWSの原則は自社のエンジニアリング資源を前提にしており、そうでない組織は「導入初期に生産性が落ちる谷(Jカーブ)」を越えにくい、と指摘しています。ツールより**習慣の変更**が成否を分ける、という見方です。
- **単独製品の落とし穴:** Amplifyのように1コマンドで公開できる分、エージェント主導のデプロイが既存のセキュリティ手順を迂回しないよう、組織側のルール整備が要る、という指摘もあります。

## 5. 自分の関心事とのつながり
- **レビュー最小化(REVIEWLESS):** 10原則の「高速なフィードバックを与える」「AIの出力にも人間の基準を適用する」「境界を信頼する」は、レビュー最小化の柱(検証手段、機械的な関門、仕組みによる強制)とほぼ一致します。
- **自動化と承認(HITL):** Greenlight、IAM for Agents、Bedrock Gatewayは、「どこまで自律に任せ、どこで人が承認するか」を仕組みにする流れです。
- **定期実行の調査(cron):** Kiro Crewのスケジュール実行と常駐エージェントは、すでに運用している週次ウォッチのような仕組みの、製品化された形といえます。

## 6. 確認できなかった点
- 各製品の料金の詳細、東京リージョンでの提供時期(Amplifyを除く)は未確認です。
- Project C2、Greenlightなどは限定公開またはプレビューで、実運用での評価は出揃っていません。
- 基調講演の映像そのものは視聴しておらず、公式の文書と整理記事で確認しています。

## 7. 参考(公式を優先)
- AWS re:Invent: https://aws.amazon.com/events/reinvent/
- Amazonニュースルーム まとめ: https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates
- AWS News Blog(開発者向け): https://aws.amazon.com/blogs/aws/aws-builds-new-paths-from-idea-to-app-for-developers/
- AWS News Blog(エージェント向け): https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/
- Amplify: https://aws.amazon.com/about-aws/whats-new/2026/11/reintroducing-aws-amplify-for-web-apps/
- Shared Kiro Crew: https://www.aboutamazon.com/news/aws/kiro-crew-shared-ai-agent-enterprise
- Kiro フロンティアエンジニアリング: https://kiro.dev/topics/frontier-engineering/
- 国内の整理(Qiita): https://qiita.com/yuki_1012_1101/items/df659cde167600484ca2
- 論評(TechTarget): https://www.techtarget.com/news/new-aws-framework-dev-tools-pledge-ai-gains-but-face-org-friction/876438/

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
