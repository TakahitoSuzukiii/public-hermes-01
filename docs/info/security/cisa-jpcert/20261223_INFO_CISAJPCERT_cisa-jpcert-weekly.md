作成日: 2026-12-23 / STATUS: INFO / TOPIC: CISAJPCERT / 対象期間: 2026-12-16〜2026-12-23

# CISA・JPCERT/CC 週報（2026-12-16〜2026-12-23）

## 📌 今週の要点

- **KEV（Known Exploited Vulnerabilities＝悪用が確認された脆弱性）の新規は35件**。ランサムウェア悪用が「既知」とされたものは0件（全件 Unknown＝不明）。
- Mitel MiCollab（10件、うちCVSS 9.0以上のCRITICAL級3件）、Veeam、Fortinet FortiWeb、Cisco ASA/FTD、Windows HTTP.sys、F5 BIG-IP、Barracuda ESGなど、**境界・管理系製品の悪用確認**が目立つ週です。
- 国内向けJPCERT/CC注意喚起（at始まり）は3件：Movable Type、Node.js(V8)、Cisco ASA/FTD。Cisco ASA/FTD(CVE-2026-131524)はKEVにも載っており**最優先で確認**を推奨します。
- CISA KEVの対処期限が**2026-12-19〜21で既に過ぎている**ものが大半です（Mitel等は12/21）。

## 🔥 CISA KEV（悪用が確認された脆弱性）

新規 **35件**（カタログ総数 1861件）。

> 📝 対処期限（dueDate）は**米国連邦機関向けの期限**ですが、一般の組織でも優先度の目安になります。ランサムウェア悪用は全件 Unknown（不明）でした。

| CVE | ベンダー | 製品 | 追加日 | 対処期限 | ランサム悪用 | 概要（要約） |
|---|---|---|---|---|---|---|
| [CVE-2026-152070](https://nvd.nist.gov/vuln/detail/CVE-2026-152070) | Acronis | Acronis Backup | 2026-12-18 | 2027-01-01 | Unknown | cPanel/WHM用Acronis Backupプラグインの不適切な認可。ログ収集機能を悪用しローカルで権限昇格し得る |
| [CVE-2026-152079](https://nvd.nist.gov/vuln/detail/CVE-2026-152079) | Acronis | Acronis Backup | 2026-12-18 | 2027-01-01 | Unknown | 同プラグインのOSコマンドインジェクション。ローカルの攻撃者が権限昇格し得る |
| [CVE-2026-146888](https://nvd.nist.gov/vuln/detail/CVE-2026-146888) | Mitel | MiCollab | 2026-12-18 | 2026-12-21 | Unknown | MiCollabのOSコマンドインジェクション。認証なしでリモートからコマンド実行され得る |
| [CVE-2026-146879](https://nvd.nist.gov/vuln/detail/CVE-2026-146879) | Mitel | MiCollab | 2026-12-18 | 2026-12-21 | Unknown | MiCollab音声・Web会議(AWV)部のハードコード認証情報（固定の資格情報が埋め込まれている問題） |
| [CVE-2026-146868](https://nvd.nist.gov/vuln/detail/CVE-2026-146868) | Mitel | MiCollab and MiVoice | 2026-12-18 | 2026-12-21 | Unknown | MiCollab/MiVB SVIの無制限ファイルアップロード |
| [CVE-2026-146859](https://nvd.nist.gov/vuln/detail/CVE-2026-146859) | Mitel | MiCollab | 2026-12-18 | 2026-12-21 | Unknown | MiCollab AWV部のOSコマンドインジェクション |
| [CVE-2026-146857](https://nvd.nist.gov/vuln/detail/CVE-2026-146857) | Mitel | MiCollab | 2026-12-18 | 2026-12-21 | Unknown | MiCollab AWV部のSQLインジェクション |
| [CVE-2026-155117](https://nvd.nist.gov/vuln/detail/CVE-2026-155117) | Mitel | MiCollab | 2026-12-18 | 2026-12-21 | Unknown | MiCollab NuPoint部の信頼できない検索パス（意図しないプログラムを読み込む問題） |
| [CVE-2026-155111](https://nvd.nist.gov/vuln/detail/CVE-2026-155111) | Mitel | MiCollab | 2026-12-18 | 2026-12-21 | Unknown | MiCollab AWV部の安全でない初期設定 |
| [CVE-2026-155112](https://nvd.nist.gov/vuln/detail/CVE-2026-155112) | Mitel | MiCollab | 2026-12-18 | 2026-12-21 | Unknown | MiCollab AWV部のOSコマンドインジェクション |
| [CVE-2026-151754](https://nvd.nist.gov/vuln/detail/CVE-2026-151754) | Barracuda Networks | Email Security Gateway (ESG) | 2026-12-17 | 2026-12-20 | Unknown | Barracuda ESG（メールセキュリティ装置）の認証なしOSコマンドインジェクション |
| [CVE-2026-154269](https://nvd.nist.gov/vuln/detail/CVE-2026-154269) | Drupal | Core | 2026-12-17 | 2026-12-20 | Unknown | Drupal Core JSON:APIの認可不足（権限のない情報取得など） |
| [CVE-2026-133146](https://nvd.nist.gov/vuln/detail/CVE-2026-133146) | Ping Identity | PingAM | 2026-12-17 | 2026-12-20 | Unknown | PingAMの入力検証不備（禁止入力リストが不完全）。攻撃者が制限を回避し得る |
| [CVE-2022-32793](https://nvd.nist.gov/vuln/detail/CVE-2022-32793) | Apple | Multiple Products | 2026-12-16 | 2026-12-19 | Unknown | Apple各OSのGPUドライバにおける範囲外書き込み |
| [CVE-2022-26771](https://nvd.nist.gov/vuln/detail/CVE-2022-26771) | Apple | Multiple Products | 2026-12-16 | 2026-12-19 | Unknown | Apple各OSのメモリ破損（悪意あるアプリが任意コード実行し得る） |
| [CVE-2024-3157](https://nvd.nist.gov/vuln/detail/CVE-2024-3157) | Google | Chromium | 2026-12-16 | 2026-12-30 | Unknown | Chromium Compositingの範囲外書き込み（細工したページで悪用され得る） |
| [CVE-2026-120017](https://nvd.nist.gov/vuln/detail/CVE-2026-120017) | SAP | NetWeaver AS ABAP and ABAP Platform | 2026-12-16 | 2026-12-19 | Unknown | SAP NetWeaver ABAPの暗号署名の検証不備 |
| [CVE-2025-29927](https://nvd.nist.gov/vuln/detail/CVE-2025-29927) | Vercel | Next.js | 2026-12-16 | 2026-12-19 | Unknown | Next.jsの認可不備。ミドルウェアの認可チェックを回避され得る |
| [CVE-2026-86934](https://nvd.nist.gov/vuln/detail/CVE-2026-86934) | Claris | FileMaker Server | 2026-12-16 | 2026-12-19 | Unknown | Claris FileMaker Serverの認可バイパス |
| [CVE-2026-58072](https://nvd.nist.gov/vuln/detail/CVE-2026-58072) | Veeam | Service Provider Console | 2026-12-16 | 2026-12-19 | Unknown | Veeam Service Provider Consoleのパストラバーサル（任意の場所へのファイル書き込み） |
| [CVE-2026-58073](https://nvd.nist.gov/vuln/detail/CVE-2026-58073) | Veeam | Service Provider Console | 2026-12-16 | 2026-12-19 | Unknown | 同製品の代替経路による認証バイパス |
| [CVE-2026-41225](https://nvd.nist.gov/vuln/detail/CVE-2026-41225) | F5 | BIG-IP | 2026-12-16 | 2026-12-19 | Unknown | F5 BIG-IP iControl RESTの特権APIの不適切な利用 |
| [CVE-2025-54249](https://nvd.nist.gov/vuln/detail/CVE-2025-54249) | Adobe | Experience Manager | 2026-12-16 | 2026-12-30 | Unknown | Adobe Experience ManagerのSSRF（サーバーに内部への通信をさせる攻撃） |
| [CVE-2025-4576](https://nvd.nist.gov/vuln/detail/CVE-2025-4576) | Liferay | Portal and DXP | 2026-12-16 | 2026-12-19 | Unknown | Liferay blogs部の反射型XSS（ページに悪意あるスクリプトを混入） |
| [CVE-2025-4123](https://nvd.nist.gov/vuln/detail/CVE-2025-4123) | Grafana | Grafana | 2026-12-16 | 2026-12-30 | Unknown | GrafanaのXSS/オープンリダイレクト（任意サイトへ誘導） |
| [CVE-2025-4388](https://nvd.nist.gov/vuln/detail/CVE-2025-4388) | Liferay | Portal and DXP | 2026-12-16 | 2026-12-19 | Unknown | Liferay Marketplace部の反射型XSS |
| [CVE-2025-46337](https://nvd.nist.gov/vuln/detail/CVE-2025-46337) | ADOdb | ADOdb | 2026-12-16 | 2026-12-19 | Unknown | ADOdbのSQLインジェクション |
| [CVE-2024-38474](https://nvd.nist.gov/vuln/detail/CVE-2024-38474) | Apache | HTTP Server | 2026-12-16 | 2026-12-19 | Unknown | Apache HTTP Server mod_rewriteの出力エスケープ不備 |
| [CVE-2024-25608](https://nvd.nist.gov/vuln/detail/CVE-2024-25608) | Liferay | Portal and DXP | 2026-12-16 | 2026-12-30 | Unknown | Liferayのオープンリダイレクト |
| [CVE-2024-37152](https://nvd.nist.gov/vuln/detail/CVE-2024-37152) | Argo Project | Argo CD | 2026-12-16 | 2026-12-19 | Unknown | Argo CDの不適切な認証（認証なしでアクセスされ得る） |
| [CVE-2023-45648](https://nvd.nist.gov/vuln/detail/CVE-2023-45648) | Apache | Tomcat | 2026-12-16 | 2026-12-19 | Unknown | Apache TomcatのHTTPトレーラヘッダ解析の入力検証不備 |
| [CVE-2022-0342](https://nvd.nist.gov/vuln/detail/CVE-2022-0342) | Zyxel | Multiple Firewalls | 2026-12-16 | 2026-12-19 | Unknown | Zyxelファイアウォール製品の不適切な認証 |
| [CVE-2026-142383](https://nvd.nist.gov/vuln/detail/CVE-2026-142383) | Fortinet | FortiWeb | 2026-12-16 | 2026-12-19 | Unknown | FortiWeb GUIのパストラバーサル（認証なしリモート） |
| [CVE-2026-131524](https://nvd.nist.gov/vuln/detail/CVE-2026-131524) | Cisco | Secure Firewall Adaptive Security Applia | 2026-12-16 | 2026-12-19 | Unknown | Cisco ASA/FTDのヒープバッファオーバーフロー |
| [CVE-2026-145705](https://nvd.nist.gov/vuln/detail/CVE-2026-145705) | Microsoft | Windows | 2026-12-16 | 2026-12-19 | Unknown | Windows HTTP.sysの範囲外読み取り（認証なしリモート） |

## 🎯 CVSS・OWASPスコア

> 📌 **読み方の注意:** KEVやJPCERTの見出し・区分はCVSSではありません。CVSS（Common Vulnerability Scoring System＝共通脆弱性評価システム、0.0〜10.0）はNVD（米国国立標準技術研究所の脆弱性DB）から取得した公式値です。「出所」の *Primary* はNVD自身の採点、*Secondary* は発行元(CNA)の採点です。OWASPのRisk Rating（尤度×影響度）は**技術面のみの推定**で、業務影響は環境依存のため採点していません。取得できなかったものは「未取得」とし、数値は創作していません。

採点対象はKEV新規のうちNVD API取得の上限20件（掲載順）です。残り15件（CVE-2026-58073, CVE-2026-41225, CVE-2025-54249, CVE-2025-4576, CVE-2025-4123, CVE-2025-4388, CVE-2025-46337, CVE-2024-38474, CVE-2024-25608, CVE-2024-37152, CVE-2023-45648, CVE-2022-0342, CVE-2026-142383, CVE-2026-131524, CVE-2026-145705）は**上限超過のため今回は未採点**です。JPCERT注意喚起のCVEも同様に未採点です。

### ① CVSS（NVD公式値・高い順）

| CVE | 概要 | CVSS | 深刻度 | 出所 | ベクタ |
|---|---|---|---|---|---|
| CVE-2026-120017 | SAP NetWeaver ABAPの暗号署名の検証不備 | **10.0** (v3.1) | CRITICAL | Secondary(CNA採点: cna@sap.com) | `AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| CVE-2026-146868 | MiCollab/MiVB SVIの無制限ファイルアップロード | **9.9** (v3.1) | CRITICAL | Secondary(CNA採点: MITRE) | `AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| CVE-2026-58072 | Veeam SPCのパストラバーサル | **9.9** (v3.1) | CRITICAL | Primary(NVD採点) | `AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| CVE-2026-155111 | MiCollab AWV部の安全でない初期設定 | **9.8** (v3.1) | CRITICAL | Primary(NVD採点) | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-151754 | Barracuda ESGの認証なしOSコマンドインジェクション | **9.8** (v3.1) | CRITICAL | Primary(NVD採点) | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-133146 | PingAMの入力検証不備 | **9.8** (v3.1) | CRITICAL | Primary(NVD採点) | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2024-3157 | Chromium Compositingの範囲外書き込み | **9.6** (v3.1) | CRITICAL | Primary(NVD採点) | `AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| CVE-2025-29927 | Next.jsの認可不備 | **9.1** (v3.1) | CRITICAL | Secondary(CNA採点: GitHub) | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| CVE-2026-86934 | Claris FileMaker Serverの認可バイパス | **9.1** (v3.1) | CRITICAL | Secondary(CNA採点: 報告元CNA) | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| CVE-2026-146888 | MiCollabのOSコマンドインジェクション | **9.0** (v3.1) | CRITICAL | Secondary(CNA採点: MITRE) | `AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| CVE-2026-152070 | Acronis cPanelプラグインの不適切な認可 | **8.8** (v3.0) | HIGH | Secondary(CNA採点: Acronis) | `AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| CVE-2026-152079 | 同プラグインのOSコマンドインジェクション | **8.8** (v3.0) | HIGH | Secondary(CNA採点: Acronis) | `AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| CVE-2026-155112 | MiCollab AWV部のOSコマンドインジェクション | **8.8** (v3.1) | HIGH | Secondary(CNA採点: MITRE) | `AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-155117 | MiCollab NuPoint部の信頼できない検索パス | **7.8** (v3.1) | HIGH | Secondary(CNA採点: MITRE) | `AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2022-26771 | Apple各OSのメモリ破損 | **7.8** (v3.1) | HIGH | Primary(NVD採点) | `AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| CVE-2022-32793 | Apple各OSのGPUドライバ範囲外書き込み | **7.5** (v3.1) | HIGH | Primary(NVD採点) | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| CVE-2026-146859 | MiCollab AWV部のOSコマンドインジェクション | **7.2** (v3.1) | HIGH | Secondary(CNA採点: MITRE) | `AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-146857 | MiCollab AWV部のSQLインジェクション | **7.2** (v3.1) | HIGH | Secondary(CNA採点: MITRE) | `AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-146879 | MiCollab AWV部のハードコード認証情報 | **6.5** (v3.1) | MEDIUM | Secondary(CNA採点: MITRE) | `AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:L/A:N` |
| CVE-2026-154269 | Drupal Core JSON:APIの認可不足 | **5.3** (v3.1) | MEDIUM | Secondary(CNA採点: 報告元CNA) | `AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N` |

補足: CVE-2026-155111はCNA(Secondary)8.1とNVD(Primary)9.8が併存、CVE-2022-26771はNVD7.8/CNA8.4、CVE-2024-3157はNVD9.6/CNA8.3と、出所で値が異なります（上表は Primary を優先）。CVE-2026-151754・CVE-2026-133146・CVE-2026-58072にはv4.0のCNA値（9.2/9.5/9.0）もありますが、v3.1とは比較できません。

### ② OWASP Risk Rating（推定）

要因値は「悪用確認済みで攻撃者の動機は高い(motive=9)」「発見・周知は容易(discovery=7, awareness=9)」「検知は難しめ(detection=3)」を共通とし、前提条件で『認証不要=opportunity7/exploit9』『低権限・ローカル=opportunity4/exploit5』『ユーザー操作要=exploit5』と変えた推定です。

| CVE | 尤度 | 影響度 | 総合(推定) | 根拠 |
|---|---|---|---|---|
| CVE-2026-152070 | 5.88 MEDIUM | 7.5 HIGH | **High** | ローカル+低権限が前提 |
| CVE-2026-152079 | 5.88 MEDIUM | 7.5 HIGH | **High** | ローカル+低権限が前提 |
| CVE-2026-146888 | 7.25 HIGH | 7.5 HIGH | **Critical** | 認証不要のリモートRCE |
| CVE-2026-146879 | 7.25 HIGH | 4.25 MEDIUM | **High** | 認証不要だが影響は限定的(C:L/I:L) |
| CVE-2026-146868 | 5.88 MEDIUM | 7.5 HIGH | **High** | 低権限が前提、全面影響 |
| CVE-2026-146859 | 5.88 MEDIUM | 7.5 HIGH | **High** | 管理者権限が前提 |
| CVE-2026-146857 | 5.88 MEDIUM | 7.5 HIGH | **High** | 管理者権限が前提 |
| CVE-2026-155117 | 5.88 MEDIUM | 7.5 HIGH | **High** | ローカル+低権限が前提 |
| CVE-2026-155111 | 7.25 HIGH | 7.5 HIGH | **Critical** | 認証不要・高機密性影響 |
| CVE-2026-155112 | 5.88 MEDIUM | 7.5 HIGH | **High** | 低権限が前提 |
| CVE-2026-151754 | 7.25 HIGH | 7.5 HIGH | **Critical** | 認証不要のリモートRCE |
| CVE-2026-154269 | 7.25 HIGH | 3.75 MEDIUM | **High** | 認証不要だが機密性の低影響のみ |
| CVE-2026-133146 | 7.25 HIGH | 7.5 HIGH | **Critical** | 認証不要・全面影響 |
| CVE-2022-32793 | 7.25 HIGH | 3.75 MEDIUM | **High** | 機密性のみ(C:H)だが範囲は限定と推定 |
| CVE-2022-26771 | 5.88 MEDIUM | 7.5 HIGH | **High** | ローカル+悪意あるアプリが前提 |
| CVE-2024-3157 | 6.75 HIGH | 7.5 HIGH | **Critical** | ユーザー操作が必要、全面影響 |
| CVE-2026-120017 | 7.25 HIGH | 7.5 HIGH | **Critical** | 認証不要・スコープ変更あり |
| CVE-2025-29927 | 7.25 HIGH | 6.0 HIGH | **Critical** | 認証不要、可用性影響なし |
| CVE-2026-86934 | 7.25 HIGH | 6.0 HIGH | **Critical** | 認証不要、可用性影響なし |
| CVE-2026-58072 | 5.88 MEDIUM | 7.5 HIGH | **High** | 低権限が前提、全面影響 |

### ③ OWASP Top 10:2025 対応

CWE（Common Weakness Enumeration＝共通脆弱性タイプ）を各カテゴリ公式ページの Mapped CWEs と照合しました。

| CVE | CWE | Top10:2025 |
|---|---|---|
| CVE-2026-152070 | CWE-863 | A01: Broken Access Control（アクセス制御の不備） |
| CVE-2026-152079 | CWE-78 | A05: Injection（インジェクション） |
| CVE-2026-146888 | CWE-78 | A05: Injection（インジェクション） |
| CVE-2026-146879 | CWE-798 | A07: Authentication Failures（認証の不備） |
| CVE-2026-146868 | CWE-434 | A06: Insecure Design（安全でない設計） |
| CVE-2026-146859 | CWE-78 | A05: Injection（インジェクション） |
| CVE-2026-146857 | CWE-89 | A05: Injection（インジェクション） |
| CVE-2026-155117 | CWE-426 | A08: Software or Data Integrity Failures（完全性の不備） |
| CVE-2026-155111 | CWE-1188 | 対象外（公式Mapped CWEに無い／Webアプリ向け分類のため） |
| CVE-2026-155112 | CWE-78 | A05: Injection（インジェクション） |
| CVE-2026-151754 | CWE-78, CWE-306 | A05: Injection（インジェクション） / A07: Authentication Failures（認証の不備） |
| CVE-2026-154269 | CWE-862 | A01: Broken Access Control（アクセス制御の不備） |
| CVE-2026-133146 | CWE-184 | 対象外（公式Mapped CWEに無い／Webアプリ向け分類のため） |
| CVE-2022-32793 | CWE-787 | 対象外（公式Mapped CWEに無い／Webアプリ向け分類のため） |
| CVE-2022-26771 | CWE-787 | 対象外（公式Mapped CWEに無い／Webアプリ向け分類のため） |
| CVE-2024-3157 | CWE-787 | 対象外（公式Mapped CWEに無い／Webアプリ向け分類のため） |
| CVE-2026-120017 | CWE-347 | A04: Cryptographic Failures（暗号の不備） |
| CVE-2025-29927 | CWE-285 | A01: Broken Access Control（アクセス制御の不備） |
| CVE-2026-86934 | CWE-693 | A06: Insecure Design（安全でない設計） |
| CVE-2026-58072 | CWE-22 | A01: Broken Access Control（アクセス制御の不備） |

### ④ 今週の優先度の所見

- **最優先:** CVE-2026-120017（SAP NetWeaver、CVSS 10.0 Secondary）、CVE-2026-146868（Mitel、9.9）、CVE-2026-58072（Veeam SPC、9.9 Primary）、CVE-2026-155111（Mitel、NVD 9.8）、CVE-2026-151754（Barracuda ESG、9.8 Primary）、CVE-2026-133146（PingAM、9.8 Primary）。いずれもKEV掲載＝**実際に悪用が確認**されています。
- OWASP Risk Rating推定では認証不要のRCE系・認可バイパス系がCritical、ローカル/低権限前提のものはHighでした。CVSSとOWASPは意味が違うため単純比較はできません。

## 🛰 CISAアドバイザリ

種別ごとの件数: Alert 3件、ICS(産業制御) 9件、ICS Medical 2件。

- **Alert（3件）:** KEV追加のお知らせ。12/16に22件、12/17に3件、12/18に10件のKEV追加を告知。
- **ICS（Industrial Control Systems＝産業制御システム）9件:** Inductive Automation Ignition、Lantronix EDS5000、DPS Telecom NetGuardian832-G5（16件のCVE）、Crebri ERP、Tenda HG15、Tozed Kangwei ZLT X300、Tycon Systems TPDIN-SC48-20、Netis MW5360、LPD-MAX LPD-503。
- **ICS Medical（医療機器系）2件:** OFFIS DCMTK、Oxford Instruments Imaris Viewer。
- Advisory／Analysis Reportの個別発行は今週ありませんでした。
- 出典例: https://www.cisa.gov/news-events/alerts/2026/12/18/cisa-adds-10-known-exploited-vulnerabilities-catalog

## 🇯🇵 JPCERT/CC 注意喚起

注意喚起（at始まり）は**3件、すべて新規公開**です。

- [at260042（12/22）Movable Type](https://www.jpcert.or.jp/at/2026/at260042.html): 複数の脆弱性（CVE-2026-139968、-144980、-150519、-154040）。国内利用の多いCMS（Webサイト管理システム）のため確認推奨。
- [at260041（12/18）Node.js同梱V8](https://www.jpcert.or.jp/at/2026/at260041.html): JSON.parse()のメモリ破損（CVE-2026-143945）。CVSS 9.8(v3.0, Secondary)は前週ALAS調査で取得済みの値。
- [at260040（12/17）Cisco Secure Firewall ASA/FTD](https://www.jpcert.or.jp/at/2026/at260040.html): ヒープバッファオーバーフロー（CVE-2026-131524）。KEVにも掲載。

Weekly Report（wr261216、12/16号）: Microsoft/Adobe/SAP/Fortinet/Ivanti/Chrome/Citrix NetScaler/Apache等、約24項目をまとめた週次情報です（個別CVEの記載は抽出されず）。

## ✅ 今週の対応の優先度（所見）

1. **境界・管理系製品の棚卸しと適用:** Cisco ASA/FTD、FortiWeb、F5 BIG-IP、Barracuda ESG、Mitel MiCollab、Veeam SPC、Zyxel等を使っている場合、KEVの期限が過ぎているため修正版の適用状況をまず確認してください。
2. **Web基盤・開発系:** Next.js(CVE-2025-29927)、Apache HTTP Server/Tomcat、Drupal、Argo CD、Grafana、Liferayは、古いCVEも今週KEVに追加されました。古いバージョンが残っていないか確認を。
3. **端末・ブラウザ:** Apple各OS、Chromium系、Windows HTTP.sysの更新適用と、Movable Type・Node.jsの注意喚起対象バージョンの確認。

（特定の個人・組織の環境を前提にしたものではなく、一般的な優先度の目安です。）

## 出典

- CISA KEV JSON: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
- CISA アドバイザリ/アラート RSS: https://www.cisa.gov/ （公式RSSフィード）
- JPCERT/CC RSS: https://www.jpcert.or.jp/rss/jpcert.rdf
- NVD API: https://services.nvd.nist.gov/rest/json/cves/2.0
- OWASP Top 10:2025: https://owasp.org/Top10/2025/

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
