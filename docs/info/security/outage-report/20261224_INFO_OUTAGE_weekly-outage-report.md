作成日: 2026-12-24 / STATUS: INFO / TOPIC: OUTAGE / 対象期間: 2026-12-17 〜 2026-12-24

# 週次システム障害まとめ（2026-12-17 〜 2026-12-24）

※ 本記事は公開情報（検索結果の要約部分）に基づく自分の言葉での要約です。詳細は一部未確認のため、断定を避けた記述があります。

## 🌐 メガテック系

### 1. Microsoft 365 サインイン障害・503エラー（12/17）
- 対象: Microsoft 365（Teams等を含む）。欧州・インドの利用者で、サインイン不可や 503 エラー（サーバが一時的に応答できない状態を示す HTTP エラー）が報告された。
- 原因: 詳細は未確認。同週に Azure Front Door（Microsoft の配信・経路制御サービス）の西ヨーロッパでの経路制御層の問題が取り沙汰されている。
- 復旧: 記事執筆時点で復旧作業中との報道。最終的な復旧完了は未確認。
- 出典: https://fourweekmba.com/ （Microsoft 障害まとめ記事）

### 2. Azure DNS の断続的な名前解決失敗（12/14、対象期間直前の参考）
- DNS（ドメイン名をIPアドレスに変換する仕組み）で、Azure Private DNS ゾーン含む一部顧客に 10:55〜16:00 UTC の間、断続的な解決失敗が発生。期間外のため参考記載。
- 出典: Azure status history（https://azure.status.microsoft/ja-jp/status/history/）

### 3. Cloudflare の小規模障害が連続（12/17〜12/23）
- 12/17〜18 CDN（世界各地にコンテンツを分散配信する仕組み）の応答遅延（約24時間）、12/19〜20 サンパウロの通信品質低下（約20時間）、12/21 アムステルダムで HTTP エラー増加（約4時間）、12/23 Durable Objects 等の西部北米エラー（約41分）・ロンドンの遅延など。
- WARP（VPN的サービス）の位置情報が誤判定され、国別アクセス制限をかけた組織で Microsoft 365 サインインに影響しうる事象が 12/18 以降継続調査中。
- いずれもサービス全体停止ではなく局所的（影響度 minor）。
- 出典: https://www.cloudflarestatus.com/history

### AWS / Google Cloud
- AWS Health Dashboard、Google Cloud ともに今週は広範囲の重大障害の報告なし（12/9 に AWS で約8時間の障害報告があったが期間外）。
- 出典: https://health.aws.amazon.com/health/status ／ https://status.cloud.google.com/

## 🇯🇵 日系企業系

### 1. ソフトバンク ホームルーター障害（12/21）
- 発生: 12/21 14:22頃〜12/22 0:00頃（約9時間38分）。
- 影響: 5G/4G ホームルーター中心に全国で通信不能・切断。固定回線・モバイルへの影響は小さめ。
- 原因: 公式発表は確認できず。利用者報告ベースの情報（自動集約サイト）のため、規模は参考値。
- 出典: https://geoblackout.com/jp/live/shogai-softbank-2026-12-21

### 2. 楽天ペイ エラー「AP0001」（12/21〜12/22）
- 内容: 決済不可、楽天ポイント非表示。緊急メンテナンスでカード決済を現金のみにした店舗も。アプリ再インストールで改善した報告あり（個人の報告）。
- 原因・復旧時期: 公式の詳細は未確認。
- 出典: https://matomedane.jp/page/218920

### 3. PayPay 決済エラー報告（12/19〜12/23）
- SNS上で決済エラー報告が散見されるが、公式の障害発表は確認できず、店舗端末側の不具合等との切り分けも不明。参考情報に留める。
- 出典: https://delay.fteinfo.com/down/did00110/

### 4. NTT光電話の故障（12/22、店舗報告）
- 川越市の飲食店がNTT光電話の故障で電話不可、カード端末の通信不具合と告知。単発の店舗報告で、NTT側の公式発表は未確認。
- 出典: 上記 delay.fteinfo.com の投稿集約

### 参考: 金融機関
- 楽天銀行、三菱UFJ eスマート証券、SBI新生銀行などで障害/保守表示あり（12/22〜23）。内容は未確認。出典: https://shogaisokuho.jp/finance.html
- NTTドコモは 11/25 以降、公式の障害発表なし（https://www.docomo.ne.jp/info/network/）。

## 所感
今週は大手クラウドの大規模停止はなく、Cloudflare の局所障害や Microsoft 365 の地域限定の不調といった「小〜中規模が散発する週」でした。日本側はソフトバンクのホームルーター障害と、年末のキャッシュレス決済（楽天ペイ・PayPay）の不調が目立ちます。年末商戦・帰省期は決済が止まると影響が大きいため、現金や別の決済手段を1つ手元に残しておくと安心です。なお日系側の情報は利用者報告ベースが多く、確度は限定的です。

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
