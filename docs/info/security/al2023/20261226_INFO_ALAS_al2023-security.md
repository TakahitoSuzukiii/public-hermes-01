# AL2023 セキュリティアドバイザリ週次レポート（2026-12-26）

作成日: 2026-12-26 / STATUS: INFO / TOPIC: ALAS / 対象: Critical+Important

> ALAS（Amazon Linux Security Advisory、Amazon Linux セキュリティ勧告）は、AWS が提供する Amazon Linux 2023（AL2023）向けのセキュリティ情報です。本レポートは AWS 公式 ALAS RSS フィードを情報収集目的で監視した結果をまとめたものです。

## 今週の新規アドバイザリ件数（重大度別）

| 重大度 | 件数 |
|---|---|
| Critical | 0 |
| Important | 1 |
| Medium | 3 |
| Low | 1 |

対象期間: 2026-12-19 〜 2026-12-26（reportable は1件のため切り詰めなし）

---

## 注目アドバイザリ

### 1. [ALAS2023-2026-3667](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3667.html) — Important

- **重大度:** Important（重要）
- **対象パッケージ:** php8.3（Web 向けスクリプト言語 PHP 8.3）
- **関連 CVE（共通脆弱性識別子）:** CVE-2024-8928, CVE-2024-8925
- **概要:** リクエストが途中で中断されたとき、PHP が作る一時ファイル（アップロードされたファイルやリクエスト本文の退避先）が削除されずに残ります。CGI・FPM・LiteSpeed の各 SAPI（PHP の動作形態）で、メモリ上限超過などでリクエスト開始に失敗すると後始末が飛ばされるためです。認証不要の遠隔攻撃者が同様のリクエストを繰り返すと、ディスク容量や inode（ファイル管理枠）を使い切らせる（DoS＝サービス拒否）恐れがあります。`file_uploads` は既定で有効です。なお CVE-2024-8928 は従来 CVE-2024-8925 の重複として追跡されていましたが、今回 GHSA-626f-5vcj-8h2p に合わせて更新されています。CVE-2024-8925 は、multipart フォームデータの解析誤りにより正当なデータが処理されなくなる問題です。
- **対処方法:** ALAS 公式記載のコマンドは `dnf update --advisory ALAS2023-2026-3667 --releasever 2023.12.20261219`（管理者権限が必要）。一般的には `sudo dnf check-release-update` で新リリースの有無も確認できます。本タスクは情報収集のみのため `sudo` を要するコマンドは実行していません。適用は管理者権限を持つ方が実施してください。
- **出典:** https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3667.html

---

## 🎯 CVSS・OWASPスコア

> 📌 **読み方の注意:** 上の「Important」は **Amazon Linux 独自の重大度ラベル** で、CVSS（Common Vulnerability Scoring System、共通脆弱性評価システム＝深刻度を0.0〜10.0で表す国際基準）とは **別物** です。値は NVD（米国国立標準技術研究所の脆弱性DB）の API から取得しました。「Secondary」は発行元（CNA＝CVE採番機関）の採点、「Primary」は NVD 自身の採点です。

### ① CVSS

| CVE | 概要 | スコア | 深刻度 | 出所 | ベクタ |
|---|---|---|---|---|---|
| CVE-2024-8928 | 中断リクエストの一時ファイル残存によるディスク枯渇 | **8.7**（v4.0・公式） | HIGH | Secondary（CNA: security@php.net） | `AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N` |
| CVE-2024-8928 | 同上 | **7.5**（v3.1・**推定**） | HIGH | 推定（NVDにv3.1の公式値なし。ベクタから算出） | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2024-8925 | multipart 解析誤りで正当なデータが処理されない | **5.3**（v3.1・公式） | MEDIUM | **Primary（NVD）** | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:L/A:N` |
| CVE-2024-8925 | 同上 | 3.1（v3.1・公式） | LOW | Secondary（CNA: security@php.net） | `AV:N/AC:H/PR:L/UI:N/S:U/C:N/I:L/A:N` |

- **v3.1 と v4.0 は採点方式が違い、数値は比較できません。**
- CVE-2024-8928 の v4.0 値はベクタに環境指標等（`E:X` 等＝未評価）を含みますが、基本値としては上記のとおりです。

### ② OWASP Risk Rating（**推定**）

OWASP Risk Rating Methodology は「起きやすさ（尤度）」と「被害の大きさ（影響度）」を0〜9で評価する手法です。公式値は存在せず、公開情報からの**推定**です。業務影響は環境依存のため採点せず、技術面のみです。

| CVE | 尤度 | 影響度（技術） | 総合（推定） | 根拠 |
|---|---|---|---|---|
| CVE-2024-8928 | 6.12 HIGH | 3.5 MEDIUM | **High** | 認証不要・遠隔・繰り返し送信で成立（skill5/motive4/opportunity7/size9/discovery7/exploit5/awareness4/detection8）。影響は可用性が中心（機密1/完全性1/可用性5/追跡7） |
| CVE-2024-8925 | 5.62 MEDIUM | 3.0 MEDIUM | **Medium** | 攻撃者が送信データの一部を制御できる前提で、整合性への限定的影響（機密1/完全性3/可用性1/追跡7、discovery3） |

### ③ OWASP Top 10:2025 との対応

| CVE | CWE | OWASP Top 10:2025 |
|---|---|---|
| CVE-2024-8928 | 今回の取得ではCWE情報を**未取得**（NVD応答に値が確認できず） | 未確認（CWE未取得のため当てはめない） |
| CVE-2024-8925 | 同上 **未取得** | 未確認 |

> 取得失敗分に数値・分類を創作していません。

### 今週の優先度（所見）

1. php8.3 を実際に Web 公開で使っている環境では、CVE-2024-8928（認証不要のディスク枯渇 DoS）への対処を優先してください。PHP を使っていない環境（本環境のWSL/Ubuntuを含む）では影響しません。
2. CVE-2024-8925 は NVD 採点 5.3 で緊急度は低めです。
3. 悪用の確認（実際の攻撃事例）は今回の取得範囲では確認できていません。

> 📚 出典: NVD API（https://nvd.nist.gov/）、ALAS2023-2026-3667、OWASP Risk Rating Methodology（https://owasp.org/www-community/OWASP_Risk_Rating_Methodology）、OWASP Top 10:2025（https://owasp.org/Top10/2025/）

---

## その他

- Medium: 3件 / Low: 1件（件数のみ記録）

---

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
