作成日: 2026-12-15 / STATUS: INFO / TOPIC: CLOUDHOT / 対象期間: 2026-12-08〜2026-12-15

# Qiita クラウド人気記事 週報（AWS / Google Cloud / Azure / Cloudflare）

## 📌 今週のハイライト

- AWS は「re:Invent 2026（AWS 最大の年次イベント）」の新機能まとめと、AI エージェント関連（DevOps Agent、Nova Sonic、AgentCore など）の記事が目立ちました。
- Google Cloud は Gemini・ADK（Agent Development Kit、AI エージェント開発キット）の検証記事が上位を占めました。
- Azure は Microsoft Foundry（AI アプリ・エージェント開発基盤）と、Entra ID（Microsoft の認証基盤）のテナント設計が話題です。
- Cloudflare は開発記録・活用事例が中心で、今週は指標（いいね）が全体に控えめでした。
- 4分野とも「生成 AI・AIエージェント」が共通テーマになっています。

## 🔥 今週これだけ読む3本

1. 【AWS re:Invent 2026 まとめ】結局どれが大事？厳選50アップデート＆注目5機能を実機検証してみた（いいね27 / ストック10）
   - 理由: 大量の発表から重要なものを絞って検証しており、全体像をつかむのに向きます。
   - https://qiita.com/KyoyaNishida/items/0c1c506240fec978caf0
2. 【CloudWatch Logs】10個のはずが45個！保持期間ポリシーのドライランで見えた無期限の落とし穴（いいね26 / ストック9）
   - 理由: ログの保持期間設定（コストや運用に直結）の落とし穴を、実際に試した結果から学べます。
   - https://qiita.com/KyoyaNishida/items/d0e089250cd529731c59
3. Cloud Run に IAP を直接付けたら、ログイン画面もロードバランサも要らなくなった（いいね11 / ストック1）
   - 理由: IAP（Identity-Aware Proxy、アクセス制御の仕組み）を Cloud Run に直接付ける構成で、構成が簡素になる実用的な話題です。
   - https://qiita.com/k-nakatani/items/83a141dcd2937aa7e583

## 📝 タグ別ホット記事（直近7日）

各節の数値は取得時点（2026-12-15）のものです。除外は宣伝色が強い記事・クラウドとの関連が薄い記事です。

### AWS
（取得した上位15件から選定。除外: 1件）

- 【AWS re:Invent 2026 まとめ】結局どれが大事？厳選50アップデート＆注目5機能を実機検証してみた — いいね27 / ストック10 / 2026-12-08
  - re:Invent の発表から重要なものを選び、実機で試した内容。 https://qiita.com/KyoyaNishida/items/0c1c506240fec978caf0
- 【CloudWatch Logs】10個のはずが45個！保持期間ポリシーのドライランで見えた無期限の落とし穴 — いいね26 / ストック9 / 2026-12-08
  - ログの保持期間ポリシーを試験適用（ドライラン）したら、想定より多くのロググループが対象だったという検証。 https://qiita.com/KyoyaNishida/items/d0e089250cd529731c59
- 【AWS AI系サービス入門】AWS DevOps Agent入門 — いいね17 / ストック1 / 2026-12-08
  - 運用を支援する AI エージェントサービスの入門紹介。 https://qiita.com/uyoshimo0106/items/ae04a978c9a4ebc2f6d6
- AWSでリッチなジョブを実現する — いいね16 / ストック1 / 2026-12-14
  - AWS 上でのジョブ（バッチ処理）の実現方法に関する記事。 https://qiita.com/takoikakani/items/084183f449e969d0fac0
- AWS試験で習ったIAM、ユーザーの登録はIdentity Centerを使うべき理由 — いいね13 / ストック1 / 2026-12-13
  - IAM（権限管理）ユーザーではなく IAM Identity Center（シングルサインオン基盤）を使う理由の解説。 https://qiita.com/namatya/items/82c095a549cdcd99fdea

### Google Cloud
（取得した上位15件から選定。除外: 0件）

- 判定AI「Gemini Decisions API」を試したら、聞き方で確率が大きく変わった — いいね18 / ストック3 / 2026-12-09
  - 質問の仕方で判定の確率が変わることを検証。 https://qiita.com/y-miyake/items/107f8d092fe6b3cf5aee
- ADKのload_skill_from_markdownを試したら、SKILL.mdをフォルダに置かなくても使えた — いいね18 / ストック0 / 2026-12-09
  - ADK のスキル読み込み機能の挙動検証。 https://qiita.com/YuzukiShinohara/items/8bab234016d886dce5c6
- ADKのGroundingPluginで回答を検証してみたら、事実どおりの短い回答に引用が付かなかった — いいね17 / ストック0 / 2026-12-09
  - 回答の根拠付け（グラウンディング）プラグインの挙動検証。 https://qiita.com/YuzukiShinohara/items/83475b41a6933a0f8e4b
- Knowledge Studio で用語を列に紐付けるうえでの注意点！ — いいね16 / ストック1 / 2026-12-09
  - AI に用語の意味を正しく伝えるための設定上の注意点。 https://qiita.com/harunatotsuka/items/fc5762974ae6fd32e2a5
- 【Nano Banana 3】構成図の文字崩れから卒業！SVGで出して手で書き換えてみた — いいね8 / ストック7 / 2026-12-14
  - 画像生成の文字崩れを SVG 出力と手修正で回避する工夫。 https://qiita.com/KyoyaNishida/items/73d4bc60863bf8275587

### Microsoft Azure
（取得した上位15件から選定。除外: 1件）

- Entra ID は1テナントが基本 ー テナント設計のベストプラクティス — いいね9 / ストック5 / 2026-12-13
  - 組織の認証基盤をテナント1つにまとめる設計の考え方。 https://qiita.com/katohiro_fi/items/30fd5a300aa1e9e2d3d0
- Microsoft Foundryで障害対応AIエージェントを構築する — いいね9 / ストック0 / 2026-12-08
  - 障害対応を支援する AI エージェントの構築例。 https://qiita.com/t2-azuma/items/5c5fdf7a1395cd07fcef
- Azure Easy Authは本当にEasyなのか？ ローカル開発について考えてみた — いいね8 / ストック0 / 2026-12-08
  - App Service の簡易認証機能とローカル開発の相性の考察。 https://qiita.com/yomu_n/items/30556386b09c33796a4f
- Azure Portal の作成画面に「それ、消せないよ」と警告を出すツールを作ったよ — いいね7 / ストック2 / 2026-12-09
  - 作成後に変更できない設定を事前に警告する自作ツール。 https://qiita.com/KoheiKushida/items/aa8e3a2fd6c27c6c7c70
- 「ないなら作る」から始まった、社内 Azure コミュニティのドタバタな3ヶ月 — いいね7 / ストック0 / 2026-12-11
  - 社内 Azure コミュニティ立ち上げの体験談。 https://qiita.com/KoheiKushida/items/5a6061fa4b5c52ac8d5a

### Cloudflare
（取得した上位15件から選定。除外: 3件。いいね数は全体に小さめ）

- 5,000本動画の進捗もSNS自動投稿もAI残量も。社内ダッシュボード「GridHub」が業務プラットフォームに育つまで — いいね9 / ストック0 / 2026-12-09
  - 社内ダッシュボードの成長記録。 https://qiita.com/izumi_ryousuke/items/92fc4ba36ac5268bbe1b
- AI エージェントが読みやすいウェブサイトを作るために — いいね4 / ストック0 / 2026-12-14
  - AI が読み取りやすいサイト作りの考え方。 https://qiita.com/mgsh_m_j_/items/e81db957aaec2023af85
- 独自ドメインのメールアドレスを無料で作る方法 Cloudflareで3つ作ってみた — いいね4 / ストック0 / 2026-12-09
  - Cloudflare のメール転送機能で独自ドメインのアドレスを作る手順。 https://qiita.com/satouyoshiaki/items/c11559e91e7f3ec81ec2
- Cloudflare Hyperdrive で PostgreSQL に繋ぐときに確かめること — いいね2 / ストック1 / 2026-12-10
  - Hyperdrive（DB 接続の高速化機能）利用時の確認ポイント。 https://qiita.com/MAA39/items/d4b5db00fde752962dda
- バナー1枚に回避策が3つ。WordPress運用でたまった技術的負債を、EmDashへの移行でどう減らしたか — いいね4 / ストック0 / 2026-12-12
  - WordPress から EmDash への移行事例。 https://qiita.com/izumi_ryousuke/items/db5c1a52d02163b2ba84

## 📚 定番（直近30日・ストック20以上）

- AWS
  - 人間がボトルネックになった時代のAIエージェント設計 — ストック34 / https://qiita.com/Syoitu/items/5bb47c01a8513e52d1b5
- Google Cloud: 該当なし
- Microsoft Azure: 該当なし
- Cloudflare: 該当なし

## ℹ この記事の見方

- いいね数・ストック数（ストック＝後で読むための保存数）は**取得時点（2026-12-15）の値**です。人気の目安であり、正確性・内容の質を保証するものではありません。
- 要約はタイトルと取得できた情報から読み取れる範囲で書いています。詳細は各記事をご確認ください。
- 脆弱性に関する話題は本記事では扱いません。詳細・スコアは CISA／JPCERT の週報を参照してください。
- 取得できなかった情報源: なし

## 出典

- Qiita API v2（記事一覧・タグ検索）: https://qiita.com/api/v2/docs
- 各記事の URL は本文中に記載

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
