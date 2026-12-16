作成日: 2026-12-17 / STATUS: INFO / TOPIC: OUTAGE / 対象期間: 2026-12-10 〜 2026-12-17

# 週次システム障害まとめ（2026-12-10 〜 2026-12-17）

※ 本記事は公開情報（検索結果の要約部分）に基づく要約です（出典URL明記）。詳細は一部未確認のため、断定を避けた記述があります。

## 🌐 メガテック系

### 1. Microsoft Azure Storage 複数リージョン障害（OneDrive / SharePoint / Outlook 等にも波及）
- **発生日:** 2026-12-13 17:20〜17:30 頃（UTC）＝日本時間 12/14 午前2時台。約11時間続いたとの報道
- **対象サービス:** Azure Storage（Microsoftのクラウド上のデータ保管サービス）。それに依存する仮想マシン（VM）、Microsoft 365 の OneDrive・SharePoint・Outlook など
- **原因:** 報道によれば、ストレージサーバーを管理する「ホストエージェント（各サーバー上で動く管理ソフト）」の不具合、またはメモリ破損（メモリ上のデータが壊れること）と伝えられています。報道ごとに表現が異なり、最終的な公式事後報告（PIR）は未確認です。
- **影響範囲:** 複数リージョンでストレージが一時利用不可となり、リクエスト失敗が発生。インドでは大手航空会社が約300便を欠航、西ヨーロッパでも業務に影響したとの報道があります。
- **復旧状況:** 12/14 早朝（現地）にはほぼ復旧、Microsoft は復旧を表明。
- 出典: https://www.theregister.com/off-prem/2026/12/13/microsofts-latest-outage-is-mostly-over/5316267 / https://www.theguardian.com/technology/2026/dec/14/microsoft-outages-cancel-india-flights-disrupt-europe-services / https://cybersecuritynews.com/microsoft-azure-services-outage/ / https://www.southwellcomputercentre.com/p-microsoft-outage-azure-storage-onedrive-sharepoint-outlook-december-2026.html

### 2. Meta（Instagram / Facebook）の障害
- **発生日:** 2026-12-13〜14 頃（Azure障害と同時期に報道）
- **対象サービス:** Instagram・Facebook
- **原因:** Metaは原因を公表しておらず、Azure障害との関連も未確認。
- **影響範囲:** 数千件規模の障害報告（正確な利用者数は不明）。
- **復旧状況:** 報道時点で復旧済みとされています。
- 出典: https://www.nytimes.com/2026/12/14/technology/microsoft-azure-outage-meta-instagram-down.html （他、CBS News等の報道）

### 参考: AWS
- 12/14 05:00〜06:00（UTC）頃に利用者報告が通常の約3倍に増えた一時的な報告がありますが、AWS公式のステータス投稿はなく詳細不明です。
- 中東リージョン（バーレーン/UAE）は3月から継続している既知の停止状態で、今週の新規障害ではありません。
- 出典: https://instatus.com/now/aws.amazon.com/outages/2026-12-14-05 / https://checkupstream.com/status/aws

## 🇯🇵 日系企業系

今週は、全国規模の大規模障害（大手キャリア・メガバンク）の報告は今回の検索範囲では確認できませんでした。小規模なものを記載します。

### 1. 一部クラウド/サーバー事業者・地方銀行の小規模障害
- **CPI（KDDIグループの法人向けレンタルサーバー）:** 12/15 00:20〜09:50 に特定のメールサーバーで障害（約9.5時間）。復旧済み。出典: https://www.cpi.ad.jp/support/maintenance/
- **地方銀行（こうぎん系）ローン Webお申込み:** 12/16 から、保証会社（オリエントコーポレーション）側システムの不具合で一部ローンのWeb申込受付を一時停止との投稿あり（復旧状況は未確認）。出典: https://x.com/shogai_sokuho
- **ACワークス:** 情報漏えいを伴うサービス停止の続報が12/11〜12/16に継続（詳細は出典参照）。出典: https://funshitsu.com/status/

### 参考（対象期間外）
- 12/2 au通信障害の報告、11月のNTTドコモ5G SA全国障害（3回）は前週以前の事案のため再掲しません。

## 所感（今週の傾向）
- Azure Storage のようなクラウドの「土台」の障害が、Microsoft 365・航空など実社会へ連鎖する構図が目立ちました。航空会社の欠航まで出た点は、単一クラウド依存のリスクを示します。
- 同時期に起きたMetaの障害との因果は不明で、安易に結びつけない方が安全です。
- 日系は大型障害こそ無いものの、保証会社など「裏側の委託先システム」の不具合が表の金融サービスを止める例が見られました。
- 調査上の制約: 検索は12回の上限内で実施し、公式事後報告までは確認できていません。

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
