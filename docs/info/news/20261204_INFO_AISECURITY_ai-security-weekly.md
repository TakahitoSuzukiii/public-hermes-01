作成日: 2026-12-04 / STATUS: INFO / TOPIC: AISECURITY / 対象期間: 2026-11-27〜2026-12-04

# AI・AIエージェント セキュリティ週次ウォッチ（2026-12-04）

## 📌 今週のハイライト
- 「悪用が確認されている（KEV）」AI関連の脆弱性は今週**0件**（取得時点）。
- 最大の動きは **Langflow OSS（IBM配布。AIエージェント／ワークフロー構築ツール）に20件超のCVEが一斉公開**されたこと。最も重いのは「ログイン済みユーザーによる任意コード実行（CVSS 9.9）」と「**認証なしで任意コード実行（CVE-2026-120068、CVSS 8.1）**」。修正版は 1.13.1。
- **MCP（Model Context Protocol＝AIと外部ツールをつなぐ共通規格）サーバ**の脆弱性が引き続き多数。プロンプトインジェクション（AIに悪意ある指示を読ませて操る攻撃）経由で悪用される型が目立つ。
- Microsoft Copilot にSSRF（サーバが内部へ勝手に通信させられる欠陥）、CVSS 9.6。
- 前週（11/26号）からの続報: Jupyter MCP Server の管理ルート問題に新CVE（CVE-2026-137189）が追加。
- NVDで「AIキーワード」に誤ヒットした102件は除外済み。

## 🚨 まず見る（悪用確認・緊急）
**KEV（悪用確認済み）: 今週は該当なし。** 以下は「認証不要・遠隔・高スコア」と、影響の大きい案件。

### 1. Langflow OSS（IBM）— 認証なしで任意コード実行（CVE-2026-120068）
- 製品: Langflow OSS 1.0.0〜1.13.0。
- 条件: インターネット等から到達できるサーバで、公開フロー（public flow）のビルド機能が使える状態。
- 攻撃者にできること: ログイン不要でサーバ上の任意コード実行（認可チェック欠落）。
- CVSS: 8.1 HIGH（3.1。NVD掲載、状態「分析中」のため発行元CNA採点とみられる）。
- OWASP Risk Rating（推定・技術面のみ）: 尤度 HIGH × 影響 HIGH ⇒ Critical。Top10:2025: A01 Broken Access Control 相当（筆者の見立て）。
- 対処: **1.13.1 へ更新**（IBMセキュリティ情報より。回避策の記載なしと報じられている）。暫定策は外部公開の停止・前段で認証。
- 補足: 同じ範囲で「ログイン済みユーザー」向けのRCE（コード実行）が多数。CVE-2026-115550・115555（CVSS 9.9 CRITICAL、3.1、サンドボックス脱出／任意モジュール読込）。

### 2. Jupyter MCP Server — 管理ルートの接続元チェック不備（CVE-2026-137189）
- 条件: 2.1.3 未満。リクエストのホスト名を見て許可判定しており、実際の接続元を見ていない（CWE-346）。
- 攻撃者にできること: 認証なしで `/api/connect` `/api/stop` 等の管理機能に到達。
- CVSS: 9.3 CRITICAL（4.0、NVD掲載、状態「Received」＝NVD未精査、CNA採点）。
- OWASP Risk（推定）: 尤度 HIGH × 影響 HIGH ⇒ Critical。Top10:2025: A01（筆者の見立て）。
- 対処: **2.1.3 以上へ更新**。

### 3. ARTEX — 管理画面のパスワード総当たり（CVE-2026-140365）
- 条件: 0.4.0〜0.5.1未満。ログインに回数制限・ロックアウトがなく、8文字パスワードを許容。ネットワークに公開されている場合。
- 攻撃者にできること: 認証なしで管理者アカウントを推測し、タスク・ファイル、保存されたLLM APIキーを奪取。
- CVSS: 9.2 CRITICAL（4.0、NVD掲載、CNA採点）。OWASP Risk（推定）: 尤度 HIGH × 影響 HIGH ⇒ Critical。Top10:2025: A07 Authentication Failures。
- 対処: **0.5.1 以上へ更新**。暫定策は外部非公開・強いパスワード。

### 4. AIDB（EDB）MCPエンドポイント — 認証の回避（CVE-2026-141488）
- 条件: AIDB 7.7.0〜7.8.0。DB側 pg_hba.conf（接続認証設定）の方式によっては、ローカルソケット経由の接続が認証なしで通る（CWE-305）。
- 攻撃者にできること: 認証なしでMCP経由のDB操作。CVSS 9.2 CRITICAL（4.0、NVD掲載、CNA採点）。OWASP Risk（推定）: 尤度 MEDIUM〜HIGH × 影響 HIGH ⇒ High〜Critical。Top10:2025: A07。
- 対処: ベンダー情報を確認し修正版へ更新。pg_hba.conf で `trust` 等の方式を使わない。

## 🛠 AI基盤・ツールの脆弱性（CVE/GHSA）
（CVSSは取得時点のNVD／GitHub掲載値。「4.0」は CVSS 4.0、他は 3.1。両版は数値を直接比較できません。OWASP Riskは技術面のみの推定）

1. **Microsoft Copilot SSRF（CVE-2026-118743）**: CVSS 9.6 CRITICAL（3.1、NVD）。認可済みユーザーがネットワーク経由で権限昇格。OWASP Risk: 尤度 MEDIUM × 影響 HIGH ⇒ High。Top10:2025: A01（SSRFはA01に含まれる）。クラウド側サービスのためMicrosoftの公式情報を確認。
2. **Langflow 認証済みRCE群（CVE-2026-128867／120069／120601／122088／127065／120078）**: いずれも CVSS 8.8 HIGH（3.1、NVD）。MCPツール呼び出し経路、ASTフィルタ（コード検査）の回避、コマンドインジェクション等。ログイン済みなら任意コード実行。OWASP Risk: 尤度 MEDIUM × 影響 HIGH ⇒ High。Top10:2025: A05 Injection（筆者の見立て）。対処: 1.13.1。
3. **Langflow 情報漏えい系（CVE-2026-120038／120079／120598／127061／128866／115549 ほか）**: CVSS 6.5〜7.5。例: 攻撃者指定の OpenAI base_url へ**サーバのAPIキーが送信される**（120038）、jq式でサーバ環境変数が漏れる（120079）。CVE-2026-127066 は**認証なし**で他人のフローを実行可（6.5、エージェント間探索エンドポイント）。OWASP Risk: High〜Medium。対処: 1.13.1。
4. **n8n（ワークフロー自動化）CVE-2026-137957／137959**: CVSS 8.2 HIGH（3.1）。Webhook等の入力からパストラバーサル（相対パスで意図しない資源へ到達）／他人の認証情報IDでワークフローを有効化。修正版: 1.123.96、2.47.6、2.48.3、3.2.2。OWASP Risk: 尤度 MEDIUM × 影響 HIGH ⇒ High。Top10:2025: A01。
5. **n8n エージェント関連（CVE-2026-142024／142025）**: CVSS 6.5（旧CVSS 2.0系ベクタ、NVD状態「Deferred」＝正式採点でない可能性）。2.50.5以下。HITL（人の承認）再開処理の認可欠落／TOCTOU（確認後に状態が変わる競合）。OWASP Risk: Medium。修正版は公式で確認。
6. **markdownify-mcp（CVE-2026-140424）**: CVSS 8.7 HIGH（4.0、CNA採点）。1.2.0未満。許可ディレクトリの判定が前方一致のため、似た名前の兄弟ディレクトリのファイルを読める。**プロンプトインジェクション経由でも悪用可**。対処: 1.2.0以上。Top10:2025: A01。
7. **pluggedin-app（CVE-2026-137186）**: CVSS 8.7 HIGH（4.0）。4.0.0未満。ログイン済みユーザーがMCPサーバ追加時にシェル文字を混ぜてコマンド実行。対処: 4.0.0以上。Top10:2025: A05。
8. **Bagel (bagel-mcp) CVE-2026-138028／138027**: CVSS 7.7 HIGH（4.0）。2.5.5未満。プロンプトインジェクションで rsync オプション注入や、DuckDB SQL経由のファイル読み書きが可能。対処: 2.5.5以上。
9. **gemini-mcp-tool（CVE-2026-142216）**: CVSS 7.7 HIGH（4.0）。1.1.8以下。`--yolo`（確認なし実行モード）等のオプションをプロンプトインジェクションで注入できる。修正版の有無はリポジトリで確認（latest.jsonに修正版の記載なし）。
10. **mcp-server-kubernetes（CVE-2026-102735）**: CVSS 7.5 HIGH（3.1）。4.0.8未満。SSE通信のHostヘッダ未検証でDNSリバインディング（名前解決の偽装でローカルサービスに到達）に脆弱。対処: 4.0.8以上。
11. **claude-code-templates の Claude APIプロキシ（CVE-2026-139894）**: 7.5（旧CVSS 2.0系、Deferred）。1.29.6以下で認証欠落、遠隔から利用可能。修正版はリポジトリ確認。
12. **その他（簡記）**: PowerShell MCP 0.5.3未満は認証情報がプロセス引数に平文で載る（CVE-2026-137184、7.8）。mcp-video-analyzer は 0.10.1未満でSSRF（CVE-2026-138033、7.0）。greptimedb-mcp-server は 0.6.2未満で読み取り専用モード回避（CVE-2026-144452、6.8）。KiCad MCP Pro は指定外ディレクトリへ書き込み（GHSA-wfmg-598x-58c5、CVE-2026-141546、5.0 medium）。

※ 関連が薄い Linux カーネルの1件（CVE-2026-139219。AI語に誤ヒット）は除外。上記の除外102件と合わせて「誤ヒット除外」。

> 第三者製のツールを導入する際は、**導入前に信頼性チェック（コード目視・作者・ライセンス・Star数）を**。本稿のlatest.jsonにはStar数・ライセンス等の値がないため「不明」としています。

## 🧠 AI特有の攻撃・インシデント（報道・公式）
今週発表日が確認できた新規の大型インシデントは、検索では確認できませんでした。背景理解に役立つ既存の公式／準公式資料を挙げます（今週の新情報ではありません）。
- Microsoft Security Blog「When prompts become shells」（2026-05-07）: AIエージェント基盤でのプロンプトインジェクション→RCEの解説。https://www.microsoft.com/en-us/security/blog/2026/05/07/prompts-become-shells-rce-vulnerabilities-ai-agent-frameworks/
- Microsoft Learn「Rug-Pull Attack」: 承認後にMCPツール定義が書き換えられる攻撃。https://learn.microsoft.com/en-us/security/zero-trust/catalog-ai-attack-techniques/rug-pull-attack
- Cloud Security Alliance「MCP Security Crisis」（2026-05-04）: MCP設定ファイル改ざん経由のコード実行。https://labs.cloudsecurityalliance.org/research/csa-research-note-mcp-security-crisis-20260504-csa-styled/
- Langflow 1.13.1 の件（2026-12頃）: 29件のCVEが修正されたと解説記事が報告（Rescana）。https://www.rescana.com/post/langflow-oss-1-13-1-fixes-29-cves-including-unauthenticated-rce-cve-2026-120068-update-now
- 筆者の見立て: 今週のMCP関連CVEの共通点は「LLMが読む外部データ経由で、ツール引数にオプションやパスを混入される」型。ツール側で入力検証と許可範囲の強制が必須。

## 🇯🇵 国内の公的機関の動き
今週は該当なし（IPA・JPCERT/CC のフィードにAI関連の新着なし）。

## 📚 OWASP GenAI の更新
今週は更新なし（LLM Top10 リポジトリのコミットなし）。

## ✅ 今週のやること（筆者の提案）
※ 該当製品を使っている場合のみ対応してください。
1. **Langflow を使っている場合**: 1.13.1 へ更新。更新までは外部公開を止め、公開フロー機能を使わない。
2. **n8n・ARTEX・各MCPサーバを使っている場合**: 本文の修正版へ更新。
3. MCPサーバを**localhost限定でバインド**し、Hostヘッダ／Origin検証を有効にする。
4. AIエージェントのツールに渡す引数（パス・コマンドオプション）を許可リスト方式で検証し、`--yolo` のような確認省略オプションを通さない。
5. LLM連携のAPIキーをサーバ側に置く構成では、接続先URL（base_url）を利用者に任意指定させない。

## ℹ この記事の見方
- 取得方法: NVD・GitHub Advisory・CISA KEV・IPA・JPCERT/CC・OWASP リポジトリの公式API／フィードを自動収集（21情報源、失敗0）。補助でWeb検索。
- 数値は2026-12-04時点の値で、NVDの状態が「分析中／未精査」のものは今後変わり得ます。CVSS（深刻度の共通指標）とOWASP Risk Rating（尤度×影響、0〜9尺度、技術面のみの推定）は意味が異なり、単純比較できません。
- 取得できなかった情報源: なし。

## 出典
- https://nvd.nist.gov/vuln/detail/CVE-2026-120068 （ほか本文記載の各CVEページ）
- https://services.nvd.nist.gov/rest/json/cves/2.0
- https://github.com/advisories/GHSA-wfmg-598x-58c5
- https://www.ibm.com/support/pages/security-bulletin-langflow-oss-affected-multiple-vulnerabilities-2
- https://brandefense.io/security-news/langflow-critical-vulnerabilities-fix-1-13-0/
- https://www.rescana.com/post/langflow-oss-1-13-1-fixes-29-cves-including-unauthenticated-rce-cve-2026-120068-update-now
- 「AIキーワードのCVE取得」補助: https://axis-intelligence.com/research/ai-model-vulnerability-tracker/

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
