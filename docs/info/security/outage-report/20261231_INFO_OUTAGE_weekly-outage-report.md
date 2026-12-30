作成日: 2026-12-31 / STATUS: INFO / TOPIC: OUTAGE / 対象期間: 2026-12-24 〜 2026-12-31

# 週次システム障害まとめ（2026-12-24 〜 2026-12-31）

※ 公開情報（主に検索結果の抜粋）を自分の言葉で要約したものです。12/31 未明（日本時間）時点の内容で、未確認の点はその旨を記しています。

## 🌐 メガテック系

### 1. Cloudflare R2 の一部独自ドメインでエラー（12/29〜12/30）
- 対象: R2（Cloudflare のファイル保管サービス）に独自ドメインを割り当て、かつそのドメインで Cloudflare の機能を一時停止（Pause）していた利用者。
- 影響: HTTP 522／502 エラー（配信元につながらない・応答が不正であることを示すエラー）で取得できない状態。日本時間 12/29 21:02 頃〜12/30 10:57 頃の約14時間。
- 原因: 詳細な原因は抜粋の範囲では未確認。
- 復旧: 修正が適用され解消。
- 出典: https://www.host-tracker.com/en/is-cloudflare-down/incidents/2026-12-30-0135 ／ https://www.cloudflarestatus.com/history

### 2. Cloudflare の小規模障害（12/24〜12/30）
- 12/24 フランクフルトで HTTP 522 エラー増加（約37分）。
- 12/26、12/27 一部利用者で管理画面が利用不可（約34分、約1時間13分）。
- 12/28 経路リーク（通信の道順情報が誤って広がる事象）で R2 に影響（約35分）。
- 12/30 米フェニックスで相互接続回線の不具合（約5時間）。
- 継続中: WARP（VPN のような接続サービス）で利用者の国が誤判定される事象（12/18〜）。接続元の国でサインインを制限している組織では、Microsoft 365 にログインできなくなる可能性があります（前週から継続）。
- 出典: https://www.thefivenines.com/outages ／ https://www.isinternetup.com/updates/2026-12-30

### 3. Microsoft 365 アプリで繰り返しサインインを求められる（12/11〜、継続掲載）
- 対象: Office アプリ（Word、Outlook、Excel など）。起動し直すたびに再サインインを求められる場合がある（管理番号 MO1588495）。
- 影響: サービス停止ではなく利便性の低下。期間内（12/28）にも状況の更新がありました。
- 復旧: Microsoft は修正を配布済み。修正適用後に一度サインインする操作が必要です。全利用者での解消完了は未確認。
- 出典: https://support.microsoft.com/en-us/support/known-issues/users-may-be-prompted-to-sign-in-each-time-microsoft-office-apps-are-restarted ／ https://outageus.com/microsoft

### AWS / Google Cloud / Azure
- Google Cloud: 期間中、広範囲の重大障害は確認できませんでした（https://status.cloud.google.com/）。
- AWS: 新たな大規模障害は確認できませんでした。UAE・バーレーンのリージョン（データセンター群の地域区分）の長期障害は3月から継続中です（https://fourweekmba.com/aws-outages-2026/）。
- Azure: 12/30 15:20 UTC 時点の公開ページに「一部で性能低下」の表示がありましたが、内容は未確認です。その後の確認では「問題なし」の表示でした（https://status.cloud.microsoft/api/posts/azure）。

## 🇯🇵 日系企業系

### 1. SBIネオバンキングシステム：13行の銀行アプリ停止が長期化（12/18〜、12/28 に再開見通し発表）
- 対象: 同社がアプリを提供する13行。SBI新生銀行や地方銀行が含まれると報じられています（13行の内訳は同社未公表）。
- 原因: アプリ開発基盤「Volt MX Development Platform」の脆弱性（ぜいじゃくせい：攻撃に悪用される弱点）を突いた不正アクセス。
- 影響: 12/18 8時頃から全13行のアプリを停止。氏名・口座番号などの個人情報の一部漏えいも確認されています。
- 復旧: 再開は早くても2027年1月下旬以降。インターネットバンキング（ブラウザ版）や ATM などの代替手段は案内されています。
- 出典: https://japan.cnet.com/article/35257113/ ／ https://www.watch.impress.co.jp/docs/news/2168679.html ／ https://www.sbineobanking.co.jp/news/20261218

### 2. ゆうちょ銀行「ゆうちょの国際送金」停止（12/24〜）
- 原因: 12/20〜21 に Web サイトへの第三者の不正アクセスがあり、12/24 に判明。
- 影響: サイトを含むサービス全体を停止。情報の一部が漏えいしたと 12/25 に公表されました（報道集約サイトによると送金人379名・受取人360名）。
- 復旧: 再開時期は未定。
- 出典: https://www.jp-bank.japanpost.jp/news/2026/news_id002560.html ／ https://www.jp-bank.japanpost.jp/news/2026/pdf/nw2026123001.pdf ／ https://security-karte.jp/incidents/jpbank-kokusou-2026/

### 3. 地域・小規模の通信障害（いずれも復旧済み）
- イッツコム: 12/27 川崎市高津区の一部でネット・電話等が停止（緊急メンテナンスの影響）。12/29 都筑区の一部で電話、12/30 高津区の一部でネット・電話等が停止（原因は抜粋の範囲で未確認）。
- NTTドコモビジネス: 12/27 12:39〜13:06、宮城エリアの一部で設備故障により光回線の一部サービスが利用不可。
- 出典: https://www.itscom.co.jp/support/userpage/20261227_483823.html ／ https://www.itscom.co.jp/support/userpage/20261229_484075-2.html ／ https://www.itscom.co.jp/support/userpage/20261230_484113.html ／ https://support.ntt.com/hikari-f-vpn/trouble/detail/26178/

### 参考（障害ではなく予防停止）
- みずほ銀行は、年末年始のサイバー攻撃への予防措置として、インターネットバンキング「みずほダイレクト」とアプリを **2027/1/1 2:00〜1/3 8:00** に停止すると発表しました。ATM は通常通りです。必要な振込や残高確認は事前に済ませておくと安心です。
- 出典: https://www.asahi.com/articles/ASVDY2VKSVDYULFA002M.html

## 所感
今週は大手クラウドの大規模停止は確認できず、Cloudflare の局所的な不具合が中心でした。一方、日本の金融では不正アクセスを原因とするサービス停止が目立ちます。復旧が「数時間」ではなく「数週間以上」になり得るうえ、1つの開発基盤を複数の銀行が共有していると影響が一斉に広がります。複数の手段（ブラウザ版、ATM、別の口座や決済手段）を持っておくことが有効です。

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
