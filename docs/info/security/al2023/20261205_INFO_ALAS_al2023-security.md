# AL2023 セキュリティアドバイザリ週次レポート（2026-12-05）

作成日: 2026-12-05 / STATUS: INFO / TOPIC: ALAS / 対象: Critical+Important

> ALAS（Amazon Linux Security Advisory、Amazon Linux セキュリティ勧告）は、AWS が提供する Amazon Linux 2023（AL2023）向けのセキュリティ情報です。本レポートは AWS 公式 ALAS RSS フィードを情報収集目的で監視した結果です。

## 今週の新規アドバイザリ件数（重大度別）

| 重大度 | 件数 |
|---|---|
| Critical | 0 |
| Important | 44 |
| Medium | 16 |
| Low | 1 |

対象期間: 2026-12-04 〜 2026-12-05

> ⚠️ reportable（Critical+Important）44件のうち、詳細取得は先頭30件です（`reportableTruncated=true`）。残り14件は個別詳細を取得できていません。Medium/Low は件数のみ記録します。

---

## 注目アドバイザリ（取得済み30件、ID順。今週はすべて Important）

出典はいずれも `https://alas.aws.amazon.com/AL2023/<ALAS ID>.html` です。

- [ALAS2023-2026-3514](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3514.html) — **Important** / `tomcat10` / 関連CVE 11件（例: CVE-2026-106012, CVE-2026-116561, CVE-2026-116600）
  - 概要: Incorrect Authorization vulnerability in Apache Tomcat could occur during a request dispatch if the request depended on a security-role-ref provided by the dispatch target. This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.27, from 10.1.0-M1 throug
- [ALAS2023-2026-3515](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3515.html) — **Important** / `dotnet8.0` / 関連CVE 9件（例: CVE-2026-105544, CVE-2026-109475, CVE-2026-109476）
  - 概要: Improper access control in .NET allows an authorized attacker to elevate privileges locally. (CVE-2026-105544) Stack-based buffer overflow in .NET allows an unauthorized attacker to deny service over a network. (CVE-2026-109475) Improper encoding or escaping o
- [ALAS2023-2026-3516](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3516.html) — **Important** / `dotnet9.0` / 関連CVE 6件（例: CVE-2026-105544, CVE-2026-109475, CVE-2026-109476）
  - 概要: Improper access control in .NET allows an authorized attacker to elevate privileges locally. (CVE-2026-105544) Stack-based buffer overflow in .NET allows an unauthorized attacker to deny service over a network. (CVE-2026-109475) Improper encoding or escaping o
- [ALAS2023-2026-3517](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3517.html) — **Important** / `tomcat9` / 関連CVE 11件（例: CVE-2026-106012, CVE-2026-116561, CVE-2026-116600）
  - 概要: Incorrect Authorization vulnerability in Apache Tomcat could occur during a request dispatch if the request depended on a security-role-ref provided by the dispatch target. This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.27, from 10.1.0-M1 throug
- [ALAS2023-2026-3518](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3518.html) — **Important** / `vsftpd` / 関連CVE 1件（例: CVE-2026-119568）
  - 概要: vsftpd through 3.0.5 contains an authentication bypass vulnerability in ssl_data_accept() that allows unauthenticated attackers to hijack FTPS data connections by resuming their own TLS session ticket. Attackers sharing the victim's source IP can obtain a tick
- [ALAS2023-2026-3519](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3519.html) — **Important** / `dotnet10.0` / 関連CVE 10件（例: CVE-2026-105544, CVE-2026-109475, CVE-2026-109476）
  - 概要: Improper access control in .NET allows an authorized attacker to elevate privileges locally. (CVE-2026-105544) Stack-based buffer overflow in .NET allows an unauthorized attacker to deny service over a network. (CVE-2026-109475) Improper encoding or escaping o
- [ALAS2023-2026-3520](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3520.html) — **Important** / `python3.13-tornado` / 関連CVE 1件（例: CVE-2026-115927）
  - 概要: Tornado is a Python web framework and asynchronous networking library. Prior to 6.6.0, Tornado decodes HTTP/1.1 chunked transfer encoding by processing body data that has already arrived without yielding to the event loop. A remote unauthenticated peer can sen
- [ALAS2023-2026-3521](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3521.html) — **Important** / `libreswan` / 関連CVE 1件（例: CVE-2026-110339）
  - 概要: The Libreswan pluto daemon de
- [ALAS2023-2026-3522](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3522.html) — **Important** / `mod_security_crs` / 関連CVE 1件（例: CVE-2026-62971）
  - 概要: The OWASP core rule set (CRS) is a set of generic attack detection rules for use with compatible web application firewalls. Prior to versions 3.3.10, 4.25.1, and 4.28.0, CRS rules in the 921 (protocol-attack), 930 (LFI), 931 (RFI), 932 (RCE), 933 (PHP), 934 (g
- [ALAS2023-2026-3525](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3525.html) — **Important** / `krb5` / 関連CVE 9件（例: CVE-2026-107364, CVE-2026-112319, CVE-2026-112320）
  - 概要: In all released versions of MIT krb5, an unauthenticated attacker can cause a KDC process to perform a large read overrun, likely causing the process to terminate. (CVE-2026-107364) The GSS-RPC layer in MIT Kerberos 5 (aka krb5) does not enforce size limits on
- [ALAS2023-2026-3526](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3526.html) — **Important** / `git-lfs` / 関連CVE 4件（例: CVE-2026-105802, CVE-2026-105803, CVE-2026-69260）
  - 概要: Git LFS is a Git extension for versioning large files. From 0.6.0 until 3.8.1, Git LFS reads Git configuration options defined for a submodule without checking certain values for embedded line-ending control characters. A malicious repository can insert contro
- [ALAS2023-2026-3527](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3527.html) — **Important** / `gpgme` / 関連CVE 1件（例: CVE-2026-129975）
  - 概要: Fix a double free in the status line read code (CVE-2026-129975)
- [ALAS2023-2026-3528](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3528.html) — **Important** / `ansible-core` / 関連CVE 3件（例: CVE-2026-84503, CVE-2026-89091, CVE-2020-10691）
  - 概要: A flaw was found in ansible-core's ansible.builtin.git module. The module invokes git (ls-remote, clone, fetch) with the repository URL as a positional argument and without a "--" separator, so a repository URL that begins with a dash is interpreted by git as 
- [ALAS2023-2026-3530](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3530.html) — **Important** / `python3.9` / 関連CVE 2件（例: CVE-2026-115791, CVE-2026-15310）
  - 概要: When tarfile or zipfile command line interface (CLI) is used to decompress an archive, a Python script shadowing the stdlib can be created. Then if an error occurs during decompressing the next file, the newly created Python script is executed. This is especia
- [ALAS2023-2026-3531](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3531.html) — **Important** / `7zip` / 関連CVE 2件（例: CVE-2026-104086, CVE-2026-125742）
  - 概要: 7-Zip before 26.03 contains an uninitialized memory disclosure vulnerability in the SquashFS v4 archive handler (SquashfsHandler.cpp) that allows attackers to leak heap memory by crafting a malicious archive where the superblock’s no_ids field is set so that t
- [ALAS2023-2026-3532](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3532.html) — **Important** / `python-pillow` / 関連CVE 18件（例: CVE-2026-112391, CVE-2026-112394, CVE-2026-112395）
  - 概要: Pillow is a Python imaging library. From 5.1.0 until 13.0.0, Pillow's PdfParser.get_value() can recurse without a limit while reading nested PDF objects. The parser follows attacker-controlled arrays and dictionaries when an existing PDF is opened for append. 
- [ALAS2023-2026-3533](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3533.html) — **Important** / `freeradius` / 関連CVE 2件（例: CVE-2026-127029, CVE-2026-127030）
  - 概要: A flaw was found in freeradius's Extensible Authentication Protocol Method for Subscriber Identity Module (EAP-SIM) module. When handling authentication requests, the server copies a client-supplied identity into an internal structure without properly checking
- [ALAS2023-2026-3535](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3535.html) — **Important** / `perl-Data-Dump-Streamer` / 関連CVE 1件（例: CVE-2026-126673）
  - 概要: Data::Dump::Streamer versions before 3.00 for Perl allow code injection via unescaped Regexp patterns in _dump_qr. A Regexp's pattern is written into a qr literal without escaping "$" or "@", so "@{[ ... ]}" and "${\ ... }" in the pattern run as code when the 
- [ALAS2023-2026-3537](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3537.html) — **Important** / `firefox` / 関連CVE 91件（例: CVE-2026-130952, CVE-2026-130958, CVE-2026-131013）
  - 概要: Uninitialized resource in Network in Google Chrome prior to 158.0.8127.36 allowed a remote attacker to read memory outside the sandbox via a crafted HTML page. (Chromium security severity: High) (CVE-2026-130952) Uninitialized resource in WebRTC in Google Chro
- [ALAS2023-2026-3546](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3546.html) — **Important** / `sssd` / 関連CVE 1件（例: CVE-2026-92821）
  - 概要: A flaw was found in SSSD. When configured to evaluate password expiration warnings before restrictive access rules in LDAP (Lightweight Directory Access Protocol) environments, an expired-password warning terminates rule evaluation early and treats the access 
- [ALAS2023-2026-3547](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3547.html) — **Important** / `clamav1.5` / 関連CVE 10件（例: CVE-2026-76411, CVE-2026-76414, CVE-2026-76415）
  - 概要: A vulnerability in the phishcheck functionality of ClamAV could allow an unauthenticated, remote attacker to cause a DoS condition on an affected device. This vulnerability is due to improper allocation of memory during processing of URLs. An attacker could ex
- [ALAS2023-2026-3548](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3548.html) — **Important** / `clamav1.4` / 関連CVE 10件（例: CVE-2026-76411, CVE-2026-76414, CVE-2026-76415）
  - 概要: A vulnerability in the phishcheck functionality of ClamAV could allow an unauthenticated, remote attacker to cause a DoS condition on an affected device. This vulnerability is due to improper allocation of memory during processing of URLs. An attacker could ex
- [ALAS2023-2026-3549](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3549.html) — **Important** / `qemu` / 関連CVE 4件（例: CVE-2026-124559, CVE-2026-125683, CVE-2026-126657）
  - 概要: A flaw was found in QEMU's NBD server. A remote attacker can crash a multi-export NBD server process by exploiting stale metadata export state during an extended BLOCK_STATUS request, resulting in an assertion failure and denial of service. (CVE-2026-124559) A
- [ALAS2023-2026-3551](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3551.html) — **Important** / `mod_perl` / 関連CVE 7件（例: CVE-2026-116001, CVE-2026-116005, CVE-2026-116032）
  - 概要: NULL pointer dereference vulnerability in Apache Perl. This issue affects Apache Perl: from 1.99_04 through 2.0.13. Users are recommended to upgrade to version 2.0.14, which fixes the issue. (CVE-2026-116001) Fixed-size stack buffer overflow vulnerability in A
- [ALAS2023-2026-3552](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3552.html) — **Important** / `gdm` / 関連CVE 1件（例: CVE-2026-133445）
  - 概要: In gdm3 before 51.2, an improper privilege management vulnerability allows an unprivileged local attacker with an active GDM graphical session to execute arbitrary code as root by supplying a malicious environment variable during session reauthentication. (CVE
- [ALAS2023-2026-3553](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3553.html) — **Important** / `perl-Convert-ASN1` / 関連CVE 8件（例: CVE-2026-126540, CVE-2026-126568, CVE-2026-126576）
  - 概要: Convert::ASN1 versions before 0.37 for Perl allow CPU exhaustion via quadratic bigint loop in os2ip. Every INTEGER or ENUMERATED longer than four content octets reaches os2ip, which iterates over each content octet with $result = ($result * 256) + $octet. Each
- [ALAS2023-2026-3554](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3554.html) — **Important** / `perl-IO-Socket-SSL` / 関連CVE 2件（例: CVE-2026-129891, CVE-2026-129892）
  - 概要: IO::Socket::SSL::PublicSuffix versions through 2.099 for Perl let an on-path attacker choose the installed public suffix list because update_self_from_url fetches it over cleartext HTTP with no integrity check. Called with no argument, as the module's document
- [ALAS2023-2026-3555](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3555.html) — **Important** / `wireshark` / 関連CVE 36件（例: CVE-2026-130434, CVE-2026-130435, CVE-2026-130436）
  - 概要: Protocol dissector crashes in 4.6.0 to 4.6.9 and 4.4.0 to 4.4.19 allows denial of service (CVE-2026-130434) SDP protocol dissector crash in 4.6.0 to 4.6.9 allows denial of service (CVE-2026-130435) Multiple protocol dissector memory leaks in 4.6.0 to 4.6.9 and
- [ALAS2023-2026-3556](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3556.html) — **Important** / `python3.15` / 関連CVE 1件（例: CVE-2026-115791）
  - 概要: When tarfile or zipfile command line interface (CLI) is used to decompress an archive, a Python script shadowing the stdlib can be created. Then if an error occurs during decompressing the next file, the newly created Python script is executed. This is especia
- [ALAS2023-2026-3558](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3558.html) — **Important** / `python3.11` / 関連CVE 1件（例: CVE-2026-115791）
  - 概要: When tarfile or zipfile command line interface (CLI) is used to decompress an archive, a Python script shadowing the stdlib can be created. Then if an error occurs during decompressing the next file, the newly created Python script is executed. This is especia

### 対処方法（共通）

`sudo dnf check-release-update` で新しいリリースの有無を確認し、`sudo dnf update <パッケージ名>`（例: `sudo dnf update krb5`）で更新します。いずれも `sudo`（管理者権限）が必要なため、**本タスクでは実行していません**。適用は管理者権限を持つ方が実施してください。

---

## 🎯 CVSS・OWASPスコア

> 📌 **読み方の注意:** 上の「Important」は **Amazon Linux 独自の重大度ラベル** で、CVSS（Common Vulnerability Scoring System、共通脆弱性評価システム＝深刻度を0.0〜10.0で表す国際基準）とは **別物** です。CVSSは NVD（米国国立標準技術研究所の脆弱性DB）の公式値で、**Primary＝NVD自身（または指定機関）の採点、Secondary＝CNA（CVE採番機関＝脆弱性の発行元）の採点** です。**v3.1 と v4.0 は採点方式が違い数値は比較できません**（版を併記）。
> 対象は、今回取得した30件の各アドバイザリの先頭3CVE（計52件）です。firefox（91件）・wireshark（36件）・python-pillow（18件）等、CVEが多数のものは先頭3件を代表としており、**それ以外のCVEは未採点（未取得）**です。

### ① CVSS（NVD公式値）

| CVE | 対象パッケージ | CVSS | 深刻度 | 出所 | ベクタ（攻撃条件） |
|---|---|---|---|---|---|
| CVE-2026-106012 | tomcat10 | **7.3** (v3.1) | HIGH | Secondary（CNA: 134c704f-9b21-4f2e-91b） | `AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:L/A:L` |
| CVE-2026-116561 | tomcat10 | **9.1** (v3.1) | CRITICAL | Secondary（CNA: 134c704f-9b21-4f2e-91b） | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:H` |
| CVE-2026-116600 | tomcat10 | **7.5** (v3.1) | HIGH | Secondary（CNA: 134c704f-9b21-4f2e-91b） | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-105544 | dotnet8.0 | **7.5** (v3.1) | HIGH | Secondary（CNA: secure@microsoft.com） | `AV:L/AC:H/PR:L/UI:R/S:C/C:H/I:H/A:H` |
| CVE-2026-109475 | dotnet8.0 | **7.5** (v3.1) | HIGH | Secondary（CNA: secure@microsoft.com） | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-109476 | dotnet8.0 | **6.1** (v3.1) | MEDIUM | Secondary（CNA: secure@microsoft.com） | `AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:N/A:N` |
| CVE-2026-119568 | vsftpd | **7.4** (v3.1) | HIGH | Secondary（CNA: disclosure@vulncheck.c） | `AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| CVE-2026-115927 | python3.13-tornado | **5.3** (v3.1) | MEDIUM | Secondary（CNA: security-advisories@gi） | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:L` |
| CVE-2026-110339 | libreswan | **7.5** (v3.1) | HIGH | Secondary（CNA: d42dc95b-23f1-4e06-907） | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-62971 | mod_security_crs | **7.2** (v3.1) | HIGH | Secondary（CNA: security-advisories@gi） | `AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| CVE-2026-107364 | krb5 | 未取得（NVD未掲載） | - | - | - |
| CVE-2026-112319 | krb5 | **6.5** (v3.1) | MEDIUM | Secondary（CNA: secalert@redhat.com） | `AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-112320 | krb5 | **7.5** (v3.1) | HIGH | Secondary（CNA: secalert@redhat.com） | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-105802 | git-lfs | **8.6** (v4.0) | HIGH | Secondary（CNA: security-advisories@gi） | `AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N…` |
| CVE-2026-105803 | git-lfs | **8.6** (v4.0) | HIGH | Secondary（CNA: security-advisories@gi） | `AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N…` |
| CVE-2026-69260 | git-lfs | **7.6** (v4.0) | HIGH | Secondary（CNA: security-advisories@gi） | `AV:N/AC:L/AT:P/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N…` |
| CVE-2026-129975 | gpgme | **8.1** (v3.1) | HIGH | Secondary（CNA: secalert@redhat.com） | `AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-84503 | ansible-core | **6.7** (v3.1) | MEDIUM | Secondary（CNA: secalert@redhat.com） | `AV:L/AC:H/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| CVE-2026-89091 | ansible-core | **8.8** (v3.1) | HIGH | Secondary（CNA: secalert@redhat.com） | `AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| CVE-2020-10691 | ansible-core | **5.2** (v3.1) | MEDIUM | Primary（NVD） | `AV:L/AC:L/PR:L/UI:N/S:C/C:N/I:L/A:L` |
| CVE-2026-115791 | python3.9 | **5.3** (v4.0) | MEDIUM | Secondary（CNA: cna@python.org） | `AV:L/AC:L/AT:P/PR:L/UI:A/VC:H/VI:H/VA:N/SC:N…` |
| CVE-2026-15310 | python3.9 | **2.1** (v4.0) | LOW | Secondary（CNA: cna@python.org） | `AV:N/AC:L/AT:P/PR:N/UI:A/VC:N/VI:N/VA:L/SC:N…` |
| CVE-2026-104086 | 7zip | **5.5** (v3.1) | MEDIUM | Secondary（CNA: disclosure@vulncheck.c） | `AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:N/A:N` |
| CVE-2026-125742 | 7zip | **7.8** (v3.1) | HIGH | Secondary（CNA: disclosure@vulncheck.c） | `AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| CVE-2026-112391 | python-pillow | **7.5** (v3.1) | HIGH | Primary（NVD） | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-112394 | python-pillow | **8.2** (v3.1) | HIGH | Primary（NVD） | `AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:H` |
| CVE-2026-112395 | python-pillow | **8.2** (v3.1) | HIGH | Primary（NVD） | `AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:H` |
| CVE-2026-127029 | freeradius | **7.5** (v3.1) | HIGH | Secondary（CNA: secalert@redhat.com） | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-127030 | freeradius | **7.5** (v3.1) | HIGH | Secondary（CNA: secalert@redhat.com） | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-126673 | perl-Data-Dump-Streamer | **9.8** (v3.1) | CRITICAL | Secondary（CNA: 134c704f-9b21-4f2e-91b） | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-130952 | firefox | **4.7** (v3.1) | MEDIUM | Secondary（CNA: 134c704f-9b21-4f2e-91b） | `AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:N/A:N` |
| CVE-2026-130958 | firefox | **4.3** (v3.1) | MEDIUM | Secondary（CNA: 134c704f-9b21-4f2e-91b） | `AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:N/A:N` |
| CVE-2026-131013 | firefox | **8.3** (v3.1) | HIGH | Secondary（CNA: 134c704f-9b21-4f2e-91b） | `AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| CVE-2026-92821 | sssd | **8.1** (v3.1) | HIGH | Primary（NVD） | `AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| CVE-2026-76411 | clamav1.5 | **7.5** (v3.1) | HIGH | Primary（psirt@cisco.com） | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-76414 | clamav1.5 | **7.5** (v3.1) | HIGH | Primary（psirt@cisco.com） | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-76415 | clamav1.5 | **7.5** (v3.1) | HIGH | Primary（psirt@cisco.com） | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-124559 | qemu | **6.5** (v3.1) | MEDIUM | Secondary（CNA: secalert@redhat.com） | `AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-125683 | qemu | **6.5** (v3.1) | MEDIUM | Secondary（CNA: secalert@redhat.com） | `AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-126657 | qemu | **6.5** (v3.1) | MEDIUM | Secondary（CNA: secalert@redhat.com） | `AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:N` |
| CVE-2026-116001 | mod_perl | **7.5** (v3.1) | HIGH | Secondary（CNA: 134c704f-9b21-4f2e-91b） | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-116005 | mod_perl | **7.5** (v3.1) | HIGH | Secondary（CNA: 134c704f-9b21-4f2e-91b） | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-116032 | mod_perl | **7.5** (v3.1) | HIGH | Secondary（CNA: 134c704f-9b21-4f2e-91b） | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-133445 | gdm | **7.3** (v4.0) | HIGH | Secondary（CNA: security@ubuntu.com） | `AV:L/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N…` |
| CVE-2026-126540 | perl-Convert-ASN1 | **7.5** (v3.1) | HIGH | Secondary（CNA: 134c704f-9b21-4f2e-91b） | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-126568 | perl-Convert-ASN1 | **7.5** (v3.1) | HIGH | Secondary（CNA: 134c704f-9b21-4f2e-91b） | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-126576 | perl-Convert-ASN1 | **7.5** (v3.1) | HIGH | Secondary（CNA: 134c704f-9b21-4f2e-91b） | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-129891 | perl-IO-Socket-SSL | **7.5** (v3.1) | HIGH | Secondary（CNA: 134c704f-9b21-4f2e-91b） | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| CVE-2026-129892 | perl-IO-Socket-SSL | **9.8** (v3.1) | CRITICAL | Secondary（CNA: 134c704f-9b21-4f2e-91b） | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-130434 | wireshark | **5.5** (v3.1) | MEDIUM | Secondary（CNA: cve@gitlab.com） | `AV:L/AC:L/PR:N/UI:R/S:U/C:N/I:N/A:H` |
| CVE-2026-130435 | wireshark | **5.5** (v3.1) | MEDIUM | Secondary（CNA: cve@gitlab.com） | `AV:L/AC:L/PR:N/UI:R/S:U/C:N/I:N/A:H` |
| CVE-2026-130436 | wireshark | **5.5** (v3.1) | MEDIUM | Secondary（CNA: cve@gitlab.com） | `AV:L/AC:L/PR:N/UI:R/S:U/C:N/I:N/A:H` |

- `AV:N`＝ネットワーク経由で攻撃可、`AV:L`＝端末上での操作が必要、`PR:N`＝権限不要、`UI:R`＝利用者の操作が必要、`C/I/A`＝機密性/完全性/可用性への影響。
- CVE-2026-107364（krb5、KDCの読み取り超過）は NVD に未掲載のため **未取得** です（数値は創作しません）。
- 実際に攻撃に悪用されているか（悪用の確認）は、今回の取得範囲では確認できていません。

### ② OWASP Risk Rating（推定）

OWASP Risk Rating Methodology は **「起きやすさ（尤度）× 被害の大きさ（影響度）」** を0〜9で評価し、LOW(<3)・MEDIUM(3〜<6)・HIGH(6〜9) で総合判定します。**公式値は存在せず、すべて私が CVSS ベクタから機械的に換算した「推定値」** です。業務影響（ビジネスインパクト）は環境依存のため採点せず技術面のみです。

- 尤度の換算: 脅威側（skill 5 / motive 4 / opportunity、size 9）＋脆弱性側（discovery 3 / exploit 5（攻撃条件が高難度なら3） / awareness 4 / detection 3）。opportunity は「ネットワーク・認証不要・操作不要」で7、ネットワーク＋要操作/要権限で4、ローカルで4（権限要は4）とした簡易換算。
- 影響度の換算: 機密性 N/L/H＝2/6/7、完全性 N/L/H＝1/3/7、可用性 N/L/H＝1/5/7、追跡可能性は7固定。

| CVE | 尤度 | 影響度 | 総合（推定） | 根拠 |
|---|---|---|---|---|
| CVE-2026-106012 | 尤度 5.0 MEDIUM | 影響 5.25 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-116561 | 尤度 5.0 MEDIUM | 影響 5.5 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-116600 | 尤度 5.0 MEDIUM | 影響 4.25 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-105544 | 尤度 3.75 MEDIUM | 影響 7.0 HIGH | **High** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-109475 | 尤度 5.0 MEDIUM | 影響 4.25 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-109476 | 尤度 4.38 MEDIUM | 影響 4.0 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-119568 | 尤度 4.75 MEDIUM | 影響 5.5 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-115927 | 尤度 5.0 MEDIUM | 影響 3.75 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-110339 | 尤度 5.0 MEDIUM | 影響 4.25 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-62971 | 尤度 5.0 MEDIUM | 影響 4.25 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-107364 | 推定: 遠隔・認証不要のDoS(可用性のみ)と仮定 | - | - | 説明文のみで推定（根拠弱） |
| CVE-2026-112319 | 尤度 4.12 MEDIUM | 影響 4.25 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-112320 | 尤度 5.0 MEDIUM | 影響 4.25 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-105802 | 尤度 4.62 MEDIUM | 影響 5.5 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-105803 | 尤度 4.62 MEDIUM | 影響 5.5 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-69260 | 尤度 4.38 MEDIUM | 影響 5.5 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-129975 | 尤度 4.75 MEDIUM | 影響 7.0 HIGH | **High** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-84503 | 尤度 3.75 MEDIUM | 影響 7.0 HIGH | **High** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-89091 | 尤度 4.62 MEDIUM | 影響 7.0 HIGH | **High** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2020-10691 | 尤度 4.0 MEDIUM | 影響 4.25 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-115791 | 尤度 3.75 MEDIUM | 影響 5.5 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-15310 | 尤度 4.38 MEDIUM | 影響 3.75 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-104086 | 尤度 4.0 MEDIUM | 影響 4.0 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-125742 | 尤度 4.0 MEDIUM | 影響 7.0 HIGH | **High** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-112391 | 尤度 5.0 MEDIUM | 影響 4.25 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-112394 | 尤度 5.0 MEDIUM | 影響 5.25 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-112395 | 尤度 5.0 MEDIUM | 影響 5.25 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-127029 | 尤度 5.0 MEDIUM | 影響 4.25 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-127030 | 尤度 5.0 MEDIUM | 影響 4.25 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-126673 | 尤度 5.0 MEDIUM | 影響 7.0 HIGH | **High** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-130952 | 尤度 4.62 MEDIUM | 影響 3.75 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-130958 | 尤度 4.62 MEDIUM | 影響 3.75 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-131013 | 尤度 4.38 MEDIUM | 影響 7.0 HIGH | **High** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-92821 | 尤度 4.12 MEDIUM | 影響 5.5 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-76411 | 尤度 5.0 MEDIUM | 影響 4.25 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-76414 | 尤度 5.0 MEDIUM | 影響 4.25 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-76415 | 尤度 5.0 MEDIUM | 影響 4.25 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-124559 | 尤度 4.12 MEDIUM | 影響 4.25 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-125683 | 尤度 4.12 MEDIUM | 影響 4.25 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-126657 | 尤度 4.12 MEDIUM | 影響 4.0 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-116001 | 尤度 5.0 MEDIUM | 影響 4.25 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-116005 | 尤度 5.0 MEDIUM | 影響 4.25 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-116032 | 尤度 5.0 MEDIUM | 影響 4.25 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-133445 | 尤度 3.75 MEDIUM | 影響 7.0 HIGH | **High** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-126540 | 尤度 5.0 MEDIUM | 影響 4.25 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-126568 | 尤度 5.0 MEDIUM | 影響 4.25 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-126576 | 尤度 5.0 MEDIUM | 影響 4.25 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-129891 | 尤度 5.0 MEDIUM | 影響 4.0 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-129892 | 尤度 5.0 MEDIUM | 影響 7.0 HIGH | **High** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-130434 | 尤度 4.0 MEDIUM | 影響 4.25 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-130435 | 尤度 4.0 MEDIUM | 影響 4.25 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |
| CVE-2026-130436 | 尤度 4.0 MEDIUM | 影響 4.25 MEDIUM | **Medium** | CVSSベクタの攻撃条件・CIA影響から機械的に換算 |

### ③ OWASP Top 10:2025 との対応

OWASP Top 10 は **Webアプリ向け** の分類です。各CVEのCWE（弱点の種類の識別子）を、OWASP公式2025版の各カテゴリ対応表（Mapped CWEs）と照合しました。表に載っていないCWE（メモリ破壊・資源枯渇など）は無理に当てはめず「対象外」としています。

| CVE | CWE | OWASP Top 10:2025 |
|---|---|---|
| CVE-2026-106012 | CWE-863 | A01 Broken Access Control |
| CVE-2026-116561 | CWE-460 | A10 Mishandling of Exceptional Conditions |
| CVE-2026-116600 | CWE-401 | 対象外（対応表に該当なし） |
| CVE-2026-105544 | CWE-15 | A02 Security Misconfiguration |
| CVE-2026-109475 | CWE-121 | 対象外（対応表に該当なし） |
| CVE-2026-109476 | CWE-116 | A05 Injection |
| CVE-2026-119568 | CWE-940 | A07 Authentication Failures |
| CVE-2026-115927 | CWE-400, CWE-770 | 対象外（対応表に該当なし） |
| CVE-2026-110339 | CWE-476 | A10 Mishandling of Exceptional Conditions |
| CVE-2026-62971 | CWE-138 | 対象外（対応表に該当なし） |
| CVE-2026-107364 | CWE未取得 | 判定不可 |
| CVE-2026-112319 | CWE-770 | 対象外（対応表に該当なし） |
| CVE-2026-112320 | CWE-772 | 対象外（対応表に該当なし） |
| CVE-2026-105802 | CWE-144 | 対象外（対応表に該当なし） |
| CVE-2026-105803 | CWE-777, CWE-1286 | 対象外（対応表に該当なし） |
| CVE-2026-69260 | CWE-78 | A05 Injection |
| CVE-2026-129975 | CWE-415 | 対象外（対応表に該当なし） |
| CVE-2026-84503 | CWE-88 | A05 Injection |
| CVE-2026-89091 | CWE-59 | A01 Broken Access Control |
| CVE-2020-10691 | CWE-22 | A01 Broken Access Control |
| CVE-2026-115791 | CWE-829 | A08 Software or Data Integrity Failures |
| CVE-2026-15310 | CWE-400 | 対象外（対応表に該当なし） |
| CVE-2026-104086 | CWE-908 | 対象外（対応表に該当なし） |
| CVE-2026-125742 | CWE-787 | 対象外（対応表に該当なし） |
| CVE-2026-112391 | CWE-835 | 対象外（対応表に該当なし） |
| CVE-2026-112394 | CWE-126 | 対象外（対応表に該当なし） |
| CVE-2026-112395 | CWE-122 | 対象外（対応表に該当なし） |
| CVE-2026-127029 | CWE-787 | 対象外（対応表に該当なし） |
| CVE-2026-127030 | CWE-787 | 対象外（対応表に該当なし） |
| CVE-2026-126673 | CWE-94 | A05 Injection |
| CVE-2026-130952 | CWE-908 | 対象外（対応表に該当なし） |
| CVE-2026-130958 | CWE-908 | 対象外（対応表に該当なし） |
| CVE-2026-131013 | CWE-122 | 対象外（対応表に該当なし） |
| CVE-2026-92821 | CWE-393 | 対象外（対応表に該当なし） |
| CVE-2026-76411 | CWE-120 | 対象外（対応表に該当なし） |
| CVE-2026-76414 | CWE-835 | 対象外（対応表に該当なし） |
| CVE-2026-76415 | CWE-124 | 対象外（対応表に該当なし） |
| CVE-2026-124559 | CWE-617 | 対象外（対応表に該当なし） |
| CVE-2026-125683 | CWE-617 | 対象外（対応表に該当なし） |
| CVE-2026-126657 | CWE-908 | 対象外（対応表に該当なし） |
| CVE-2026-116001 | CWE-476 | A10 Mishandling of Exceptional Conditions |
| CVE-2026-116005 | CWE-121 | 対象外（対応表に該当なし） |
| CVE-2026-116032 | CWE-121 | 対象外（対応表に該当なし） |
| CVE-2026-133445 | CWE-668 | A01 Broken Access Control |
| CVE-2026-126540 | CWE-407 | 対象外（対応表に該当なし） |
| CVE-2026-126568 | CWE-835 | 対象外（対応表に該当なし） |
| CVE-2026-126576 | CWE-130, CWE-407 | 対象外（対応表に該当なし） |
| CVE-2026-129891 | CWE-494 | A08 Software or Data Integrity Failures |
| CVE-2026-129892 | CWE-94 | A05 Injection |
| CVE-2026-130434 | CWE-789 | 対象外（対応表に該当なし） |
| CVE-2026-130435 | CWE-416 | 対象外（対応表に該当なし） |
| CVE-2026-130436 | CWE-789 | 対象外（対応表に該当なし） |

### 今週の優先度（所見）

1. **最優先: Perl 系ライブラリ2件（perl-Data-Dump-Streamer の CVE-2026-126673、perl-IO-Socket-SSL の CVE-2026-129892）** — いずれも CVSS 9.8（v3.1、Secondary）。コード注入（CWE-94）で、悪用されると任意コード実行の恐れがあります。ただし利用アプリが細工入力を渡す構成が前提のため、自環境での該当有無の確認が必要です。
2. **次点: tomcat9/10 の CVE-2026-116561（9.1、Secondary）** — 認証不要・ネットワーク経由で機密性と可用性に影響。Tomcat を公開運用している場合は優先対応です。
3. **続いて:** python-pillow（CVE-2026-112394/112395、8.2、NVD Primary、画像処理でのメモリ破壊）、git-lfs（v4.0で8.6、悪意あるリポジトリ設定経由）、gpgme（CVE-2026-129975、8.1、二重解放）、sssd（CVE-2026-92821、8.1、NVD Primary、アクセス制御回避）、ClamAV 両系統（7.5、DoS）。
4. gdm（CVE-2026-133445、v4.0で7.3）はローカル権限昇格で、デスクトップ環境を使うサーバのみが対象です。サーバ用途の AL2023 では影響は限定的と考えられます。
5. firefox・wireshark は用途がデスクトップ寄りで、サーバでは優先度低めです（上記は代表3件のみのスコア）。

> 📚 出典: NVD API（https://nvd.nist.gov/）、各 ALAS（上記リンク）、OWASP Risk Rating Methodology（https://owasp.org/www-community/OWASP_Risk_Rating_Methodology）、OWASP Top 10:2025（https://owasp.org/Top10/2025/）

---

## その他

- Medium: 16件 / Low: 1件 ※件数のみの記録で詳細は割愛します（例: nginx、device-mapper-multipath、javapackages-bootstrap）。
- 一覧の切り詰め（truncated）: あり。reportable 44件のうち詳細取得は30件です。

---

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
