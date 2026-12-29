作成日: 2026-12-30 / STATUS: INFO / TOPIC: CISAJPCERT / 対象期間: 2026-12-23〜2026-12-30

# CISA・JPCERT/CC 週報（2026-12-23〜2026-12-30）

## 📌 今週の要点

- **KEV（Known Exploited Vulnerabilities＝悪用が確認された脆弱性）の新規は11件**。ランサムウェア悪用が「既知」のものは0件（全件 Unknown＝不明）です。
- 国内で特に注意したいのは **Movable Type**（Webサイト管理システム）。KEVに3件追加され、JPCERT/CCの注意喚起も12/24に更新されました。
- **SonicWall SMA1000**（リモートアクセス装置）の認証回避は、対処期限が**2026-12-31**と目前です。
- JPCERT/CCの注意喚起（idがat始まり）は1件（Movable Type、更新）です。

## 🔥 CISA KEV（悪用が確認された脆弱性）

新規 **11件**（カタログ総数 1874件）。

> 📝 対処期限（dueDate）は**米国連邦機関向けの期限**ですが、一般の組織でも優先度の目安になります。

| CVE | ベンダー | 製品 | 追加日 | 対処期限 | ランサム悪用 | 概要（要約） |
|---|---|---|---|---|---|---|
| [CVE-2026-161211](https://nvd.nist.gov/vuln/detail/CVE-2026-161211) | Validator | Nu.Validator | 2026-12-29 | 2027-01-01 | Unknown | HTML検査ツール(Nu Html Checker)のWebサービス版。悪意あるスキーマ指定で認証なしにコマンド実行され得る。26.12.22で修正 |
| [CVE-2026-52728](https://nvd.nist.gov/vuln/detail/CVE-2026-52728) | pluginsGLPI | GenericObject | 2026-12-29 | 2027-01-01 | Unknown | GLPI(IT資産管理)のプラグイン。型名を通じたPHPコード注入。別の認可の弱点と連鎖し認証なし実行に至った例あり。2.14.15で修正 |
| [CVE-2020-15175](https://nvd.nist.gov/vuln/detail/CVE-2020-15175) | GLPI Project / Teclib | GLPI | 2026-12-29 | 2027-01-01 | Unknown | GLPIの画像表示機能を悪用し保護ファイルを削除、ログやセッション情報を読まれ得る。9.5.2で修正 |
| [CVE-2026-149358](https://nvd.nist.gov/vuln/detail/CVE-2026-149358) | CAREL | boss Supervisors | 2026-12-29 | 2027-01-01 | Unknown | 冷凍・空調の監視装置。組み込みの特権アカウントの認証情報が推測可能で、管理者権限を取られ得る |
| [CVE-2026-152654](https://nvd.nist.gov/vuln/detail/CVE-2026-152654) | SonicWall | SMA1000 Appliances | 2026-12-28 | 2026-12-31 | Unknown | リモートアクセス装置の管理画面APIで認証を回避。設定の読み取り・変更、SSH到達時はOS乗っ取りの恐れ |
| [CVE-2026-139968](https://nvd.nist.gov/vuln/detail/CVE-2026-139968) | Six Apart | Movable Type | 2026-12-28 | 2026-12-31 | Unknown | CMSのコード注入。認証なしで任意のPerlコードを実行され得る |
| [CVE-2026-155261](https://nvd.nist.gov/vuln/detail/CVE-2026-155261) | Rocket Software | Rocket Terminal Emulator | 2026-12-28 | 2026-12-31 | Unknown | 端末エミュレータ(Web版)の認証欠如。装置を踏み台に内部ネットワークへ接続され得る。10.3.1.5で修正 |
| [CVE-2026-156442](https://nvd.nist.gov/vuln/detail/CVE-2026-156442) | Quantum | CatDV | 2026-12-23 | 2026-12-26 | Unknown | メディア資産管理ソフトのSQLインジェクション。認証済みの利用者が情報の読み取り・改ざん。10.8.1で修正 |
| [CVE-2026-156441](https://nvd.nist.gov/vuln/detail/CVE-2026-156441) | Quantum | CatDV | 2026-12-23 | 2026-12-26 | Unknown | 同ソフトで認証なしに管理者アカウントを作成され得る。10.8.1で修正 |
| [CVE-2026-125615](https://nvd.nist.gov/vuln/detail/CVE-2026-125615) | Six Apart | Movable Type | 2026-12-23 | 2026-12-26 | Unknown | CMSのmt-wizard.cgiで認証なしにOSコマンドを実行され得る(PowerCMSも影響) |
| [CVE-2026-144980](https://nvd.nist.gov/vuln/detail/CVE-2026-144980) | Six Apart | Movable Type | 2026-12-23 | 2026-12-26 | Unknown | CMSのData APIから認証なしで機微な情報を取得され得る |

## 🎯 CVSS・OWASPスコア

> 📌 **読み方の注意:** KEVやJPCERTの見出し・区分はCVSSではありません。CVSS（Common Vulnerability Scoring System＝共通脆弱性評価システム、0.0〜10.0）はNVD（米国の脆弱性データベース）API掲載の値です。*Primary* はNVD自身の採点、*Secondary* はCNA（CVE Numbering Authority＝CVE発行機関）や追加評価者（ADP）の採点です。CVSSの版（3.0/3.1/4.0）が違う数値は比較できません。「推定」は本記事で算出した値です。

採点対象はKEV新規11件とJPCERT/CC関連の追加6件の計17件です（未採点なし）。

### ① CVSS v3.x（高い順）

| CVE | 概要 | CVSS | 深刻度 | 出所 | ベクタ |
|---|---|---|---|---|---|
| CVE-2026-131524 | Cisco ASA/FTDのVPN用Webサーバー: ヒープあふれ | **10.0** (v3.1) | CRITICAL | Secondary(CNA: Cisco) | `AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| CVE-2026-161211 | HTML検査ツール(Nu Html Checker)のWebサービス版 | **9.8** (v3.1) | CRITICAL | Secondary(CNA: GitHub) | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-152654 | リモートアクセス装置の管理画面APIで認証を回避 | **9.8** (v3.1) | CRITICAL | Secondary(CISA-ADP) | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-142748 | .NET Framework: コード注入 | **9.8** (v3.1) | CRITICAL | Secondary(CNA: Microsoft) | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-139968 | CMSのコード注入 | **9.8** (v3.0) | CRITICAL | Secondary(CNA: JPCERT/CC) | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-125615 | CMSのmt-wizard.cgiで認証なしにOSコマンドを実行され得る(PowerCMSも影響) | **9.8** (v3.0) | CRITICAL | Secondary(CNA: JPCERT/CC) | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-143945 | Node.js同梱のJavaScriptエンジン(V8): JSON.parse()のメモリ破損 | **9.8** (v3.0) | CRITICAL | Secondary(CNA) | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-149358 | 冷凍・空調の監視装置 | **9.8** (v3.1) | CRITICAL | **推定**(NVD未掲載) | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2020-15175 | GLPIの画像表示機能を悪用し保護ファイルを削除、ログやセッション情報を読まれ得る | **9.1** (v3.1) | CRITICAL | Primary(NVD) | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| CVE-2026-156441 | 同ソフトで認証なしに管理者アカウントを作成され得る | **9.1** (v3.1) | CRITICAL | Secondary(CNA: MITRE) | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| CVE-2026-156442 | メディア資産管理ソフトのSQLインジェクション | **8.1** (v3.1) | HIGH | Primary(NVD) | `AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| CVE-2026-144980 | CMSのData APIから認証なしで機微な情報を取得され得る | **7.5** (v3.0) | HIGH | Secondary(CNA: JPCERT/CC) | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| CVE-2026-154040 | Movable Type: SQLインジェクション | **7.3** (v3.0) | HIGH | Secondary(CNA: JPCERT/CC) | `AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:L/A:L` |
| CVE-2026-155261 | 端末エミュレータ(Web版)の認証欠如 | **7.2** (v3.1) | HIGH | Secondary(CNA) | `AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| CVE-2026-150519 | Movable Type: 出力処理の不備 | **5.3** (v3.0) | MEDIUM | Secondary(CNA: JPCERT/CC) | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:L/A:N` |

**v3.x の値がなく v4.0 のみのもの**（上の表とは比較できません）

| CVE | 概要 | CVSS v4.0 | 深刻度 | 出所 | ベクタ |
|---|---|---|---|---|---|
| CVE-2026-151113 | PHP(Apacheモジュール版): 解放済みメモリの使用 | **9.2** | CRITICAL | Secondary(CNA: PHP) | `AV:N/AC:H/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N` |
| CVE-2026-52728 | GLPI(IT資産管理)のプラグイン | **8.9** | HIGH | Secondary(CNA: GitHub) | `AV:N/AC:L/AT:P/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H` |

補足:
- CVE-2026-149358（CAREL）はNVDに未掲載のため、KEVの説明（Web管理画面に到達できる遠隔の攻撃者が、推測可能な認証情報で管理者権限を得る）からベクタを組み立てた**推定値**です。到達範囲などの条件次第で変わります。
- 併記値: CVE-2020-15175はCNA(Secondary) 7.4 (v3.1)もあります。CVE-2026-156442はCNA(Secondary) 7.7 (v3.1)もあります。
- v4.0のCNA値: CVE-2026-139968は9.3、-125615は9.3、-144980は8.7、-150519と-154040は6.9、-155261は6.9です。

### ② OWASP Risk Rating（推定）

尤度（起こりやすさ）×影響度を0〜9で評価する方式です。**技術面のみの推定**で、業務影響は採点していません。
尤度の要因順は「技能・動機・機会・集団の大きさ・発見しやすさ・悪用しやすさ・認知度・検知されにくさ」、影響の要因順は「機密性・完全性・可用性・追跡可能性」です。

| CVE | 尤度 | 影響度 | 総合(推定) | 根拠（尤度要因 / 影響要因） |
|---|---|---|---|---|
| CVE-2026-161211 | 7.25 HIGH | 7.5 HIGH | **Critical** | 認証不要の遠隔コマンド実行（5,9,7,9,7,9,9,3 / 7,7,7,9） |
| CVE-2026-52728 | 5.88 MEDIUM | 7.5 HIGH | **High** | 更新権限が前提(単体の場合)（5,9,4,5,7,5,9,3 / 7,7,7,9） |
| CVE-2020-15175 | 7.25 HIGH | 5.5 MEDIUM | **High** | 認証不要、機密性・完全性に影響（5,9,7,9,7,9,9,3 / 7,7,1,7） |
| CVE-2026-149358 | 7.25 HIGH | 7.5 HIGH | **Critical** | 推測可能な認証情報で管理者権限（5,9,7,9,7,9,9,3 / 7,7,7,9） |
| CVE-2026-152654 | 7.25 HIGH | 7.5 HIGH | **Critical** | 認証不要の認証回避（5,9,7,9,7,9,9,3 / 7,7,7,9） |
| CVE-2026-139968 | 7.25 HIGH | 7.5 HIGH | **Critical** | 認証不要のコード実行（5,9,7,9,7,9,9,3 / 7,7,7,9） |
| CVE-2026-155261 | 7.25 HIGH | 3.25 MEDIUM | **High** | 認証不要だが直接の影響は限定的（5,9,7,9,7,9,9,3 / 2,3,1,7） |
| CVE-2026-156442 | 5.88 MEDIUM | 5.5 MEDIUM | **Medium** | 認証が前提（5,9,4,5,7,5,9,3 / 7,7,1,7） |
| CVE-2026-156441 | 7.25 HIGH | 5.5 MEDIUM | **High** | 認証不要で管理者作成（5,9,7,9,7,9,9,3 / 7,7,1,7） |
| CVE-2026-125615 | 7.25 HIGH | 7.5 HIGH | **Critical** | 認証不要のコマンド実行（5,9,7,9,7,9,9,3 / 7,7,7,9） |
| CVE-2026-144980 | 7.25 HIGH | 4.0 MEDIUM | **High** | 認証不要の情報取得（5,9,7,9,7,9,9,3 / 7,1,1,7） |
| CVE-2026-150519 | 5.75 MEDIUM | 3.25 MEDIUM | **Medium** | 悪用確認の記載なし、改ざん限定（5,4,7,9,7,5,6,3 / 2,3,1,7） |
| CVE-2026-154040 | 5.75 MEDIUM | 5.75 MEDIUM | **Medium** | 悪用確認の記載なし、SQL実行（5,4,7,9,7,5,6,3 / 6,5,5,7） |
| CVE-2026-143945 | 5.75 MEDIUM | 7.5 HIGH | **High** | KEV未掲載、認証不要と評価された脆弱性（5,4,7,9,7,5,6,3 / 7,7,7,9） |
| CVE-2026-151113 | 5.12 MEDIUM | 7.5 HIGH | **High** | KEV未掲載、悪用条件がやや複雑（6,4,7,9,3,3,6,3 / 7,7,7,9） |
| CVE-2026-131524 | 7.25 HIGH | 7.5 HIGH | **Critical** | 認証不要、KEV掲載済み（5,9,7,9,7,9,9,3 / 7,7,7,9） |
| CVE-2026-142748 | 7.25 HIGH | 7.5 HIGH | **Critical** | 認証不要、悪用事例の公開あり（5,9,7,9,7,9,9,3 / 7,7,7,9） |

### ③ OWASP Top 10:2025 対応

CWE（Common Weakness Enumeration＝脆弱性の種類の共通番号）を、各カテゴリ公式ページの対応CWE一覧と照合しました。Top 10はWebアプリ向けの分類です。

| CVE | CWE | Top10:2025 |
|---|---|---|
| CVE-2026-161211 | CWE-73, CWE-94 | A06 安全でない設計 / A05 インジェクション |
| CVE-2026-52728 | CWE-78, CWE-94 | A05 インジェクション |
| CVE-2020-15175 | CWE-552 | A01 アクセス制御の不備 |
| CVE-2026-149358 | CWE-1391 | A07 認証の不備 |
| CVE-2026-152654 | CWE-288 | A07 認証の不備 |
| CVE-2026-139968 | CWE-94 | A05 インジェクション |
| CVE-2026-155261 | CWE-306, CWE-441, CWE-1390 | A07 認証の不備 / A01 アクセス制御の不備 |
| CVE-2026-156442 | CWE-89 | A05 インジェクション |
| CVE-2026-156441 | CWE-306 | A07 認証の不備 |
| CVE-2026-125615 | CWE-78 | A05 インジェクション |
| CVE-2026-144980 | CWE-203 | 対象外(公式の対応CWEに無い) |
| CVE-2026-150519 | CWE-116 | A05 インジェクション |
| CVE-2026-154040 | CWE-89 | A05 インジェクション |
| CVE-2026-143945 | CWE-416 | 対象外(Webアプリ向け分類のため) |
| CVE-2026-151113 | CWE-416, CWE-1265 | 対象外(Webアプリ向け分類のため) |
| CVE-2026-131524 | CWE-122 | 対象外(Webアプリ向け分類のため) |
| CVE-2026-142748 | CWE-94 | A05 インジェクション |

### ④ 今週の優先度の所見

- **最優先（KEV掲載＝悪用確認済み）:** CVE-2026-152654（SonicWall、9.8 v3.1）、CVE-2026-139968・-125615（Movable Type、9.8 v3.0）、CVE-2026-161211（Nu Html Checker、9.8 v3.1）。
- CVE-2026-144980はCVSS 7.5ですが、悪用が観測されているため後回しにしないことを勧めます。
- CVE-2026-52728はv4.0で8.9ですが、認可の弱点との連鎖で認証なしの実行に至った例があるため、単体の前提条件（高い権限）だけで低く見ないでください。

## 🛰 CISAアドバイザリ

対象期間のRSSで取得できたのは Alert 2件です（ICS＝Industrial Control Systems＝産業制御システム向け、Advisory、Analysis Reportは0件）。

- [2026-12-28 Alert](https://www.cisa.gov/news-events/alerts/2026/12/28/cisa-adds-three-known-exploited-vulnerabilities-catalog): KEVに3件を追加（CVE-2026-139968, CVE-2026-152654, CVE-2026-155261）。
- [2026-12-23 Alert](https://www.cisa.gov/news-events/alerts/2026/12/23/cisa-adds-four-known-exploited-vulnerabilities-catalog): KEVに4件を追加（CVE-2026-125615, CVE-2026-144980, CVE-2026-156441, CVE-2026-156442）。

12/29追加の4件（CVE-2026-161211、-52728、-149358、CVE-2020-15175）はKEV JSONには反映済みですが、取得したRSSには対応するAlertがまだありませんでした。

## 🇯🇵 JPCERT/CC 注意喚起

注意喚起（at始まり）は**1件（更新）**です。

- [at260042（12/22公開、12/24更新）Movable Type](https://www.jpcert.or.jp/at/2026/at260042.html)
  - **CVE:** CVE-2026-139968、-144980、-150519、-154040
  - **対象:** Movable Type 9.3.2以前(9.3系) / 9.0.12以前(9.0系) / 8.8.8以前(8.8系)、Movable Type Premium 9.3.2以前 / 9.0.12以前 / 2.20以前。サポート終了版の一部も影響します。
  - **更新内容:** CVE-2026-144980に加え、CVE-2026-139968を悪用した攻撃も観測されました。
  - **対処:** 修正版（9.3.3 / 9.0.13 / 8.8.9、Premiumは9.3.3 / 9.0.13 / 2.21）へ更新します。すぐに難しい場合はData APIの無効化、mt.cgi・mt-data-api.cgiのアクセス制限が緩和策です。クラウド版は12/22に修正済みとされています。
  - KEVにあるCVE-2026-125615（mt-wizard.cgi）はこの注意喚起の対象CVEに含まれていないため、別途、開発元の情報で修正状況を確認してください。

**Weekly Report（wr261223、12/23号）:** Chrome、SonicWall、ServiceNow、Apache Tomcat、Firefox、Oracle、GitLab、Apple、Node.js(CVE-2026-143945)、PHP(CVE-2026-151113)、Cisco ASA/FTD(CVE-2026-131524)、.NET Frameworkの悪用事例(CVE-2026-142748)などをまとめた週次情報です。

## ✅ 今週の対応の優先度（所見）

1. **Movable Type / PowerCMS:** 版を確認して修正版へ更新し、公開サーバーは侵害の痕跡も調べてください（JPCERT/CCの注意喚起に調査方法の案内があります）。
2. **外部公開している管理画面・装置:** SonicWall SMA1000、CatDV、Rocket Terminal Emulator、CAREL boss、GLPIを使っている場合は、更新に加えて管理画面をインターネットから直接届かないようにしてください。
3. **検査ツール・実行基盤:** Nu Html CheckerをWebサービスやDockerで動かしている場合は26.12.22以降へ。Node.js、PHP、.NET Frameworkの更新状況も確認してください。

（特定の個人・組織の環境を前提にしたものではなく、一般的な優先度の目安です。）

## 出典

- CISA KEV JSON: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
- CISA アドバイザリ RSS: https://www.cisa.gov/cybersecurity-advisories/all.xml
- JPCERT/CC RSS: https://www.jpcert.or.jp/rss/jpcert.rdf
- JPCERT/CC 注意喚起 at260042: https://www.jpcert.or.jp/at/2026/at260042.html
- NVD API: https://services.nvd.nist.gov/rest/json/cves/2.0
- OWASP Top 10:2025: https://owasp.org/Top10/2025/

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。