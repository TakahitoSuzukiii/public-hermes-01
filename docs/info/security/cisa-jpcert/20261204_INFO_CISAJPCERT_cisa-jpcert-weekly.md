作成日: 2026-12-04 / STATUS: INFO / TOPIC: CISAJPCERT / 対象期間: 2026-11-27〜2026-12-04

# CISA・JPCERT/CC 週報（2026-12-04）

## 📌 今週の要点

- **CISA KEV**（Known Exploited Vulnerabilities＝悪用が確認された脆弱性）の新規追加は **6件**（カタログ総数 1,811件）。先週の13件から減少。
- **ランサムウェア悪用が確認されたもの: 0件**（全6件が「Unknown＝不明」）。
- 注意すべき案件: **GeoServer**（地図情報サーバ。2件が追加され、他の脆弱性と連鎖すると認証なしでコード実行）、**Drupal Core**（インストーラ経由のサイト乗っ取り。2週連続でDrupal関連がKEV入り）、**Rejetto HFS**（管理者セッション偽造→コード実行）。
- JPCERT/CC の注意喚起（at始まり）は **1件**: **Movable Type の OSコマンドインジェクション（CVE-2026-125615）**。国内で利用の多いCMSのため要確認。
- KEV 6件のうち **4件は対処期限が既に経過**（米国連邦機関向け期限）。

## 🔥 CISA KEV（悪用が確認された脆弱性）

新規追加: **6件**（2026-11-27〜12-03 追加）

| CVE | ベンダー | 製品 | 追加日 | 対処期限 | ランサムウェア悪用 | 概要（要約） |
|---|---|---|---|---|---|---|
| [CVE-2026-87887](https://nvd.nist.gov/vuln/detail/CVE-2026-87887) | Acronis | Acronis Backup（cPanel & WHM / Plesk 用プラグイン） | 12-03 | 12-17 | Unknown | 認可（権限確認）の誤りにより、機密情報が漏れる |
| [CVE-2026-125160](https://nvd.nist.gov/vuln/detail/CVE-2026-125160) | TYPO3 | TYPO3 CMS | 11-30 | 12-14 | Unknown | エラーメッセージから、アップロード保存先のパスや公開URLが推測でき、条件次第でXSS（スクリプト注入）につながる |
| [CVE-2026-61500](https://nvd.nist.gov/vuln/detail/CVE-2026-61500) | Rejetto | HTTP File Server (HFS) | 11-30 | 12-03 | Unknown | 弱い乱数生成により、認証なしでセッション署名鍵を割り出して管理者Cookieを偽造し、任意コード実行に至る |
| [CVE-2026-120705](https://nvd.nist.gov/vuln/detail/CVE-2026-120705) | OSGeo | GeoServer | 11-27 | 11-30 | Unknown | WFS 2.0の問い合わせにXML注入があり、サーバ上のファイル読み取りや外部URL取得が可能。他4件のCVEと連鎖して認証なしコード実行 |
| [CVE-2026-129243](https://nvd.nist.gov/vuln/detail/CVE-2026-129243) | OSGeo | GeoServer | 11-27 | 11-30 | Unknown | サービス名の細工で権限チェックを回避できる認可不備。上記と連鎖して利用される |
| [CVE-2026-136716](https://nvd.nist.gov/vuln/detail/CVE-2026-136716) | Drupal | Core | 11-27 | 11-30 | Unknown | 未完了などの特殊なインストール状態でインストーラが露出していると、認証なしでサイトを乗っ取れる |

> ※対処期限（dueDate）は **米国連邦機関向けの期限** だが、一般の組織でも優先度の目安になる。

## 🎯 CVSS・OWASPスコア

> 📌 KEVやJPCERTの見出し・重大度ラベルは **CVSSではなく別物** です。CVSS（Common Vulnerability Scoring System＝共通脆弱性評価システム、0.0〜10.0）は NVD（米国の脆弱性DB）の値。出所の *Primary* は NVD自身の採点、*Secondary* は発行元(CNA＝CVE採番機関)の採点です。v3.1/v3.0/v4.0は数値が比較できません。

採点対象: KEV新規6件＋JPCERT注意喚起のCVE 1件＝7件（上限20件以内）。CISAのICSアドバイザリのCVE（7件）は優先度の都合で今回は未採点。

### ① CVSS（NVD取得値）

| CVE | 概要 | スコア | 深刻度 | 版 / 出所 | ベクタ |
|---|---|---|---|---|---|
| CVE-2026-87887 | Acronis Backup 情報漏えい | **7.5** | HIGH | v3.0 / Secondary（Acronis）※v3.1なし | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| CVE-2026-125160 | TYPO3 情報漏えい | **5.3** | MEDIUM | v3.1 / Primary（NVD）。v4.0は6.3 MEDIUM（Secondary） | `AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N` |
| CVE-2026-61500 | Rejetto HFS 弱い乱数→RCE | **9.8** | CRITICAL | v3.1 / Secondary（VulnCheck）。v4.0は9.3 | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-120705 | GeoServer XML注入 | **8.6** | HIGH | v3.1 / Secondary（GitHub） | `AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:N` |
| CVE-2026-129243 | GeoServer 認可不備 | **8.6** | HIGH | v3.1 / Primary（NVD）。v4.0は8.8（Secondary） | `AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:H/A:L` |
| CVE-2026-136716 | Drupal Core インストーラ乗っ取り | **9.8** | CRITICAL | v3.1 / Secondary（CISA ADP） | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-125615 | Movable Type OSコマンドインジェクション（JPCERT注意喚起） | **9.8** | CRITICAL | v3.0 / Secondary（JPCERT/CC）。v4.0は9.3。v3.1なし | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |

### ② OWASP Risk Rating（推定）

「起きやすさ（尤度）×被害の大きさ（影響度）」を0〜9で評価（LOW<3 / MEDIUM 3〜<6 / HIGH 6〜9）。**公式値ではなく技術面のみの推定**（業務影響は未採点）。KEVは悪用実績があるため動機(motive)を高めに置いた（`scripts/owasp_rr.py` で算出）。

| CVE | 尤度 | 影響度 | 総合（推定） | 根拠 |
|---|---|---|---|---|
| CVE-2026-61500 / 136716 | 7.0 HIGH | 8.5 HIGH | **Critical** | 認証不要・遠隔・悪用実績あり。機密性/完全性/可用性とも高い（機密9/完全9/可用9/追跡7） |
| CVE-2026-129243 | 7.0 HIGH | 6.0 HIGH | **Critical** | 認証回避で、連鎖によりRCEの入口となる（機密7/完全5/可用5/追跡7） |
| CVE-2026-120705 | 7.0 HIGH | 5.0 MEDIUM | **High** | 単体ではファイル読取・SSRF中心（機密9/完全3/可用1/追跡7）。連鎖時は上昇 |
| CVE-2026-87887 | 7.0 HIGH | 4.5 MEDIUM | **High** | 情報漏えい中心（機密9/完全1/可用1/追跡7） |
| CVE-2026-125160 | 7.0 HIGH | 3.75 MEDIUM | **High** | 漏れる情報が限定的（機密6/完全1/可用1/追跡7） |
| CVE-2026-125615 | 6.38 HIGH | 8.5 HIGH | **Critical** | OSコマンド実行で影響大。KEV未掲載のため動機をやや低め（4）に設定 |

### ③ OWASP Top 10:2025 対応

Top 10はWebアプリ向け分類。以下は **推定**で、公式ページのMapped CWEsとの厳密な照合までは行っていない目安です。

| CVE | CWE | カテゴリ（推定） |
|---|---|---|
| 87887 / 129243 | CWE-863（不正な認可） | A01 Broken Access Control |
| 125160 | CWE-209（エラーメッセージ経由の情報露出） | A10 Mishandling of Exceptional Conditions（推定） |
| 61500 | CWE-338（暗号的に弱い乱数） | A04 Cryptographic Failures |
| 120705 | CWE-91（XML注入）/ CWE-611（XXE）/ CWE-918（SSRF） | A05 Injection（CWE-91）/ A02 Security Misconfiguration（CWE-611、推定）/ A01（CWE-918） |
| 136716 | CWE-754（例外的状況の確認不足） | A10 Mishandling of Exceptional Conditions |
| 125615 | CWE-78（OSコマンドインジェクション） | A05 Injection |

### ④ 今週の優先度の所見

- **GeoServer** は個々のスコアは8.6だが、複数CVEの連鎖で「認証なしコード実行」になる点が本質。CVSSの数値より連鎖で見るべき案件。
- **Drupal Core**（CVSS 9.8）は先週のDrupal（CVE-2026-132165）に続くインストーラ関連。公開サイトでインストーラ画面が到達可能でないかの確認が有効。
- **Movable Type**（CVSS 9.8, JPCERT注意喚起）はKEV未掲載だが、国内利用が多く先手の更新確認が望ましい。
- CVSS（理論上の深刻さ）とKEV（実際の悪用）は別軸。Acronis（7.5）やTYPO3（5.3）も悪用実績ありのため軽視しない。

## 🛰 CISAアドバイザリ

合計8件 / 内訳: Alert 4件、Advisory 1件、ICS Medical 2件、ICS（Industrial Control Systems＝産業制御システム）1件。

- **Alert（4件）:** KEV追加の告知3件（11-27に3件、11-30に2件、12-03に1件。内容は上記KEV表と同一）。ほか「Defending Against Malicious Use of Agentic Offensive Frameworks」（11-30）— AIエージェント型の攻撃ツールの悪用への備えに関する注意喚起。https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks
- **Advisory（1件）:** Defense Critical Infrastructure Community Coordination Guide（12-02）— 防衛関連の重要インフラ関係者向け連携ガイド。
- **ICS Medical（2件）:** Nextgen Healthcare Mirth Connect（ICSMA-26-335-01）、OFFIS DCMTK（ICSMA-26-335-02）。医療系ソフト/DICOM（医用画像規格）ツールキット。
- **ICS（1件）:** WAGO OS Linux（ICSA-26-335-01）。

## 🇯🇵 JPCERT/CC 注意喚起

- **注意喚起（at260036、新規・2026-12-01公開）:** Movable Type の OSコマンドインジェクション（CVE-2026-125615）。細工した入力でサーバ上の任意コマンドが実行され得る。修正版への更新確認を促す内容。https://www.jpcert.or.jp/at/2026/at260036.html
- **Weekly Report（wr261202、15項目、12-02）:** GeoServer、Drupal core、Jenkinsプラグイン、Mozilla、Apache Tomcat、OpenSSL、VMware、ASUS、Adobe、Hex.pm、Ghostscript、Elastic、Google Chrome、HPE の脆弱性情報と、「TSUBAMEレポート Overflow（2026年7-9月）」公開をまとめて掲載。https://www.jpcert.or.jp/wr/2026/wr261202.html

## ✅ 今週の対応の優先度（所見）

1. **Movable Type・Drupal・GeoServer・TYPO3 の利用有無を確認:** 公開Webに置いているCMS/地図サーバは最優先。ベンダーの修正版情報に従い更新。
2. **Rejetto HFS・Acronis Backup の確認:** ファイル共有・バックアップ系の管理機能がインターネットから到達できないか確認（到達可能なら制限）。
3. **Weekly Reportの利用製品照合:** Chrome、OpenSSL、Tomcat、Jenkins、VMware など広く使われる製品の更新状況を確認。

## 出典

- CISA KEV JSON: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
- CISA アドバイザリ RSS: https://www.cisa.gov/ （公式RSSフィード）
- JPCERT/CC RSS: https://www.jpcert.or.jp/rss/jpcert.rdf
- NVD API: https://services.nvd.nist.gov/rest/json/cves/2.0

取得できなかった情報源: なし（全フィード取得成功。NVDは7件すべて取得）

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
