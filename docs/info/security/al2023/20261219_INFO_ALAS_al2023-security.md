# AL2023 セキュリティアドバイザリ週次レポート（2026-12-19）

作成日: 2026-12-19 / STATUS: INFO / TOPIC: ALAS / 対象: Critical+Important

> ALAS（Amazon Linux Security Advisory、Amazon Linux セキュリティ勧告）は、AWS が提供する Amazon Linux 2023（AL2023）向けのセキュリティ情報です。本レポートは AWS 公式 ALAS RSS フィードを情報収集目的で監視した結果をまとめたものです（実運用環境ではなく参考情報）。

## 今週の新規アドバイザリ件数（重大度別）

| 重大度 | 件数 |
|---|---|
| Critical | 5 |
| Important | 31 |
| Medium | 12 |
| Low | 0 |

対象期間: 2026-12-12 〜 2026-12-19

> ⚠️ reportable（Critical+Important）は36件ですが、詳細取得の上限は30件のため、先頭30件のみ掲載しています（`reportableTruncated=true`）。残り6件は個別の詳細を取得できていません。

---

## 注目アドバイザリ（重大度順）

### Critical（5件）: PHP 8.2〜8.6

PHP（Webサイト向けのサーバ側スクリプト言語）の複数バージョンに対する同種のアドバイザリです。CVE（共通脆弱性識別子）は13〜15件を含みます。
代表的な内容: 中断されたリクエストが残す一時ファイルが蓄積し、認証なしの遠隔攻撃者がディスクやinode（ファイル管理領域）を使い果たせる問題など。

- [ALAS2023-2026-3643](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3643.html) — php8.2 / CVE 13件
- [ALAS2023-2026-3644](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3644.html) — php8.3 / CVE 15件
- [ALAS2023-2026-3645](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3645.html) — php8.4 / CVE 15件
- [ALAS2023-2026-3646](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3646.html) — php8.5 / CVE 15件
- [ALAS2023-2026-3647](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3647.html) — php8.6 / CVE 15件

- **対処方法:** `sudo dnf check-release-update` で更新有無を確認し、`sudo dnf update <パッケージ名>` で適用します。`sudo`（管理者権限）が必要なため、本タスクでは実行していません。

### Important（31件中、詳細取得分25件）

| ALAS | パッケージ | CVE数 |
|---|---|---|
| [3619](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3619.html) | mod_auth_openidc | 0 |
| [3632](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3632.html) | network-flow-monitor-agent | 1 |
| [3635](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3635.html) | python-pymongo | 1 |
| [3636](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3636.html) | python-docutils | 1 |
| [3637](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3637.html) | python-jwcrypto | 1 |
| [3641](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3641.html) | aws-nitro-tpm-tools | 1 |
| [3642](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3642.html) | rubygem-mustache | 1 |
| [3648](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3648.html) | perl-Cpanel-JSON-XS | 10 |
| [3649](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3649.html) | dotnet11.0 | 15 |
| [3650](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3650.html) | cloud-init | 1 |
| [3651](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3651.html) | aws-nitro-enclaves-cli | 2 |
| [3652](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3652.html) | dotnet10.0 | 15 |
| [3653](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3653.html) | ecs-init | 5 |
| [3654](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3654.html) | postgresql-odbc | 9 |
| [3655](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3655.html) | freerdp | 2 |
| [3656](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3656.html) | tomcat11 | 2 |
| [3658](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3658.html) | kernel | 1 |
| [3659](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3659.html) | criu | 1 |
| [3660](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3660.html) | kernel6.12 | 1 |
| [3661](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3661.html) | kernel6.18 | 1 |
| [3662](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3662.html) | tomcat9 | 3 |
| [3663](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3663.html) | tomcat10 | 3 |
| [3664](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3664.html) | buildah | 1 |
| [3665](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3665.html) | skopeo | 1 |
| [3666](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3666.html) | nodejs26 | 1 |

- 各ALASの概要はリンク先（ALAS公式）を参照してください。
- **対処方法:** 上記パッケージを `sudo dnf update <パッケージ名>` で更新（カーネルは更新後に再起動が必要）。実行には `sudo` が必要なため本タスクでは行っていません。
- **出典:** 各行のリンク（https://alas.aws.amazon.com/AL2023/）

---

## 🎯 CVSS・OWASPスコア

> 📌 **読み方の注意:** 上の「Critical / Important」は **Amazon Linux 独自の重大度ラベル** で、CVSS（Common Vulnerability Scoring System、共通脆弱性評価システム＝0.0〜10.0の国際基準）とは **別物** です。CVSSは NVD（米国国立標準技術研究所の脆弱性DB）から取得した **v3.1（一部v3.0）の公式値** を載せました。「出所」が *Secondary* のものは **発行元(CNA)が付けた値** で、NVD自身の採点(Primary)ではありません。v3.1に採点が無くv4.0のみのCVEは参考としてv4.0を併記しますが、**v3.1とv4.0は数値を比べられません**。取得できなかったものは「未取得」と書き、数値は創作していません。

### ① CVSS（NVD公式値・スコアが高い順）

対象CVEは重複を除き73件です。同一スコア・同一ベクタのCVEは1行にまとめています（各CVEにその値が適用されます）。完全なCVE単位の表（ベクタ全文付き）はローカル記事に保存しています。

| CVE | CVSS | 深刻度 | 出所 | ベクタ/備考 |
|---|---|---|---|---|
| CVE-2026-130001（rubygem-mustache） | **9.8** (v3.1) | CRITICAL | Secondary（CNA） | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-135902, 133325（Tomcat） | **9.8** (v3.1) | CRITICAL | Secondary（CNA） | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-143945（nodejs26） | **9.8** (v3.0) | CRITICAL | Secondary（CNA） | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-151070 | v3.1未掲載 / 参考 v4.0: **9.3** | CRITICAL | Secondary（PHP CNA）※v4.0 | SQLi系・認証不要 |
| CVE-2026-128988, 150691, 150630, 151113 | v3.1未掲載 / 参考 v4.0: **9.2** | CRITICAL | Secondary（PHP CNA）※v4.0 | ネットワーク経由 |
| CVE-2026-118580（Tomcat） | **9.1** (v3.1) | CRITICAL | Secondary（CNA） | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| CVE-2024-8928, 2026-150185, 116591 | v3.1未掲載 / 参考 v4.0: **8.7** | HIGH | Secondary（PHP/GitHub CNA）※v4.0 | 可用性のみ |
| CVE-2026-122155（cloud-init） | v3.1未掲載 / 参考 v4.0: **8.5** | HIGH | Secondary（Ubuntu CNA）※v4.0 | ローカル |
| CVE-2026-150739 | v3.1未掲載 / 参考 v4.0: **8.2** | HIGH | Secondary（PHP CNA）※v4.0 | 可用性のみ |
| CVE-2026-135898（pymongo） | **8.2** (v3.1) | HIGH | Secondary（MongoDB CNA） | `AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:H` |
| CVE-2026-149018, 149019, 136507, 136502, 136500（postgresql-odbc） | **8.1** (v3.1) | HIGH | Secondary（CNA） | `AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-119614（criu） | **7.9** (v3.1) | HIGH | Secondary（Red Hat CNA） | `AV:L/AC:L/PR:L/UI:R/S:C/C:H/I:H/A:N` |
| CVE-2026-145930（kernel kTLS） | **7.8** (v3.1) | HIGH | Secondary（CNA） | `AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-144965（docutils） | **7.5** (v3.1) | HIGH | Secondary（VulnCheck CNA） | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| CVE-2026-128145, 133285, 133289, 133298, 136568, 136570, 136572（.NET）, 123570, 123608（hickory-proto） | **7.5** (v3.1) | HIGH | Secondary（Microsoft/VulnCheck CNA） | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-133290, 136506 | **7.5** (v3.1) | HIGH | Secondary（CNA） | `AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-136567 | **7.5** (v3.1) | HIGH | Secondary（Microsoft CNA） | `AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| CVE-2026-133284 | **7.4** (v3.1) | HIGH | Secondary（Microsoft CNA） | `AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| CVE-2026-149020, 136501 | **7.1** (v3.1) | HIGH | Secondary（CNA） | `AV:N/AC:H/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| CVE-2026-151055, 151056, 151083 | v3.1未掲載 / 参考 v4.0: **6.9** | MEDIUM | Secondary（PHP CNA）※v4.0 | 影響小 |
| CVE-2026-146594（freerdp） | **6.8** (v3.1) | MEDIUM | **Primary（NVD採点）** | `AV:N/AC:H/PR:N/UI:R/S:U/C:N/I:H/A:H` |
| CVE-2026-134056 | **6.5** (v3.1) | MEDIUM | Secondary（CNA） | `AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L/A:H` |
| CVE-2026-136581, 136514 | **6.5** (v3.1) | MEDIUM | Secondary（CNA） | `AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-150690, 150728 | v3.1未掲載 / 参考 v4.0: **6.3** | MEDIUM | Secondary（PHP CNA）※v4.0 | AT:P |
| CVE-2026-133297, 133301, 97054 | **5.9** (v3.1) | MEDIUM | Secondary（CNA） | AC:H系 |
| CVE-2026-135844 | v3.1未掲載 / 参考 v4.0: **5.6** | MEDIUM | Secondary（Docker CNA）※v4.0 | ローカル |
| CVE-2026-61801 | **5.5** (v3.1) | MEDIUM | Secondary（GitHub CNA） | `AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-150387 | v3.1未掲載 / 参考 v4.0: **5.3** | MEDIUM | Secondary（PHP CNA）※v4.0 | XSS系 |
| CVE-2026-142105, 133291, 133299, 133302, 128086 | **5.3** (v3.1) | MEDIUM | Secondary（CNA） | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:L` |
| CVE-2026-111361（buildah/skopeo） | **3.9** (v3.1) | LOW | Secondary（Red Hat CNA） | `AV:N/AC:H/PR:H/UI:R/S:U/C:L/I:L/A:L` |
| CVE-2026-133296 | **3.7** (v3.1) | LOW | Secondary（Microsoft CNA） | `AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N/A:L` |
| CVE-2024-8925, 2026-146593 | **3.1** (v3.1) | LOW | Secondary（CNA） | AC:H |
| CVE-2026-130881, 130882, 131931, 131932, 131934, 131937, 134876, 134877, 134878, 134879（perl-Cpanel-JSON-XS） | 未取得（NVD未掲載） | - | - | - |

### ② OWASP Risk Rating（推定）

OWASP Risk Rating Methodology は「起きやすさ（尤度）× 被害の大きさ（影響度）」を0〜9で評価し、LOW(<3)・MEDIUM(3〜<6)・HIGH(6〜9)で総合判定する手法です。**公式値は存在せず、CVSSのベクタから機械的に見積もった『推定値』** です（スキル同梱の `owasp_rr.py` で計算）。業務影響は環境依存のため採点していません。

| CVE | 尤度 | 影響度 | 総合（推定） |
|---|---|---|---|
| CVE-2026-130001, 135902, 133325, 143945（CVSS 9.8群） | 6.5 HIGH | 6.5 HIGH | **Critical** |
| CVE-2026-151070, 118580 | 6.5 HIGH | 5.5 MEDIUM | **High** |
| CVE-2026-128988, 150691, 150630, 151113, 149018, 149019, 136507, 136502, 136500 | 5.38 MEDIUM | 6.5 HIGH | **High** |
| CVE-2026-135898 | 6.5 HIGH | 3.75 MEDIUM | **High** |
| CVE-2026-144965 | 6.5 HIGH | 4.0 MEDIUM | **High** |
| CVE-2026-145930, 122155 | 5.25 MEDIUM | 6.5 HIGH | **High** |
| CVE-2024-8928, 2026-150185, 116591, 128145, 133285, 133289, 133298, 136568, 136570, 136572, 123570, 123608 | 6.12 HIGH | 3.5 MEDIUM | **High** |
| CVE-2026-133290, 136506, 149020, 136501 | 4.75 MEDIUM | 6.5 HIGH | **High** |
| CVE-2026-136567 | 5.12 MEDIUM | 6.5 HIGH | **High** |
| CVE-2026-150387 | 6.5 HIGH | 3.25 MEDIUM | **High** |
| CVE-2026-119614 | 5.25 MEDIUM | 5.5 MEDIUM | **Medium** |
| CVE-2026-133284 | 5.38 MEDIUM | 5.5 MEDIUM | **Medium** |
| CVE-2026-150739, 97054 | 5.0 MEDIUM | 3.5 MEDIUM | **Medium** |
| CVE-2026-151055, 151056, 150690, 142105, 133291, 133299, 133302, 128086 | 6.12 HIGH | 2.5 LOW | **Medium** |
| CVE-2026-151083, 150728 | 6.5 HIGH | 2.75 LOW | **Medium** |
| CVE-2026-146594 | 5.12 MEDIUM | 5.0 MEDIUM | **Medium** |
| CVE-2026-134056, 133297 | 5.38 MEDIUM | 4.0 MEDIUM | **Medium** |
| CVE-2026-133301 | 5.12 MEDIUM | 4.25 MEDIUM | **Medium** |
| CVE-2026-136581, 136514 | 5.5 MEDIUM | 3.5 MEDIUM | **Medium** |
| CVE-2026-135844, 61801 | 4.88 MEDIUM | 3.5 MEDIUM | **Medium** |
| CVE-2026-111361 | 4.12 MEDIUM | 3.25 MEDIUM | **Medium** |
| CVE-2024-8925 | 4.75 MEDIUM | 3.0 MEDIUM | **Medium** |
| CVE-2026-133296, 146593 | 5.0〜5.12 MEDIUM | 2.5〜2.75 LOW | **Low** |
| perl-Cpanel-JSON-XS 10件 | 未算出（CVSS情報なし） | - | - |

### ③ OWASP Top 10:2025 との対応

NVDのCWE（弱点の種類の識別子）を、OWASP公式の各カテゴリページ（https://owasp.org/Top10/2025/）のMapped CWEsと機械的に照合しました。Top 10はWebアプリ向けの分類のため、対応表に該当CWEが無いものは「対象外」としています。

| CVE | CWE | OWASP Top 10:2025 |
|---|---|---|
| CVE-2026-135902 | CWE-303 | A07 Authentication Failures |
| CVE-2026-133325 | CWE-322 | A04 Cryptographic Failures |
| CVE-2026-151070 | CWE-89, 116 | A05 Injection |
| CVE-2026-128988 | CWE-78 | A05 Injection |
| CVE-2026-150387 | CWE-79 | A05 Injection |
| CVE-2026-149018, 136500 | CWE-89, 173 | A05 Injection |
| CVE-2026-149019 | CWE-89, 170, 787 | A05 Injection |
| CVE-2026-136502, 136506 | CWE-89, 706 | A05 Injection |
| CVE-2026-136507 | CWE-74, 121, 197 | A05 Injection |
| CVE-2026-119614 | CWE-74 | A05 Injection |
| CVE-2026-150630, 136514 | CWE-416/125/476/787 等 | A10 Mishandling of Exceptional Conditions |
| CVE-2026-122155 | CWE-184, 522 | A06 Insecure Design |
| CVE-2026-144965, 136567 | CWE-73 | A06 Insecure Design |
| CVE-2026-150690 | CWE-362, 843 | A06 Insecure Design |
| CVE-2026-133297, 97054 | CWE-362 | A06 Insecure Design |
| CVE-2026-133301 | CWE-693 | A06 Insecure Design |
| CVE-2024-8925 | CWE-444 | A06 Insecure Design |
| CVE-2026-133290, 133284 | CWE-290 / CWE-299 | A07 Authentication Failures |
| CVE-2026-149020 | CWE-427, 706 | A08 Software or Data Integrity Failures |
| CVE-2026-150728 | CWE-23, 204 | A01 Broken Access Control |
| 上記以外のCVE（CWE-913/416/400/407/770/125/787/130/122/674/354/833/190/459/835/156/178 等） | - | 対象外（対応表に該当CWEなし） |
| perl-Cpanel-JSON-XS 10件 | 不明（NVD未掲載） | 未判定 |

### 今週の優先度（所見）

1. **最優先: Apache Tomcat（tomcat9/10/11、ALAS-3656/3662/3663）** — CVE-2026-135902 は 9.8、CVE-2026-133325 は 9.8、CVE-2026-118580 は 9.1（いずれも Secondary=CNA採点、認証不要で遠隔から悪用可と評価）。外部公開している場合は優先して更新してください。
2. **nodejs26（ALAS-3666）** CVE-2026-143945: V8のJSONパーサのuse-after-free（解放済みメモリの再利用）で 9.8（Secondary）。**rubygem-mustache（ALAS-3642）** CVE-2026-130001 も 9.8（Secondary）。
3. **PHP 8.2〜8.6（Critical 5件）** — CVSS v4.0で 9.2〜9.3 のCVEを含みます（CVE-2026-151070 SQLインジェクション関連 9.3 など。※v4.0は参考値）。
4. **postgresql-odbc（ALAS-3654）** — SQLインジェクション系で 8.1（Secondary）が複数。
5. **kernel / kernel6.12 / kernel6.18（ALAS-3658/3660/3661）** — CVE-2026-145930（kTLS）7.8。ローカル権限が前提のため、リモート直撃型より優先度は下がります（要再起動）。
6. 注意: スコアの大半は Secondary（発行元採点）であり、NVD自身の採点（Primary）は CVE-2026-146594 のみです。実際の悪用状況は今回の取得範囲では確認していません。

> 📚 出典: NVD API（https://nvd.nist.gov/）、ALAS（https://alas.aws.amazon.com/AL2023/）、OWASP Risk Rating Methodology（https://owasp.org/www-community/OWASP_Risk_Rating_Methodology）、OWASP Top 10:2025（https://owasp.org/Top10/2025/）

---

## その他

- Medium: 12件 / Low: 0件（件数のみ記録、詳細は割愛）
- 一覧の切り詰め（truncated）: あり。reportable 36件のうち詳細取得は30件までです。

---

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
