作成日: 2026-12-11 / STATUS: INFO / TOPIC: OUTAGE / 対象期間: 2026-12-04 〜 2026-12-11

# 週次システム障害まとめ（2026-12-04 〜 2026-12-11）

※ 本記事は公開情報の要約です（出典URL明記）。用語は初出時に注釈しています。

## 🌐 メガテック系

今週は「全世界規模の大規模障害」の報告は確認できませんでした。小規模なものを2件記載します。

### 1. Cloudflare 各種小規模障害（ダッシュボード中心）
- **発生日:** 2026-12-01 / 12-04 / 12-09（UTC）
- **対象サービス:** Cloudflare（CDN＝世界中のサーバーでWebを高速配信する仕組み）の管理画面（Dashboard）・API・Workers/Pages 等
- **内容:** 12/4 はObservability（監視機能）のDashboard/APIでエラー（約2.5時間）。12/9 は欧州リージョンのDashboardが遅くなる障害（約1時間20分）、Workers/Pagesのアップロードエラー、WARP（VPN的アプリ）の一時エラーなど。
- **原因:** 公式ステータスでは詳細未公表。
- **影響範囲:** いずれも公式に「CDNのキャッシュ配信やセキュリティ機能には影響なし」と明記。管理操作側のみ。
- **復旧:** すべて解決済み。
- 出典: https://www.cloudflarestatus.com/incidents/g80h2zlfznd0 / https://www.cloudflarestatus.com/incidents/d8gph0w0uzdx / https://www.cloudflarestatus.com/history

### 2. AWS 中東リージョン（me-south-1 バーレーン / me-central-1 UAE）の継続的な停止状態
- **発生日:** 今週の新規障害ではなく、2026年3月からの長期継続事案（12/8時点でも停止表示）
- **原因:** 報道によれば、紛争に伴う攻撃でデータセンターが損傷（火災・停電等）。9月にはAWSが一部データの復旧不可を通知したと報じられている。
- **影響範囲:** 当該リージョンのみ（東京リージョンなど他リージョンは正常と表示）。
- **復旧状況:** 継続中。
- 出典: https://www.infoq.com/news/2026/09/aws-middle-east-data-loss/ / https://health.aws.amazon.com/health/status
- 注: 12/10にSNS上でAWS関連の不具合報告増加が見られたが、原因・規模を裏付ける一次情報は確認できず、本記事では障害認定していません。

Google Cloud / Azure / Microsoft 365 / Meta / Apple は、今週の大きな障害報告を確認できませんでした（なお、Microsoft 365の大規模障害は11/12の件で今週ではありません）。

## 🇯🇵 日系企業系

### 1. JAL・ANA 空港搭乗システム障害（委託先アマデウス社）
- **発生日:** 2026-12-09 12:30ごろ
- **対象サービス:** 搭乗手続き・保安検査場・搭乗口のシステム（欧州IT企業アマデウス社が提供する予約・搭乗システム）
- **原因:** 報道によれば、委託先のITインフラの「設定変更」。JALはサイバー攻撃ではないとしている。
- **影響範囲:** JAL国内線116便欠航、約1万4千人に影響。ANAも一部欠航（報道では2便）。東海道新幹線にも臨時対応が出たと報じられた。
- **復旧状況:** JALは16:15頃、ANAは17:30頃に復旧。12/10は通常運航の見込み。
- 出典: https://www.itmedia.co.jp/business/articles/2612/09/news078.html / https://www.jal.co.jp/ja-jp/news/general/2026/other/261209.html / https://news.tv-asahi.co.jp/news_society/articles/900206254.html

### 2. NTTドコモ ドコモオンラインショップ・My docomo 緊急メンテナンス継続（不正アクセス）
- **発生日:** 2026-11-04 に不正アクセス確認、11/5 から停止（今週も継続）
- **原因:** 外部からの不正アクセス（最大約30万件の顧客情報流出、マイナンバーカード情報は含まず）。
- **影響範囲:** オンラインショップでの機種購入・新規契約等が停止。My docomoは大半が再開済みだが、ファミリー割引新規申込・smartあんしん補償等は一部停止中。
- **復旧状況:** 12/10時点でオンラインショップは再開時期未定。
- 出典: https://www.docomo.ne.jp/info/notice/page/261126_00_m.html / https://shimajiro-mobiler.net/2026/12/08/post89005/
- 注: 前週以前の記事と一部重複する継続事案です。

### 参考: 通信・決済の軽微な障害
障害速報サイトでは、auやUQ WiMAXの地域別障害表示、Yahoo! JAPANのシステム障害報道（12/10）、ペイジー・au PAY等の障害/保守表示がありましたが、原因・規模を示す一次情報は確認できませんでした（調査上限のため深掘りせず）。出典: https://shogaisokuho.jp/finance.html

## 所感（今週の傾向）
- 今週目立ったのは「委託先1社の設定変更が、複数の航空会社に同時に波及する」型の障害です。サプライチェーン（外部委託先への依存）のリスクを改めて示しています。
- メガテックは小粒な管理画面系の障害が中心で、落ち着いた1週間でした。
- ドコモは不正アクセス対応が約5週間続いており、「障害」というよりセキュリティ事故の長期化として注視が必要です。
- 注意: 検索回数上限（12回）内の調査のため、網羅性は限定的です。

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
