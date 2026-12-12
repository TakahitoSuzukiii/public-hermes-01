# AL2023 セキュリティアドバイザリ週次レポート（2026-12-12）

作成日: 2026-12-12 / STATUS: INFO / TOPIC: ALAS / 対象: Critical+Important

> ALAS（Amazon Linux Security Advisory、Amazon Linux セキュリティ勧告）は、AWS が提供する Amazon Linux 2023（AL2023）向けのセキュリティ情報です。本レポートは AWS 公式 ALAS RSS フィードを情報収集目的で監視した結果です。

## 今週の新規アドバイザリ件数（重大度別）

| 重大度 | 件数 |
|---|---|
| Critical | 0 |
| Important | 75 |
| Medium | 5 |
| Low | 1 |

対象期間: 2026-12-05 〜 2026-12-12

> ⚠️ reportable（Critical+Important）75件のうち詳細取得は先頭30件のみです（`reportableTruncated=true`）。残り45件の詳細は未取得です。

---

## 注目アドバイザリ（重大度順）

### [ALAS2023-2026-3615](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3615.html) — Important

- **対象パッケージ:** nodejs22
- **関連CVE（4件）:** CVE-2026-139849, CVE-2026-141996, CVE-2026-141997, CVE-2026-144348
- **概要:** Node.js 22（JavaScript実行環境）。同梱の undici（HTTPクライアントライブラリ）の複数の脆弱性を修正。
- **対処方法:** `sudo dnf check-release-update` で新しいリリース有無を確認し、`sudo dnf update nodejs22` で更新します（管理者権限が必要。本タスクは情報収集のみで実行していません）。
- **出典:** https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3615.html

### [ALAS2023-2026-3616](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3616.html) — Important

- **対象パッケージ:** nodejs24
- **関連CVE（12件）:** CVE-2026-129981, CVE-2026-132045, CVE-2026-135194, CVE-2026-137987, CVE-2026-139823, CVE-2026-139829, CVE-2026-139839, CVE-2026-139849, CVE-2026-141996, CVE-2026-141997, CVE-2026-144348, CVE-2026-84947
- **概要:** Node.js 24。同梱の undici の複数の脆弱性（キャッシュ汚染・DoS・プロキシ認証情報の漏えい等）を修正。
- **対処方法:** `sudo dnf check-release-update` で新しいリリース有無を確認し、`sudo dnf update nodejs24` で更新します（管理者権限が必要。本タスクは情報収集のみで実行していません）。
- **出典:** https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3616.html

### [ALAS2023-2026-3617](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3617.html) — Important

- **対象パッケージ:** nodejs26
- **関連CVE（12件）:** CVE-2026-129981, CVE-2026-132045, CVE-2026-135194, CVE-2026-137987, CVE-2026-138000, CVE-2026-139823, CVE-2026-139829, CVE-2026-139839, CVE-2026-139849, CVE-2026-141996, CVE-2026-144348, CVE-2026-84947
- **概要:** Node.js 26。同梱の undici の複数の脆弱性を修正。
- **対処方法:** `sudo dnf check-release-update` で新しいリリース有無を確認し、`sudo dnf update nodejs26` で更新します（管理者権限が必要。本タスクは情報収集のみで実行していません）。
- **出典:** https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3617.html

### [ALAS2023-2026-3618](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3618.html) — Important

- **対象パッケージ:** httpd
- **関連CVE（14件）:** CVE-2026-106165, CVE-2026-121991, CVE-2026-128881, CVE-2026-130807, CVE-2026-130902, CVE-2026-135118, CVE-2026-136280, CVE-2026-137827, CVE-2026-137884, CVE-2026-138782, CVE-2026-138785, CVE-2026-140065, CVE-2026-141404, CVE-2026-58577
- **概要:** Apache HTTP Server（Webサーバ）。mod_ssl（TLS処理）・mod_http2（HTTP/2処理）等の脆弱性を修正。mod_ssl/mod_http2の解放後メモリ使用で遠隔からのクラッシュや任意コード実行の恐れ。
- **対処方法:** `sudo dnf check-release-update` で新しいリリース有無を確認し、`sudo dnf update httpd` で更新します（管理者権限が必要。本タスクは情報収集のみで実行していません）。
- **出典:** https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3618.html

### [ALAS2023-2026-3614](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3614.html) — Important

- **対象パッケージ:** expat
- **関連CVE（15件）:** CVE-2026-102633, CVE-2026-113351, CVE-2026-115506, CVE-2026-117610, CVE-2026-118370, CVE-2026-124317, CVE-2026-128241, CVE-2026-137992, CVE-2026-139881, CVE-2026-141595, CVE-2026-76641, CVE-2026-76956, CVE-2026-77214, CVE-2026-93990, CVE-2026-66046
- **概要:** Expat（XML解析ライブラリ）。整数オーバーフロー・サービス拒否（DoS）・範囲外読み取り等を修正。
- **対処方法:** `sudo dnf check-release-update` で新しいリリース有無を確認し、`sudo dnf update expat` で更新します（管理者権限が必要。本タスクは情報収集のみで実行していません）。
- **出典:** https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3614.html

### NVIDIA関連アドバイザリ群（25件、ID: ALAS2023NVIDIA-2026-330〜354） — Important

- **対象パッケージ:** cuda-compat, cuda-drivers, kmod-nvidia-latest-dkms, kmod-nvidia-open-dkms, libnvidia-nscq, libnvsdm, nvidia-driver, nvidia-fabricmanager, nvidia-imex, nvidia-kmod-common, nvidia-modprobe, nvidia-open, nvidia-persistenced, nvidia-settings, nvidia-xconfig, nvlink5, nvlink5-580（NVIDIA GPUドライバ一式）
- **関連CVE:** CVE-2026-65152（全件共通）
- **概要:** NVIDIA GPUドライバ（Linux）のカーネルモードドライバに認可の不備（CWE-863）があり、GPUデバイスにアクセスできるローカルの一般ユーザが権限昇格・情報漏えい・改ざん・DoSを起こせる恐れがあります。GPU搭載インスタンス向けで、通常のWeb/汎用サーバには無関係です。
- **対処方法:** `sudo dnf check-release-update` の後、`sudo dnf update nvidia-driver` 等で更新（要管理者権限・本タスクでは未実行）。
- **出典（代表）:** https://alas.aws.amazon.com/AL2023/ALAS2023NVIDIA-2026-330.html

---

## 🎯 CVSS・OWASPスコア

> 📌 **読み方:** 上の「Critical / Important」は **Amazon Linux 独自の重大度ラベル** で、CVSS（Common Vulnerability Scoring System、共通脆弱性評価システム＝深刻度を0.0〜10.0で表す国際基準）とは **別物** です。CVSSは **v3.1** で統一し、NVD（米国国立標準技術研究所の脆弱性DB）から取得しました。出所が *Secondary(CNA)* のものは、**CVE採番機関（発行元）が付けた値** で、NVD自身（Primary）の採点ではありません。今回取得できた値はすべてSecondaryでした。「未取得」はNVD側で未採点（もしくは未掲載）のもので、数値は創作していません。CVSS v4.0が併記されているCVEもありますが、v3.1と数値は比較できないため省略しています。

### ① CVSS v3.1（NVD掲載値・取得対象は詳細取得済み分の全CVE 43件）

| CVE | 概要（NVD英文の冒頭） | CVSS v3.1 | 深刻度 | 出所 | ベクタ（攻撃条件） |
|---|---|---|---|---|---|
| CVE-2026-139849 | undici is an HTTP client for Node.js. In versions 6.14.0 thr… | 7.4 | HIGH | Secondary(CNA) | `AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| CVE-2026-141996 | undici is an HTTP client for Node.js. In versions 6.8.0 thro… | 7.4 | HIGH | Secondary(CNA) | `AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| CVE-2026-141997 | undici is an HTTP client for Node.js. In versions 6.26.0 thr… | 7.5 | HIGH | Secondary(CNA) | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-144348 | undici is an HTTP client for Node.js. In versions 5.16.0 thr… | 3.7 | LOW | Secondary(CNA) | `AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N/A:N` |
| CVE-2026-129981 | undici is an HTTP client for Node.js. In versions 7.17.0 thr… | 6.5 | MEDIUM | Secondary(CNA) | `AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:L/A:N` |
| CVE-2026-132045 | undici is an HTTP client for Node.js. In versions 7.29.0 thr… | 3.7 | LOW | Secondary(CNA) | `AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N/A:L` |
| CVE-2026-135194 | undici is an HTTP client for Node.js. In versions 7.29.1 thr… | 5.9 | MEDIUM | Secondary(CNA) | `AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-137987 | undici is an HTTP client for Node.js. In versions 7.17.0 thr… | 7.5 | HIGH | Secondary(CNA) | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-139823 | undici is an HTTP client for Node.js. In versions 7.0.0 thro… | 4.8 | MEDIUM | Secondary(CNA) | `AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:L/A:N` |
| CVE-2026-139829 | undici is an HTTP client for Node.js. In versions 7.0.0 thro… | 7.5 | HIGH | Secondary(CNA) | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-139839 | undici is an HTTP client for Node.js. In versions 7.17.0 thr… | 5.9 | MEDIUM | Secondary(CNA) | `AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| CVE-2026-84947 | undici's dump interceptor reads and discards a response body… | 3.7 | LOW | Secondary(CNA) | `AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L/A:N` |
| CVE-2026-138000 | undici is an HTTP client for Node.js. In versions 8.12.0 thr… | 7.5 | HIGH | Secondary(CNA) | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-106165 | Race condition in mod_ssl in Apache HTTP Server 2.4.23 throu… | 5.9 | MEDIUM | Secondary(CNA) | `AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-121991 | Use after free in mod_ssl in Apache HTTP Server 2.4.26 throu… | 5.3 | MEDIUM | Secondary(CNA) | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:L` |
| CVE-2026-128881 | A race condition in the socache retrieval path of mod_authn_… | 3.7 | LOW | Secondary(CNA) | `AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N/A:L` |
| CVE-2026-130807 | Use after free in mod_ssl in Apache Software Foundation Apac… | 9.8 | CRITICAL | Secondary(CNA) | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-130902 | Race condition enabling link following in htcacheclean in Ap… | 未取得（NVD未採点） | - | - | - |
| CVE-2026-135118 | Incorrect authorization vulnerability in Apache HTTP Server'… | 未取得（NVD未採点） | - | - | - |
| CVE-2026-136280 | Race condition in the event MPM of Apache Software Foundatio… | 3.7 | LOW | Secondary(CNA) | `AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N/A:L` |
| CVE-2026-137827 | Missing synchronization in mod_http2 in Apache HTTP Server 2… | 9.8 | CRITICAL | Secondary(CNA) | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-137884 | Use after free (race condition on shared apr_mmap_t state) i… | 5.9 | MEDIUM | Secondary(CNA) | `AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-138782 | NULL pointer dereference in mod_http2 in Apache HTTP Server … | 7.5 | HIGH | Secondary(CNA) | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-138785 | Race condition in the mod_http2 worker pool in Apache HTTP S… | 5.9 | MEDIUM | Secondary(CNA) | `AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-140065 | Improper certificate validation in mod_ssl in Apache HTTP Se… | 未取得（NVD未採点） | - | - | - |
| CVE-2026-141404 | Reachable assertion in mod_http2 in Apache HTTP Server 2.4.5… | 7.5 | HIGH | Secondary(CNA) | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-58577 | Incomplete cleanup in mod_http2 in Apache HTTP Server 2.4.58… | 未取得（NVD未採点） | - | - | - |
| CVE-2026-102633 | libexpat versions 2.7.2 through 2.8.5 contain an integer ove… | 5.9 | MEDIUM | Secondary(CNA) | `AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-113351 | libexpat 2.7.2 through 2.9.0 contains a denial of service vu… | 5.9 | MEDIUM | Secondary(CNA) | `AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-115506 | libexpat through 2.9.0 contains a denial of service vulnerab… | 7.5 | HIGH | Secondary(CNA) | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-117610 | libexpat through 2.9.0 contains a NULL pointer dereference v… | 5.9 | MEDIUM | Secondary(CNA) | `AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-118370 | libexpat through 2.9.0 contains a signed integer overflow vu… | 5.9 | MEDIUM | Secondary(CNA) | `AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-124317 | libexpat through 2.10.0 contains an out-of-bounds read vulne… | 4.8 | MEDIUM | Secondary(CNA) | `AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N/A:L` |
| CVE-2026-128241 | The xmlwf tool in libexpat through 2.10.0 contains a symlink… | 4.4 | MEDIUM | Secondary(CNA) | `AV:L/AC:H/PR:L/UI:R/S:U/C:N/I:H/A:N` |
| CVE-2026-137992 | libexpat through 2.11.0 contains a denial of service vulnera… | 7.5 | HIGH | Secondary(CNA) | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-139881 | libexpat 2.2.3 through 2.11.0 contains an insufficient entro… | 3.7 | LOW | Secondary(CNA) | `AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N/A:L` |
| CVE-2026-141595 | libexpat through 2.11.0 contains a denial of service vulnera… | 7.5 | HIGH | Secondary(CNA) | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-76641 | Expat through 2.8.3 contains an out-of-bounds read vulnerabi… | 7.5 | HIGH | Secondary(CNA) | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-76956 | In libexpat 2.8.2 and 2.8.3 before 2.8.4, misinterpretation … | 5.9 | MEDIUM | Secondary(CNA) | `AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-77214 | libexpat before commit 13c5f63 contains a heap buffer over-r… | 8.2 | HIGH | Secondary(CNA) | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:L` |
| CVE-2026-93990 | Expat before 2.8.5 fails to validate that a high surrogate i… | 7.5 | HIGH | Secondary(CNA) | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N` |
| CVE-2026-66046 | Expat through 2.8.3 contains a denial of service vulnerabili… | 7.5 | HIGH | Secondary(CNA) | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-65152 | NVIDIA GPU Display Driver for Linux contains a vulnerability… | 8.8 | HIGH | Secondary(CNA) | `AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |

- ベクタの読み方: `AV:N`＝ネットワーク経由で攻撃可、`AV:L`＝端末上での操作が必要、`AC:L/H`＝攻撃の難易度が低/高、`PR:N/L`＝権限不要/一般権限が必要、`S:C`＝影響が他領域へ波及。
- 同一CVEが複数のALASに含まれる場合（nodejs22/24/26、NVIDIA群）は1行にまとめています。

### ② OWASP Risk Rating（推定）

OWASP Risk Rating Methodology（OWASPのリスク評価手法）は「起きやすさ（尤度）×被害の大きさ（影響度）」を0〜9で評価します。**以下は公式値が存在しない私の推定値**で、CVSS v3.1ベクタ（攻撃経路・難易度・必要権限・C/I/A影響）から機械的に要因値へ換算し `owasp_rr.py` で算出しました（発見容易性=3、認知度=4、検知=8、動機=4、追跡可能性=7を固定。業務影響は環境依存のため採点せず、技術ベースのみ）。CVSS未採点のCVEは算出不可のため「未算出」です。

| CVE | 尤度（起きやすさ） | 影響度（技術面） | 総合（推定） |
|---|---|---|---|
| CVE-2026-139849 | 5.12 MEDIUM | 5.5 MEDIUM | **Medium** |
| CVE-2026-141996 | 5.12 MEDIUM | 5.5 MEDIUM | **Medium** |
| CVE-2026-141997 | 5.62 MEDIUM | 4.0 MEDIUM | **Medium** |
| CVE-2026-144348 | 5.12 MEDIUM | 2.75 LOW | **Low** |
| CVE-2026-129981 | 5.12 MEDIUM | 4.5 MEDIUM | **Medium** |
| CVE-2026-132045 | 5.12 MEDIUM | 3.5 MEDIUM | **Medium** |
| CVE-2026-135194 | 5.12 MEDIUM | 4.0 MEDIUM | **Medium** |
| CVE-2026-137987 | 5.62 MEDIUM | 4.0 MEDIUM | **Medium** |
| CVE-2026-139823 | 5.12 MEDIUM | 3.25 MEDIUM | **Medium** |
| CVE-2026-139829 | 5.62 MEDIUM | 4.0 MEDIUM | **Medium** |
| CVE-2026-139839 | 5.12 MEDIUM | 4.0 MEDIUM | **Medium** |
| CVE-2026-84947 | 5.12 MEDIUM | 3.0 MEDIUM | **Medium** |
| CVE-2026-138000 | 5.62 MEDIUM | 4.0 MEDIUM | **Medium** |
| CVE-2026-106165 | 5.12 MEDIUM | 4.0 MEDIUM | **Medium** |
| CVE-2026-121991 | 5.62 MEDIUM | 3.5 MEDIUM | **Medium** |
| CVE-2026-128881 | 5.12 MEDIUM | 3.5 MEDIUM | **Medium** |
| CVE-2026-130807 | 5.62 MEDIUM | 7.0 HIGH | **High** |
| CVE-2026-130902 | 未算出 | 未算出 | 未算出（CVSS未採点のためベクタ無し） |
| CVE-2026-135118 | 未算出 | 未算出 | 未算出（CVSS未採点のためベクタ無し） |
| CVE-2026-136280 | 5.12 MEDIUM | 3.5 MEDIUM | **Medium** |
| CVE-2026-137827 | 5.62 MEDIUM | 7.0 HIGH | **High** |
| CVE-2026-137884 | 5.12 MEDIUM | 4.0 MEDIUM | **Medium** |
| CVE-2026-138782 | 5.62 MEDIUM | 4.0 MEDIUM | **Medium** |
| CVE-2026-138785 | 5.12 MEDIUM | 4.0 MEDIUM | **Medium** |
| CVE-2026-140065 | 未算出 | 未算出 | 未算出（CVSS未採点のためベクタ無し） |
| CVE-2026-141404 | 5.62 MEDIUM | 4.0 MEDIUM | **Medium** |
| CVE-2026-58577 | 未算出 | 未算出 | 未算出（CVSS未採点のためベクタ無し） |
| CVE-2026-102633 | 5.12 MEDIUM | 4.0 MEDIUM | **Medium** |
| CVE-2026-113351 | 5.12 MEDIUM | 4.0 MEDIUM | **Medium** |
| CVE-2026-115506 | 5.62 MEDIUM | 4.0 MEDIUM | **Medium** |
| CVE-2026-117610 | 5.12 MEDIUM | 4.0 MEDIUM | **Medium** |
| CVE-2026-118370 | 5.12 MEDIUM | 4.0 MEDIUM | **Medium** |
| CVE-2026-124317 | 5.12 MEDIUM | 3.75 MEDIUM | **Medium** |
| CVE-2026-128241 | 3.88 MEDIUM | 4.0 MEDIUM | **Medium** |
| CVE-2026-137992 | 5.62 MEDIUM | 4.0 MEDIUM | **Medium** |
| CVE-2026-139881 | 5.12 MEDIUM | 3.5 MEDIUM | **Medium** |
| CVE-2026-141595 | 5.62 MEDIUM | 4.0 MEDIUM | **Medium** |
| CVE-2026-76641 | 5.62 MEDIUM | 4.0 MEDIUM | **Medium** |
| CVE-2026-76956 | 5.12 MEDIUM | 4.0 MEDIUM | **Medium** |
| CVE-2026-77214 | 5.62 MEDIUM | 5.0 MEDIUM | **Medium** |
| CVE-2026-93990 | 5.62 MEDIUM | 4.0 MEDIUM | **Medium** |
| CVE-2026-66046 | 5.62 MEDIUM | 4.0 MEDIUM | **Medium** |
| CVE-2026-65152 | 4.38 MEDIUM | 7.0 HIGH | **High** |

### ③ OWASP Top 10:2025 との対応

OWASP Top 10 は **Webアプリ向け** の分類です。NVDのCWE（弱点の種類の識別子）を、OWASP公式の各カテゴリページ（https://owasp.org/Top10/2025/）の Mapped CWEs と照合しました。載っていないものは「対象外」としています（無理に当てはめません）。

| CVE | CWE（NVD） | OWASP Top 10:2025 |
|---|---|---|
| CVE-2026-139849 | CWE-295 | CWE-295→A07:2025 Authentication Failures |
| CVE-2026-141996 | CWE-295 | CWE-295→A07:2025 Authentication Failures |
| CVE-2026-141997 | CWE-248,CWE-617 | CWE-248→A10:2025 Mishandling of Exceptional Conditions |
| CVE-2026-144348 | CWE-522 | CWE-522→A06:2025 Insecure Design |
| CVE-2026-129981 | CWE-345,CWE-524 | CWE-345→A08:2025 Software or Data Integrity Failures |
| CVE-2026-132045 | CWE-1333 | 対象外（CWE-1333は対応表に無し） |
| CVE-2026-135194 | CWE-248 | CWE-248→A10:2025 Mishandling of Exceptional Conditions |
| CVE-2026-137987 | CWE-400 | 対象外（CWE-400は対応表に無し） |
| CVE-2026-139823 | CWE-346,CWE-524 | CWE-346→A07:2025 Authentication Failures |
| CVE-2026-139829 | CWE-248 | CWE-248→A10:2025 Mishandling of Exceptional Conditions |
| CVE-2026-139839 | CWE-200,CWE-524 | CWE-200→A01:2025 Broken Access Control |
| CVE-2026-84947 | CWE-20,CWE-248 | CWE-20→A05:2025 Injection; CWE-248→A10:2025 Mishandling of Exceptional Conditions |
| CVE-2026-138000 | CWE-248 | CWE-248→A10:2025 Mishandling of Exceptional Conditions |
| CVE-2026-106165 | CWE-367,CWE-820 | 対象外（CWE-367/CWE-820は対応表に無し） |
| CVE-2026-121991 | CWE-295,CWE-416 | CWE-295→A07:2025 Authentication Failures |
| CVE-2026-128881 | CWE-366 | 対象外（CWE-366は対応表に無し） |
| CVE-2026-130807 | CWE-416 | 対象外（CWE-416は対応表に無し） |
| CVE-2026-130902 | CWE-363 | 対象外（CWE-363は対応表に無し） |
| CVE-2026-135118 | CWE-863 | CWE-863→A01:2025 Broken Access Control |
| CVE-2026-136280 | CWE-416 | 対象外（CWE-416は対応表に無し） |
| CVE-2026-137827 | CWE-820 | 対象外（CWE-820は対応表に無し） |
| CVE-2026-137884 | CWE-416 | 対象外（CWE-416は対応表に無し） |
| CVE-2026-138782 | CWE-476 | CWE-476→A10:2025 Mishandling of Exceptional Conditions |
| CVE-2026-138785 | CWE-366 | 対象外（CWE-366は対応表に無し） |
| CVE-2026-140065 | CWE-295 | CWE-295→A07:2025 Authentication Failures |
| CVE-2026-141404 | CWE-617 | 対象外（CWE-617は対応表に無し） |
| CVE-2026-58577 | CWE-459 | 対象外（CWE-459は対応表に無し） |
| CVE-2026-102633 | CWE-190 | 対象外（CWE-190は対応表に無し） |
| CVE-2026-113351 | CWE-909 | 対象外（CWE-909は対応表に無し） |
| CVE-2026-115506 | CWE-776 | CWE-776→A02:2025 Security Misconfiguration |
| CVE-2026-117610 | CWE-476 | CWE-476→A10:2025 Mishandling of Exceptional Conditions |
| CVE-2026-118370 | CWE-190 | 対象外（CWE-190は対応表に無し） |
| CVE-2026-124317 | CWE-126 | 対象外（CWE-126は対応表に無し） |
| CVE-2026-128241 | CWE-59 | CWE-59→A01:2025 Broken Access Control |
| CVE-2026-137992 | CWE-407 | 対象外（CWE-407は対応表に無し） |
| CVE-2026-139881 | CWE-331 | CWE-331→A04:2025 Cryptographic Failures |
| CVE-2026-141595 | CWE-407 | 対象外（CWE-407は対応表に無し） |
| CVE-2026-76641 | CWE-125 | 対象外（CWE-125は対応表に無し） |
| CVE-2026-76956 | CWE-394 | CWE-394→A10:2025 Mishandling of Exceptional Conditions |
| CVE-2026-77214 | CWE-125 | 対象外（CWE-125は対応表に無し） |
| CVE-2026-93990 | CWE-176 | 対象外（CWE-176は対応表に無し） |
| CVE-2026-66046 | CWE-407 | 対象外（CWE-407は対応表に無し） |
| CVE-2026-65152 | CWE-863 | CWE-863→A01:2025 Broken Access Control |

### 今週の優先度（所見）

1. **Apache HTTP Server（ALAS2023-2026-3618）が最優先。** mod_ssl の CVE-2026-130807 と mod_http2 の CVE-2026-137827 は CVSS 9.8 CRITICAL（Secondary/CNA=Apache側の採点、推定OWASP High）。認証不要でネットワークから、メモリ破壊によるクラッシュ・任意コード実行の可能性があります。httpd を外部公開しているなら、できるだけ早く更新してください。
2. 次点: expat（XML解析）・undici（Node.js同梱）のDoS系（CVSS 7.5前後）。XMLや外部HTTP応答を処理するサービスで影響します。
3. NVIDIA群（CVE-2026-65152、CVSS 8.8、ローカル権限が前提・GPU搭載環境のみ）は、GPU環境を持たなければ対象外です。
4. 注意: これらCVE-2026-1xxxxx 等の採点はいずれもCNA（Secondary）値で、NVD本採点（Primary）ではありません。今後NVDが再評価して変わる可能性があります。

> 📚 出典: NVD API（https://nvd.nist.gov/）、ALAS（https://alas.aws.amazon.com/AL2023/）、OWASP Risk Rating Methodology（https://owasp.org/www-community/OWASP_Risk_Rating_Methodology）、OWASP Top 10:2025（https://owasp.org/Top10/2025/）

---

## その他

- Medium: 5件 / Low: 1件（件数のみ記録）

---

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
