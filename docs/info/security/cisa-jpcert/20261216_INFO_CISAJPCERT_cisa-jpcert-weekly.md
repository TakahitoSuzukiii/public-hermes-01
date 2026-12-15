作成日: 2026-12-16 / STATUS: INFO / TOPIC: CISAJPCERT / 対象期間: 2026-12-09〜2026-12-16

# CISA・JPCERT/CC 週報（2026-12-09〜2026-12-16）

## 📌 今週の要点

- **KEV（Known Exploited Vulnerabilities＝悪用が確認された脆弱性）の新規追加は13件**（カタログ総数1,828件）。
- **ランサムウェア（身代金要求型マルウェア）での悪用が「Known」と記載されたのは1件**：Microsoft .NET Framework（CVE-2026-142748）。
- 認証なしで遠隔から攻撃できる境界機器・管理基盤（VMware vCenter、Fortinet FortiManager/FortiAnalyzer、F5 BIG-IP APM、Cisco Secure Email Gateway、PAN-OS）が多数。
- 日本国内では、JPCERT/CCが **.NET Framework（CVE-2026-142748）** と **Movable Type（CVE-2026-125615）** の注意喚起を更新。Microsoft IIS/ASP.NET系はCISAも緊急パッチ適用を呼びかけています。

## 🔥 CISA KEV（悪用が確認された脆弱性）

新規 **13件**。対処期限（dueDate）は**米国連邦機関向けの期限ですが、一般の組織でも優先度の目安になります**。

| CVE | ベンダー/製品 | 追加日 | 対処期限 | ランサム悪用 | 概要（要約） |
|---|---|---|---|---|---|
| [CVE-2026-142119](https://nvd.nist.gov/vuln/detail/CVE-2026-142119) | ONLYOFFICE Workspace | 12-15 | 12-18 | Unknown | Mono上のLinux環境で認証ページのViewState（画面状態データ）の改ざん検証がなく、認証なしで任意コマンド実行が可能 |
| [CVE-2026-123903](https://nvd.nist.gov/vuln/detail/CVE-2026-123903) | Broadcom VMware vCenter Server | 12-15 | 12-18 | Unknown | vmdir（ディレクトリサービス）の認証不備。認証なしで管理者作成や SSO 情報へのアクセスの恐れ |
| [CVE-2026-140097](https://nvd.nist.gov/vuln/detail/CVE-2026-140097) | Vite | 12-11 | 12-14 | Unknown | 細工したモジュール識別子で認証なしにコード注入、任意コード実行 |
| [CVE-2026-136858](https://nvd.nist.gov/vuln/detail/CVE-2026-136858) | JetBrains TeamCity（オンプレ） | 12-10 | 12-13 | Unknown | ビルドエージェント登録の認可回避。エージェントなりすましでビルド成果物・秘密情報に影響 |
| [CVE-2026-147577](https://nvd.nist.gov/vuln/detail/CVE-2026-147577) | Fortinet FortiAnalyzer / FortiManager | 12-10 | 12-13 | Unknown | 認証不備。細工したHTTP(S)要求で管理コマンドを実行可能 |
| [CVE-2026-0342](https://nvd.nist.gov/vuln/detail/CVE-2026-0342) | Palo Alto PAN-OS | 12-10 | 12-24 | Unknown | SAML認証の署名検証不備。DoS または内部サービスへの不正リクエストを誘発 |
| [CVE-2026-105519](https://nvd.nist.gov/vuln/detail/CVE-2026-105519) | Microsoft Windows（IIS） | 12-10 | 12-13 | Unknown | パス等価性の解決不備。ASP.NET Forms認証＋設定ベースのアクセス制限使用時にコード実行 |
| [CVE-2026-23871](https://nvd.nist.gov/vuln/detail/CVE-2026-23871) | Meta WhatsApp | 12-09 | 12-23 | Unknown | 細工した広告返信メッセージの表示時に、端末のIP情報が攻撃者に漏れる入力検証不備 |
| [CVE-2026-52910](https://nvd.nist.gov/vuln/detail/CVE-2026-52910) | Linux Kernel | 12-09 | 12-12 | Unknown | BPF reuseport の競合状態（Race Condition）によるuse-after-free。ローカル権限昇格の恐れ |
| [CVE-2026-142748](https://nvd.nist.gov/vuln/detail/CVE-2026-142748) | Microsoft .NET Framework | 12-09 | 12-12 | **Known** | ASP.NET動的コンパイルのコード注入。細工したHTTPパスで認証なしに任意コード実行 |
| [CVE-2026-145717](https://nvd.nist.gov/vuln/detail/CVE-2026-145717) | F5 BIG-IP APM | 12-09 | 12-12 | Unknown | VDIプロファイル設定時、細工した要求でTMMが攻撃者のコードを実行（Eval Injection） |
| [CVE-2026-144435](https://nvd.nist.gov/vuln/detail/CVE-2026-144435) | F5 AI Guardrails / Red Team | 12-09 | 12-23 | Unknown | 非既定設定時、管理者権限の攻撃者が内部ネットワークへSSRF（サーバ側リクエスト偽造） |
| [CVE-2026-131530](https://nvd.nist.gov/vuln/detail/CVE-2026-131530) | Cisco Secure Email Gateway | 12-09 | 12-12 | Unknown | アンチスパム処理のSMTPヘッダ解析の不備。細工メールでroot権限のコマンド実行の恐れ |

## 🎯 CVSS・OWASPスコア

> 📌 **読み方:** KEV・JPCERTの見出しや重大度ラベルは**CVSSではありません**（別物）。CVSS（Common Vulnerability Scoring System＝共通脆弱性評価システム、0.0〜10.0）は NVD（米国の脆弱性DB）から取得した **v3.1** の値で統一しました（v4.0/v3.0はv3.1と数値が比較できないため原則省略）。出所 **Primary＝NVD自身の採点**、**Secondary＝CNA（CVE採番機関＝発行元）の採点**。取得は2026-12-16。

### ① CVSS v3.1（NVD掲載値）

| CVE | 概要 | CVSS v3.1 | 深刻度 | 出所 | ベクタ |
|---|---|---|---|---|---|
| CVE-2026-142119 | ONLYOFFICE 認証なしRCE | 9.8 | CRITICAL | Secondary(CNA) | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-123903 | vCenter 認証不備 | 9.8 | CRITICAL | Secondary(CNA) | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-140097 | Vite コード注入 | 9.8 | CRITICAL | **Primary(NVD)** | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-136858 | TeamCity 認可回避 | 9.1 | CRITICAL | Secondary(CNA) | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| CVE-2026-147577 | FortiManager/Analyzer 認証不備 | 9.8 | CRITICAL | Secondary(CNA) | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-0342 | PAN-OS SAML署名検証 | 7.5 | HIGH | **Primary(NVD)** | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-105519 | Windows IIS パス等価性 | 8.1 | HIGH | Secondary(CNA) | `AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-23871 | WhatsApp 入力検証 | 3.5 | LOW | Secondary(CNA) | `AV:N/AC:L/PR:L/UI:R/S:U/C:L/I:N/A:N` |
| CVE-2026-52910 | Linux Kernel BPF | 7.8 / 6.4 | HIGH / MEDIUM | Secondary(CNA、2者が別評価) | `AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` / `AV:L/AC:H/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-142748 | .NET Framework コード注入 | 9.8 | CRITICAL | Secondary(CNA) | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-145717 | F5 BIG-IP APM | 9.8 | CRITICAL | Secondary(CNA) | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-144435 | F5 AI Guardrails SSRF | 6.5 | MEDIUM | Secondary(CNA) | `AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:N` |
| CVE-2026-131530 | Cisco Secure Email Gateway | 6.5 | MEDIUM | Secondary(CNA) | `AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:L/A:N` |
| CVE-2026-125615 | Movable Type OSコマンドインジェクション（JPCERT注意喚起） | 未取得（v3.1なし。v3.0=9.8 CRITICAL / v4.0=9.3 CRITICAL、いずれもSecondary(JPCERT)） | - | - | v3.0: `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |

注意: CVE-2026-131530 はNVD上の機密性・完全性が「低」と記載され、概要（root権限でのコマンド実行）と開きがあります。CVSS値は公式のまま掲載し、実態は概要を重視してください。採点対象は上記14件（上限20件以内）。

### ② OWASP Risk Rating（推定）

OWASP Risk Rating Methodology＝尤度（攻撃される可能性）×影響度を0〜9で評価する手法。**すべて推定**で、ビジネス影響は環境依存のため採点せず技術面のみ。要因は 脅威(skill/motive/opportunity/size)＋脆弱性(discovery/exploit/awareness/detection) / 影響(機密性/完全性/可用性/追跡可能性)。

| CVE | 尤度 | 影響度 | 総合(推定) | 根拠 |
|---|---|---|---|---|
| CVE-2026-142119 / 140097 / 145717 / 131530 / 125615 / 142748 | 6.88 HIGH | 7.5 HIGH | **Critical** | 認証なし遠隔コード実行型。KEV追加で悪用実績あり。要因 5,9,7,9 / 7,9,6,3 ・ 影響 9,7,7,7 |
| CVE-2026-123903 / 147577 / 136858 | 6.88 HIGH | 6.5 HIGH | **Critical** | 認証なしの認証/認可回避で管理権限奪取。影響 7,7,5,7 |
| CVE-2026-105519 | 5.88 MEDIUM | 7.5 HIGH | High | 悪用に特定構成（Forms認証等）が必要で発見容易性を下げた。影響 9,7,7,7 |
| CVE-2026-0342 | 6.38 HIGH | 4.25 MEDIUM | High | DoS/内部要求が主で影響を限定。影響 2,1,7,7 |
| CVE-2026-52910 | 4.88 MEDIUM | 7.0 HIGH | High | ローカルアクセスが前提で機会を低く評価。影響 7,7,7,7 |
| CVE-2026-144435 | 3.5 MEDIUM | 4.25 MEDIUM | Medium | 非既定設定＋管理者権限が必要 |
| CVE-2026-23871 | 4.25 MEDIUM | 2.75 LOW | Low | IP情報漏えいのみ |

### ③ OWASP Top 10:2025 対応

OWASPの2025版カテゴリページの Mapped CWEs（対応CWE）と照合。

| CVE | CWE | カテゴリ |
|---|---|---|
| CVE-2026-142119 | CWE-345, CWE-502 | A08 Software or Data Integrity Failures |
| CVE-2026-123903 / 147577 | CWE-287 | A07 Authentication Failures |
| CVE-2026-140097 / 142748 / 145717 / 131530 / 23871 | CWE-116 / 94 / 95 / 95 / 20 | A05 Injection |
| CVE-2026-136858 / 144435 | CWE-639 / 918 | A01 Broken Access Control |
| CVE-2026-0342 | CWE-347 | A04 Cryptographic Failures |
| CVE-2026-52910 | CWE-362 | A06 Insecure Design（CWE対応上。カーネルはWebアプリ向け分類のため参考扱い） |
| CVE-2026-105519 | CWE-41 | 対象外（確認したA01〜A10に該当なし） |
| CVE-2026-125615 | 未取得（CWE未確認） | 未判定 |

### ④ 今週の優先度の所見

認証なしで遠隔から到達できる **VMware vCenter／FortiManager／F5 APM／Cisco SEG／ONLYOFFICE／.NET・IIS** は、CVSS 9.8級かつ悪用実績ありで最優先。**.NET Framework(CVE-2026-142748)** はランサム悪用が確認済みで、IIS(CVE-2026-105519)と同系統のため同時確認を推奨します。CVSSとOWASPは意味が異なるため単純比較はしないでください。

## 🛰 CISAアドバイザリ

計30件：ICS（Industrial Control Systems＝産業制御システム）24、ICS Medical 2、Advisory 1、Alert 3。

- **Alert**
  - 12-11「KEV1件追加」…Vite（CVE-2026-140097）。
  - 12-10「ASP.NETと.NET Frameworkの重大脆弱性は即時パッチが必要」…CVE-2026-142748 / 105519。
  - 12-10「KEV4件追加」…PAN-OS、IIS、TeamCity、FortiManager。
- **Advisory** 12-14：G7サイバーセキュリティ作業部会による、中小企業のサイバー対策強化に関する声明。
- **ICS**：24件。例として Siemens Polarion（12-15、CVE-2026-33859ほか5件）。**ICS Medical**：2件。

## 🇯🇵 JPCERT/CC 注意喚起

注意喚起（at）4件、Weekly Report（wr261209）11項目。

- **at260039（更新・12-15）** .NET Frameworkのリモートコード実行（CVE-2026-142748）。KEV掲載・ランサム悪用あり。
- **at260036（更新・12-10）** Movable Typeに OSコマンドインジェクション（CVE-2026-125615）。
- **at260038（新規・12-09）** Adobe Acrobat/Reader の脆弱性（APSB26-204）。
- **at260037（新規・12-09）** 2026年12月マイクロソフトセキュリティ更新プログラム。
- **Weekly Report（12-09号）** TeamCity認証回避、Edge、OpenSSL、Apache Struts 2、HPE、WP Rocket、Movable Type 等を掲載。

## ✅ 今週の対応の優先度（所見）

1. **.NET Framework / IIS（ASP.NET）を使うサーバ**：12月のMicrosoft更新の適用状況と該当構成の有無を確認（ランサム悪用あり）。
2. **インターネットに公開された管理基盤・境界機器**（vCenter、Fortinet、F5 APM、Cisco SEG、PAN-OS）：ベンダー指示の対策適用と、侵害有無の確認（CISAは調査＝Forensics Triageも求めている）。
3. **開発・CI基盤**（TeamCity、Vite、Movable Type、ONLYOFFICE）：バージョン確認と外部公開範囲の見直し。

## 出典

- CISA KEV JSON: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
- CISA RSS（Alerts / Advisories / ICS）: https://www.cisa.gov/news-events/cybersecurity-advisories
- JPCERT/CC RSS: https://www.jpcert.or.jp/rss/jpcert.rdf
- NVD API: https://services.nvd.nist.gov/rest/json/cves/2.0
- OWASP Top 10:2025: https://owasp.org/Top10/2025/
- OWASP Risk Rating Methodology: https://owasp.org/www-community/OWASP_Risk_Rating_Methodology

取得できなかった情報源：なし。

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
