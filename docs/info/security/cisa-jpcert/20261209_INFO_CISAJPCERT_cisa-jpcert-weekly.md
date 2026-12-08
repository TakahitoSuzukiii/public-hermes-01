作成日: 2026-12-09 / STATUS: INFO / TOPIC: CISAJPCERT / 対象期間: 2026-12-02〜2026-12-09

# CISA・JPCERT/CC 週報（2026-12-09）

## 📌 今週の要点

- **CISA KEV**（Known Exploited Vulnerabilities＝悪用が確認された脆弱性）の新規追加は **5件**（カタログ総数 1,815件）。先週の6件から微減。
- **ランサムウェア悪用が確認されたもの: 0件**（全5件が「Unknown＝不明」）。
- 注目: **Microsoft Exchange Server（OWAのXSS）**、**Azure API Management（認可不備で管理操作が可能）**、**PingIDM（ID管理基盤の権限不備2件）**。ID・メール・API基盤という「組織の要」が並んだ週。
- JPCERT/CC の注意喚起（at始まり）は **今週は0件**。フィード内は Weekly Report（wr261202）15項目のみ。
- KEV 5件のうち **3件は対処期限が既に経過、Exchange は 12-10 期限**（米国連邦機関向け期限）。

## 🔥 CISA KEV（悪用が確認された脆弱性）

新規追加: **5件**（2026-12-03〜12-07 追加）

| CVE | ベンダー | 製品 | 追加日 | 対処期限 | ランサムウェア悪用 | 概要（要約） |
|---|---|---|---|---|---|---|
| [CVE-2026-145693](https://nvd.nist.gov/vuln/detail/CVE-2026-145693) | Microsoft | Exchange Server | 12-07 | 12-10 | Unknown | OWA（Outlook on the web）でXSS（スクリプト注入）。細工メールを開くだけで、認証なしの攻撃者がその利用者として閲覧・送信できる |
| [CVE-2026-139934](https://nvd.nist.gov/vuln/detail/CVE-2026-139934) | Microsoft | Azure API Management (APIM) | 12-04 | 12-07 | Unknown | APIM Classicの認可不備。認証なしで管理操作（シークレット管理含む）が実行され得る |
| [CVE-2026-80325](https://nvd.nist.gov/vuln/detail/CVE-2026-80325) | Ping Identity | PingIDM | 12-04 | 12-07 | Unknown | 重要リソースへの権限設定不備。認証済みユーザがポリシー検証機能経由でサーバ上の任意スクリプトを実行できる |
| [CVE-2026-80326](https://nvd.nist.gov/vuln/detail/CVE-2026-80326) | Ping Identity | PingIDM | 12-04 | 12-07 | Unknown | 権限の引き継ぎ不備。低権限ユーザがオブジェクトのコピーでフィールド単位のアクセス制御を回避し権限昇格し得る |
| [CVE-2026-87887](https://nvd.nist.gov/vuln/detail/CVE-2026-87887) | Acronis | Acronis Backup（cPanel & WHM / Plesk 用） | 12-03 | 12-17 | Unknown | 認可の誤りにより機密情報が漏れる |

> ※対処期限（dueDate）は **米国連邦機関向けの期限** だが、一般の組織でも優先度の目安になる。

## 🎯 CVSS・OWASPスコア

> 📌 KEVやJPCERTの見出し・重大度ラベルは **CVSSではなく別物** です。CVSS（Common Vulnerability Scoring System＝共通脆弱性評価システム、0.0〜10.0）は NVD（米国の脆弱性DB）の値。出所の *Primary* は NVD自身の採点、*Secondary* は発行元(CNA＝CVE採番機関)の採点です。v3.0/v3.1/v4.0は数値が比較できません。

採点対象: KEV新規5件＝5件（上限20件以内）。JPCERT注意喚起は今週なしでCVE無し。CISAのICSアドバイザリ記載CVEは優先度の都合で今回は未採点。

### ① CVSS（NVD取得値）

| CVE | 概要 | スコア | 深刻度 | 版 / 出所 | ベクタ |
|---|---|---|---|---|---|
| CVE-2026-145693 | Exchange OWA XSS | **9.3** | CRITICAL | v3.1 / Secondary（Microsoft） | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:N` |
| CVE-2026-139934 | Azure APIM 認可不備 | **9.8** | CRITICAL | v3.1 / Secondary（Microsoft） | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-80325 | PingIDM 任意スクリプト実行 | **9.9** | CRITICAL | v3.1 / Primary（NVD）。v4.0は9.3（Secondary: Ping Identity） | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| CVE-2026-80326 | PingIDM 権限昇格 | **8.8** | HIGH | v3.1 / Primary（NVD）。v4.0は9.3（Secondary: Ping Identity） | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-87887 | Acronis Backup 情報漏えい | **7.5** | HIGH | v3.0 / Secondary（Acronis）※v3.1なし | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |

### ② OWASP Risk Rating（推定）

「起きやすさ（尤度）×被害の大きさ（影響度）」を0〜9で評価（LOW<3 / MEDIUM 3〜<6 / HIGH 6〜9）。**公式値ではなく技術面のみの推定**（業務影響は未採点）。KEVは悪用実績があるため動機(motive)を高め(9)に置いた（`owasp_rr.py` で算出）。

| CVE | 尤度 | 影響度 | 総合（推定） | 根拠 |
|---|---|---|---|---|
| CVE-2026-139934 | 7.25 HIGH | 7.0 HIGH | **Critical** | 認証不要・遠隔。管理操作が可能（機密9/完全7/可用5/追跡7） |
| CVE-2026-80325 | 6.12 HIGH | 7.0 HIGH | **Critical** | 要認証のため機会を低め(4)に。スクリプト実行で影響大（機密9/完全7/可用5/追跡7） |
| CVE-2026-145693 | 7.0 HIGH | 5.0 MEDIUM | **High** | 利用者の操作が必要。セッション内の閲覧・送信（機密7/完全5/可用1/追跡7） |
| CVE-2026-80326 | 6.12 HIGH | 5.0 MEDIUM | **High** | 要認証の権限昇格（機密7/完全5/可用1/追跡7） |
| CVE-2026-87887 | 7.25 HIGH | 4.5 MEDIUM | **High** | 情報漏えい中心（機密9/完全1/可用1/追跡7） |

### ③ OWASP Top 10:2025 対応

Top 10はWebアプリ向け分類。以下は **推定**で、公式ページのMapped CWEsとの厳密な照合までは行っていない目安です。

| CVE | CWE | カテゴリ（推定） |
|---|---|---|
| 145693 | CWE-79（XSS） | A05 Injection |
| 139934 / 87887 | CWE-863（不正な認可） | A01 Broken Access Control |
| 80325 | CWE-732（重要リソースへの不適切な権限設定） | A01 Broken Access Control（推定） |
| 80326 | CWE-281（権限の不適切な保持） | A01 Broken Access Control（推定） |

### ④ 今週の優先度の所見

- **Exchange（OWA）** はCVSS 9.3、対処期限が 12-10 と最も近い。メール基盤は影響範囲が広く、Microsoftの公式案内に沿った緩和策・更新の確認が先決。
- **PingIDM 2件** は要認証だが、ID管理基盤であり突破されると波及が大きい。同日追加のため、両方を同時に確認するのが効率的。
- **Azure APIM** はクラウドサービス側の不備。利用有無（Classic階層か）と、ベンダー案内の緩和状況の確認が必要。
- CVSS（理論上の深刻さ）とKEV（実際の悪用）は別軸。Acronis（7.5）も悪用実績ありのため軽視しない。

## 🛰 CISAアドバイザリ

合計13件 / 内訳: ICS（Industrial Control Systems＝産業制御システム）9件、Alert 3件、Advisory 1件。

- **Alert（3件）:** KEV追加の告知（12-03に1件、12-04に3件、12-07に1件。内容は上記KEV表と同一）。
- **Advisory（1件）:** Defense Critical Infrastructure Community Coordination Guide（12-02）— 防衛関連の重要インフラ関係者向け連携ガイド。
- **ICS（9件、12-08公開、ICSA-26-342-01〜09）:** 主要ベンダーは Siemens（Mendix OIDC Provider / Mendix Runtime / Desigo CC・Siveillance Control / Industrial Edge 系 計5件）、Hitachi Energy（RTU500 CMU。CVE 17件）、Schneider Electric、CISA Malcolm（CVE 10件）、CEFALY Connected。

## 🇯🇵 JPCERT/CC 注意喚起

- **注意喚起（at始まり）:** 今週は **0件**。
- **Weekly Report（wr261202、15項目、12-02）:** GeoServer、Drupal core、Jenkinsプラグイン、Mozilla、Apache Tomcat、OpenSSL、VMware、ASUS、Adobe、Hex.pm、Ghostscript、Elastic、Google Chrome、HPE の脆弱性情報と、「TSUBAMEレポート Overflow（2026年7-9月）」公開をまとめて掲載（先週の週報で扱った週次分と同内容のため、詳細は先週分および原文を参照）。https://www.jpcert.or.jp/wr/2026/wr261202.html

## ✅ 今週の対応の優先度（所見）

1. **Exchange Server・Azure APIM の利用有無を確認:** 期限が近い/経過済み。ベンダー公式の緩和策・修正に従う。
2. **PingIDM の利用有無を確認:** 2件同時に対応。管理画面・APIの到達範囲も見直す。
3. **Acronis Backup（cPanel/Plesk用）の確認:** 該当プラグインが入っていないか、バックアップ管理機能が外部から到達可能でないかを確認。

## 出典

- CISA KEV JSON: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
- CISA アドバイザリ RSS: https://www.cisa.gov/ （公式RSSフィード）
- JPCERT/CC RSS: https://www.jpcert.or.jp/rss/jpcert.rdf
- NVD API: https://services.nvd.nist.gov/rest/json/cves/2.0

取得できなかった情報源: なし（全フィード取得成功。NVDは5件すべて取得）

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
