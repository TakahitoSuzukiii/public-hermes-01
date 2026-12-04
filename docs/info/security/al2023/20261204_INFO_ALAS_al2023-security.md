# AL2023 セキュリティアドバイザリ週次レポート（2026-12-04）

作成日: 2026-12-04 / STATUS: INFO / TOPIC: ALAS / 対象: Critical+Important

> ALAS（Amazon Linux Security Advisory、Amazon Linux セキュリティ勧告）は、AWS が提供する Amazon Linux 2023（AL2023）向けのセキュリティ情報です。本レポートは AWS 公式 ALAS RSS フィードを情報収集目的で監視した結果です。

## 今週の新規アドバイザリ件数（重大度別）

| 重大度 | 件数 |
|---|---|
| Critical | 3 |
| Important | 2 |
| Medium | 2 |
| Low | 0 |

対象期間: 2026-11-21 〜 2026-12-04（Critical+Important 計5件、`reportableTruncated=false`＝全件取得済み）。Medium/Low は件数のみ記録します。

---

## 注目アドバイザリ（重大度順）

### 1. ALAS2023-2026-3538（[リンク](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3538.html)） — Critical
- **対象パッケージ:** kernel6.18（Linux カーネル 6.18 系）
- **関連 CVE:** 309件（例: CVE-2026-100080, CVE-2026-100081, CVE-2026-80738 ほか。全一覧は上記リンク参照）
- **概要:** Linux カーネルの多数の修正をまとめた大型アドバイザリ。代表例は xen-netback（Xen仮想環境のネットワーク機能）の統計情報読み出し時の use-after-free（解放済みメモリの再利用）、BPF（カーネル内で動く小さなプログラム機構）の syncookie 関連の状態チェック順序の修正など。

### 2. ALAS2023-2026-3539 / ALAS2023-2026-3540 — Critical
- **対象パッケージ:** kernel6.12 / kernel（それぞれ別カーネル系統。内容は同一）
- **関連 CVE:** CVE-2026-99362, CVE-2026-99676
- **概要:** CVE-2026-99362 は NFS サーバ（nfsd、ネットワークファイル共有）が NFSv4.1 以降の SEQUENCE 応答をキャッシュする際のヒープ領域外書き込み（確保範囲を超えた書き込み）。NFSクライアントから細工されると DoS（サービス停止）やメモリ破壊に至り得ます。CVE-2026-99676 はソケットの参照カウント順序の修正。
- リンク: [3539](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3539.html) / [3540](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3540.html)

### 3. ALAS2023-2026-3524（[リンク](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3524.html)） — Important
- **対象パッケージ:** valkey（Redis互換のインメモリDB）
- **関連 CVE:** CVE-2026-136156
- **概要:** クラスタモードで PUBLISH/SPUBLISH のメッセージ長が 4GiB を超えると長さが切り詰められ、小さすぎるバッファに全データがコピーされてヒープオーバーフローが起きます（修正版: 7.2.15 / 8.0.12 / 8.1.11 / 9.0.7 / 9.1.3）。

### 4. ALAS2023-2026-3512（[リンク](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3512.html)） — Important
- **対象パッケージ:** amazon-ssm-agent（EC2等をリモート管理するエージェント）
- **関連 CVE:** CVE-2026-78659
- **概要:** HTTP/2 サーバで、クライアントが大量の「Trailer」ヘッダ項目を宣言すると、ヘッダ数・サイズの上限を回避してメモリを過剰消費させられる問題（DoS）。

### 対処方法
`sudo dnf check-release-update` で更新有無を確認し、`sudo dnf update <パッケージ名>`（kernel系は更新後に再起動が必要）で適用します。**sudo（管理者権限）が必要なため、本タスクでは実行していません**。適用は管理者権限を持つ方が、各ALASページ記載の手順で実施してください。

---

## 🎯 CVSS・OWASPスコア

> 📌 上の「Critical / Important」は **Amazon Linux 独自の重大度ラベル** で、CVSS（Common Vulnerability Scoring System、脆弱性の深刻度を0.0〜10.0で表す国際基準）とは **別物** です。CVSSは **v3.1** で、NVD（米国の脆弱性DB）から取得しました。出所が *Secondary* のものは **NVD自身の採点ではなく、CNA（CVE採番機関＝発行元）の採点** です。NVDの審査状況は全件「未審査（Awaiting Analysis / Received）」で、Primary（NVD採点）はまだありません。

### ① CVSS v3.1（公式値・すべてSecondary）

| CVE | 概要 | CVSS v3.1 | 深刻度 | 出所 | ベクタ |
|---|---|---|---|---|---|
| CVE-2026-78659 | HTTP/2 Trailerヘッダによるメモリ過剰消費（DoS） | **7.5** | HIGH | Secondary（CNA） | `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| CVE-2026-136156 | Valkey クラスタバスのヒープオーバーフロー | **8.8** | HIGH | Secondary（CNA） | `AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-99362 | nfsd 応答キャッシュのヒープ領域外書き込み | **9.8** | CRITICAL | Secondary（CNA） | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-99676 | ソケット参照カウント順序の不備 | **9.8** | CRITICAL | Secondary（CNA） | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CVE-2026-100081（kernel6.18 代表） | xen-netback のマルチキャスト一覧解放の遅延 | **7.8** | HIGH | Secondary（CNA） | `AV:L/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| CVE-2026-80738（kernel6.18 代表） | BPF syncookie の状態チェック順序 | **7.3** | HIGH | Secondary（CNA） | `AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:L` |
| CVE-2026-100080（kernel6.18 代表） | xen-netback 統計読み出し時の UAF | **未取得**（NVDにスコア未掲載） | — | — | — |

- kernel6.18 の残り約300件のCVEは個別採点せず、代表3件のみ取得しました（取得範囲の制約。残りは「未取得」扱い）。
- `AV:N`＝ネットワーク経由で攻撃可、`AV:L`＝端末上での操作が必要、`PR:N/L`＝権限不要/一般権限が必要。
- 実際に悪用されているかは今回の範囲では確認していません（CVE-2026-78659/136156 は CISA の SSVC 評価で exploitation=none＝悪用未確認）。

### ② OWASP Risk Rating（推定）

OWASP Risk Rating Methodology（尤度＝起きやすさ × 影響度＝被害の大きさ、0〜9尺度）による **私の推定値**（公式値ではありません）。業務影響は環境依存のため採点せず技術面のみです。算出は `owasp_rr.py` を使用。

| CVE | 尤度 | 影響度 | 総合（推定） | 根拠 |
|---|---|---|---|---|
| CVE-2026-78659 | 6.38 HIGH | 4.25 MEDIUM | **High** | 認証不要で遠隔から容易に悪用可。被害は可用性（停止）中心 |
| CVE-2026-136156 | 4.38 MEDIUM | 7.0 HIGH | **High** | クラスタ参加権限が前提で尤度は中程度。成功時は全面的な被害 |
| CVE-2026-99362 | 4.25 MEDIUM | 6.25 HIGH | **High** | NFSサービス公開が前提（環境依存）。NVD側は認証不要としている |
| CVE-2026-99676 | 3.88 MEDIUM | 6.25 HIGH | **High** | 詳細不明のため保守的に推定。カーネル内の不具合で被害は大 |
| CVE-2026-100081 / 80738 | 3.88 MEDIUM | 6.0 HIGH | **High** | ローカル権限が前提のため尤度は中程度。権限昇格等の被害は大 |

### ③ OWASP Top 10:2025 との対応

OWASP Top 10 は **Webアプリ向け** の分類です。

| CVE | CWE（弱点の種類） | OWASP Top 10:2025 |
|---|---|---|
| CVE-2026-78659 | CWE-405（非対称なリソース消費） | 公式対応表での該当は未確認（無理に当てはめない） |
| CVE-2026-136156 | CWE-122（ヒープオーバーフロー） | 対象外（Webアプリ向け分類のため） |
| CVE-2026-99362 / 99676 / 100080 / 100081 / 80738 | NVD未付与 | 対象外（カーネルの不具合でWebアプリ向け分類に該当しないため） |

### ④ 今週の優先度（所見）
1. **カーネル更新（ALAS-3538/3539/3540）を最優先。** CVE-2026-99362（CVSS 9.8 / OWASP推定 High）は NFSサーバを使っている環境で特に重要。NFSを使わない環境でも、約300件を含む3538は一括更新の価値が大きいです。
2. **Valkey（CVSS 8.8）:** クラスタモードを使っている場合のみ影響。単体構成なら優先度は下がります。
3. **amazon-ssm-agent（CVSS 7.5）:** DoS中心。通常の更新サイクルで可。
4. なお、CVSS 9.8 はCNA（Linuxカーネル側）の採点で、NVDによる再評価で変わる可能性があります。

> 📚 出典: NVD API（https://nvd.nist.gov/）、各ALASページ（上記リンク）、OWASP Risk Rating Methodology（https://owasp.org/www-community/OWASP_Risk_Rating_Methodology）、OWASP Top 10:2025（https://owasp.org/Top10/2025/）

---

## その他
- Medium: 2件 / Low: 0件（件数のみ記録）
- 一覧の切り詰め: なし

---

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
