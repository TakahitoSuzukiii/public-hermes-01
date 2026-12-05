作成日: 2026-12-05 / STATUS: INFO / TOPIC: CLOUDHOT / 対象期間: 2026-11-28〜2026-12-05

# Qiita クラウド人気記事 週報（2026-12-05）

## 📌 今週のハイライト
- AWS は re:Invent 2026 関連（Lambda のタイムアウト上限拡大など）と、セキュリティ対策・マイクロクレデンシャル（小さな認定資格）の話題が目立ちました。
- AI エージェント（自律的に作業する AI）を AWS・Google Cloud（ADK など）・Azure（Foundry IQ など）で扱う記事が3分野に共通して増えています。
- Google Cloud は BigQuery の課金の仕組みや Cloud Build の権限など、運用の落とし穴を扱う実践記事が中心です。
- Cloudflare は Workers/D1 を使った個人開発の事例が多く、AI で作ったという声も目立ちました。
- 脆弱性の話題は本記事では扱いません。詳細・スコアは CISA／JPCERT の週報を参照してください。

## 🔥 今週これだけ読む3本
1. 【AWS re:Invent 2026】AWS Lambdaのタイムアウト上限が30分に拡大！設定変更前に確認すべき5つの落とし穴（いいね17／ストック7）
   - 理由: 新発表の影響を実務目線で整理した記事とみられ、Lambda 利用者に直接関係するため。
   - https://qiita.com/KyoyaNishida/items/3c5b9d0e053594b29d71
2. 本番環境に入れるAWSセキュリティ対策6選と、導入前にチームで決めておくこと（いいね27／ストック3）
   - 理由: 今週AWS最多クラスのいいね。対策だけでなくチームでの事前合意にも触れている点が実用的。
   - https://qiita.com/Nao52/items/a9903fbbd26af6fba1b4
3. BigQuery のスロットのしくみと課金を、実際に測りながら解説する（いいね15／ストック1）
   - 理由: 課金の仕組み（スロット＝BigQueryの計算資源の単位）を実測で説明しており、コスト理解に役立つため。
   - https://qiita.com/YuzukiShinohara/items/65685f2eb4c04dd9591b

## 📝 タグ別ホット記事（直近7日）
※数値は取得時点（2026-12-05）の「いいね／ストック」。要約はタイトルから読み取れる範囲です。

### AWS（新着300件から選定。他クラウドや関連の薄い記事1件を除外）
- M5Stack製ロボット スタックチャンに私専属のAWSコンサルタントになってもらいました（27／4・12/3）: 小型ロボットを AWS の相談役にする試み。https://qiita.com/yoshimi0227/items/a44d0975cbe9bc6bb3a9
- 本番環境に入れるAWSセキュリティ対策6選と、導入前にチームで決めておくこと（27／3・11/30）: 本番向けセキュリティ対策の整理。https://qiita.com/Nao52/items/a9903fbbd26af6fba1b4
- はじめてのS3ファイル保存｜どこまで共通化し、flociで何をテストするか（22／2・12/3）: S3 保存処理の共通化と、flociでのテスト範囲の考え方。https://qiita.com/masashige0904/items/01060d810f34862d2ec1
- 【AWS re:Invent 2026】AWS Lambdaのタイムアウト上限が30分に拡大！…（17／7・12/1）: 上限拡大時の注意点を解説。https://qiita.com/KyoyaNishida/items/3c5b9d0e053594b29d71
- 【VIVANT×AWS・後編】1億ドルの誤送金、AWSなら防げてた！？（15／10・11/30）: ドラマを題材に AWS での防止策を考える読み物。https://qiita.com/KyoyaNishida/items/52e57882eb1814ee43c2

### Google Cloud（走査45件。OCI＝Oracle Cloud関連3件を除外）
- BigQuery のスロットのしくみと課金を、実際に測りながら解説する（15／1・12/1）: https://qiita.com/YuzukiShinohara/items/65685f2eb4c04dd9591b
- ADK から Skill Registry のスキルを読み込んでみたら、見に行く先は Agent Registry だった（14／1・12/1）: ADK（Agent Development Kit）でのスキル読み込み検証。https://qiita.com/YuzukiShinohara/items/199562f90b773ba26a80
- Knowledge Studio 入門！AI ごとに分かれる集計の答えをそろえるには（13／1・12/2）: AI による集計結果のブレを揃える方法の入門。https://qiita.com/harunatotsuka/items/1fbef41268eb5b237621
- Compute Engine APIを有効にしていないのに、Cloud Buildのトリガーで編集者権限のSAが生えていた（13／0・12/2）: 想定外のサービスアカウント（SA）権限の調査。https://qiita.com/YuzukiShinohara/items/d97e870a0d093b31e54a
- ADKのGraph Engineeringで、3つのエージェントを並列に動かしてみた（13／0・12/1）: https://qiita.com/YuzukiShinohara/items/0a23af10d91c3e1b1398

### Microsoft Azure（走査34件。AWS Interconnect記事1件を除外）
- Teams＋Copilot 母語で話し、母語で理解する多言語会議。Azure Speech…（5／3・11/29）: 自動言語検出と翻訳字幕の検証。https://qiita.com/makinono/items/df210971af30c0f69c0c
- Foundry IQ ナレッジグラフ解体新書②（2／2・11/28）: Agentic Retrieval（AIが自律的に検索する方式）の実践。https://qiita.com/nohanaga/items/0eb805eb430307edafaf
- 【Azure】Container Appsで最小レプリカ0にしていい条件は？（3／0・11/30）: 判断ガイド。https://qiita.com/Ryutaro_Yamamoto_PCO/items/f37d91f8a9bbced2e194
- Azure Update 2026年11月まとめ（2／0・12/2・Microsoft公式Organization）: 月次アップデートまとめ。https://qiita.com/ManabuYamamoto/items/5dcd26a4587d84ebd82b
- CrowdStrike FalconのログをMicrosoft Sentinelに取り込む方法（1／1・12/2）: https://qiita.com/Brutus/items/d69c6287513f4de93a8d

### Cloudflare（走査53件。文化祭系の関連薄い記事を一部除外、3件）
- 個人的な課題を解決するアプリをたくさん作ってくれてありがとうAI大好き！（13／2・11/30）: https://qiita.com/okayus/items/abb0ecfb6ca82e5e5237
- Cloudflare Workers と GitHub Issues でメール管理システムを自作した話（3／2・12/3）: https://qiita.com/minagishl/items/043ecd98e634cc007f72
- AIでクリップボード共有アプリを作った【個人開発】（2／3・12/1）: https://qiita.com/yangon/items/ab9b32fbc13a741e0c3e
- EmDashを使ってブログを作ってみた（2／2・12/2）: https://qiita.com/MURAMASA2470/items/91fd21e7dd64eb3eea03
- 【個人開発】Next.js + Cloudflare Workers/D1 でアドベントカレンダーサイトを作ってみた（1／1・12/3）: D1 は Cloudflare のデータベース。https://qiita.com/lucaslove/items/b4a6eba58b1789c9d499

## 📚 定番（直近30日・ストック20以上）
- AWS
  - 【AWS】AWS EmulatorでCDK/Terraformのスタックはどこまで動くか（ストック37）https://qiita.com/Nana_777/items/3f3c71525d867b22c9f2
  - 人間がボトルネックになった時代のAIエージェント設計（ストック31）https://qiita.com/Syoitu/items/5bb47c01a8513e52d1b5
  - 東京リージョンで使っていてもバージニア北部に依存しているもの（ストック28）https://qiita.com/yama3133/items/5416c243e14a5406dd6f
- Google Cloud: 該当なし
- Microsoft Azure: 該当なし
- Cloudflare: 該当なし

## ℹ この記事の見方
- いいね・ストック（後で読む保存）数は取得時点の値で、人気の目安であり正確性を保証しません。
- 要約はタイトル等から読み取れる範囲で、本文の全文転載はしていません。
- 取得できなかった情報源: なし。

## 出典
- Qiita API v2（https://qiita.com/api/v2/items）／Qiita タグ別フィード（取得スクリプト fetch-hot.mjs 経由）

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
