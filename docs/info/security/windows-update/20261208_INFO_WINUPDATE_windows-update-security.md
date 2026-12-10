作成日: 2026-12-08 / STATUS: INFO / TOPIC: WINUPDATE / 対象月: December 2026 Security Updates

# Windows Update 月次セキュリティ更新（Patch Tuesday）December 2026 Security Updates

## 件数（MSRC CVRF API）
- 総CVE: 2382（Critical 287 / Important 1584 / Moderate 434 / Low 49 / 不明 28）
- 悪用確認済み: 3件 / 公開済み: 2件 / 悪用可能性高(More Likely): 43件
- ※MSRCのseverityラベルはCVSSとは別物。

## ⚠️ 最優先: 実際に悪用が確認されているもの
| CVE | 内容 | CVSS | OWASP Risk Rating(推定) | Top10:2025 |
|---|---|---|---|---|
| CVE-2026-142748 | .NET Framework RCE（通称NemesIIS） | 9.8 CRITICAL (v3.1, MSRC=CNA。NVD未取得) | 尤度7.38 HIGH × 影響7.5 HIGH ⇒ Critical | A05 Injection（CWE-94コードインジェクション。Top10公式マッピングは未照合のため推定） |
| CVE-2026-145693 | Exchange Server なりすまし(OWA) ※パッチ未提供・緩和策のみ | 9.3 CRITICAL (v3.1, MSRC=CNA) / ベクタからの算出値も9.3(推定検算) | 尤度6.0 HIGH × 影響5.0 MEDIUM ⇒ High | CWE未確認のため未判定 |
| CVE-2026-139934 | Azure API Management 権限昇格（クラウド側対応済み・利用者対応不要） | 9.8 CRITICAL (v3.1, MSRC=CNA) | 尤度6.25 HIGH × 影響7.5 HIGH ⇒ Critical（推定） | 未判定(CWE未取得) |

NVD API（公式CVSS取得先）は今回503エラーで未取得。上記CVSSはMSRC（Microsoft=CNA）公表値で、NVD Primary値ではない。OWASP値は技術ベースの推定（業務影響は未採点）。

### 深掘り: CVE-2026-142748（NemesIIS）
- **対象**: ASP.NET（Webアプリ基盤）on .NET Framework（3.5 / 4.6.2〜4.8.1）。IISで動くWindows Server上のWebサイトが対象。.NET 5以降・ASP.NET Coreは影響なし。Exchange(OWA)・SharePoint・RD Web Access・WSUS等も載っていれば影響。
- **種類**: コードインジェクション（CWE-94＝攻撃者のコードを生成コードに混入）。ページを動的コンパイルする際、リクエストパスのファイル名がコメントとして埋め込まれ、エスケープされないため、特殊Unicode文字でコメントを閉じて任意コードを注入できる。
- **攻撃の流れ**: 認証不要の細工HTTPリクエスト1件 → 注入コードがコンパイル/実行 → アプリケーションプールの権限（SYSTEMやNETWORK SERVICEの場合も）でコマンド実行。
- **悪用状況**: Huntress報告で12/9から悪用開始、12/10時点で約3,004台。確認された操作は whoami / ipconfig / net user 等の偵察のみ（横展開・情報窃取は未確認）。攻撃グループ名の特定なし。PoCは公開済み。痕跡: w3wp.exeがvbc.exeを起動。
- **一般PCへの影響**: 通常のWindows 11クライアント/開発PCでIISを公開していなければ低い。ただしIISやASP.NETを検証で動かす場合は要確認。
- 出典: MSRC Update Guide、Huntress、NCSC UK、ACSC。

### 深掘り: CVE-2026-145693（Exchange Server）
- **対象**: オンプレミスのExchange Server Subscription Edition（全更新レベル）。Exchange 2016/2019は延長サポート終了で修正予定なし（実質永続的に脆弱との報道。CERT-EU）。
- **種類**: なりすまし（Spoofing、OWA経由。ユーザー操作が必要）。
- **状況**: MSRCは「悪用検知（Exploitation Detected）」。修正パッチは未提供で、Exchange Emergency Mitigation Serviceによる一時緩和策が案内されている。
- **影響**: Exchangeを運用していなければ無関係。

## 📌 要注意（悪用可能性が高い／CVSS9.8以上）: 20件
全20件の一覧（CVE・製品・KB・CVSS 9.8〜9.9 v3.1 MSRC=CNA）は MSRC Update Guide を参照。主なもの:
- 悪用可能性高(More Likely): CVE-2026-130134(Visio RCE) / CVE-2026-130196・CVE-2026-136562(SharePoint RCE) / CVE-2026-135353(Windows OLE RCE)。いずれもOWASP RR推定 尤度6.25 HIGH × 影響7.5 HIGH ⇒ Critical。
- Exchange SE RCE: CVE-2026-118158 / CVE-2026-132575、Kerberos RCE: CVE-2026-132566、Defender RCE: CVE-2026-135332、QUIC RCE: CVE-2026-135352、Intune/Tunnel: CVE-2026-145700、DNS: CVE-2026-122851、OpenSSH: CVE-2026-125570、MIM: CVE-2026-44816/45493/96240、AKS: CVE-2026-136558 ほか。OWASP RR推定 尤度4.75 MEDIUM × 影響7.5 HIGH ⇒ High。

OWASP Risk Rating要因（推定・粗い算出）: 悪用可能性高＝尤度6.25、それ以外＝尤度4.75。影響は機密9/完全7/可用7/追跡7の平均7.5。CVE個別の精査はしていない。Top10は大半がOS/サーバ製品のため対象外とした。

## ☁️ Azureクラウド側（利用者対応不要・参考）
5件。例: CVE-2026-133300 Azure Center for SAP Solutions（CVSS 10）、Exchange Online RCE 2件、Azure API Management。Microsoft側で修正済みで利用者の作業は不要。

## 📰 MSRC公式ブログの補足情報
MSRCブログ（microsoft.com/en-us/msrc/blog）はHTTP 403で本文を取得できなかった。そのためブログ由来の注意点・既知の問題は今回未確認。代替としてMSRC Update Guide個別ページと外部の脅威情報（Huntress等）で裏取りした。

## 対処方法
- Windows Update / WSUS経由で12月の累積更新・.NET Frameworkセキュリティ更新を適用し、IIS/ASP.NETサーバは**再起動まで**実施。
- Exchange SEは緩和策（EEMS）を適用・状況確認。2016/2019は移行を検討。
- 本タスクではsudo/管理者権限の操作は実行しない。適用は管理者が実施。

## 出典
https://msrc.microsoft.com/update-guide/ ／ MSRC CVRF API ／ Huntress / NCSC / ACSC の各公開記事

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
