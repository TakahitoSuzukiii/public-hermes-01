作成日: 2026-12-18 / STATUS: INFO / TOPIC: AISECURITY / 対象期間: 2026-12-11〜2026-12-18

# AI・AIエージェント セキュリティ週次ウォッチ（2026-12-18）

## 📌 今週のハイライト
- 「悪用が確認されている（KEV＝CISAの悪用確認済み脆弱性リスト）」AI関連は今週**0件**（取得時点）。
- **IBM版 Langflow OSS（AIワークフロー構築ツール）に、12/17付で約30件のCVEが一斉公開**。多くはコード実行（CVSS 3.1: 8.8）。IBMのセキュリティ告知は 1.13.2 への更新を推奨。
- **AIエージェント用ペンテストツール「ARTEX」「Agentica」**でプロンプトインジェクション（AIに外部文書内の悪意ある指示を実行させる攻撃）から、認可回避・コマンド実行・サンドボックス脱出に至る欠陥（CVSS 9.8／9.6／9.3）。
- **CircleCI MCP Server**（MCP＝Model Context Protocol、AIと外部ツールをつなぐ共通規格）に、認証なしで使えてしまう重大度 critical の欠陥（GitHub採点、数値は未採点）。
- 国内: JPCERT/CC が「攻撃者によるAIリソースの悪用」「AI悪用攻撃インフラの追跡」を公開。
- NVDの「AIキーワード」検索の誤ヒット64件は除外済み。

## 🚨 まず見る（悪用確認・緊急）
**KEV（悪用確認済み）: 今週は該当なし。** 以下は「認証不要・遠隔・CVSS9以上」を中心にした案件。NVDの状態が Deferred/Received のものは、CVSSは発行元（CNA）の採点とみられる。

### 1. ARTEX（AIエージェント型セキュリティ診断ツール）— 2件のCritical
- 製品: BaaRai ARTEX（0.7.1 未満）。
- **CVE-2026-151925（CVSS 3.1: 9.8 CRITICAL）**: 計画役のAIエージェントが自分の作業範囲を勝手に広げられる認可回避（CWE-863）。プロンプトインジェクションで別の会社のデータを一覧・参照させ得る。
- **CVE-2026-151911（CVSS 3.1: 9.6 CRITICAL、要ユーザ操作）**: 診断対象の悪意あるWebサイトが、取得内容に命令を埋め込み、パネル用コンテナ内でシェルコマンドを実行させられる。他の診断案件の認証情報が読めるおそれ。
- 関連: CVE-2026-151927（CVSS 4.0: 8.7、実行器が root 権限）、CVE-2026-151900（4.0: 8.2、ホスト名にシークレットを埋め込む情報流出）、CVE-2026-151907（4.0: 8.7、Markdown画像経由の流出、0.7.2未満）。
- 対処: **0.7.1 以降（一部は 0.7.2 以降）へ更新**。暫定策は、信頼できない対象を診断させない・コンテナの権限を落とす。
- OWASP Risk Rating（推定・技術面のみ）: 尤度 HIGH × 影響 HIGH ⇒ Critical。LLM Top10: LLM01 Prompt Injection／LLM06 Excessive Agency（過剰な権限）に近い（筆者の見立て）。

### 2. Agentica — サンドボックス脱出（CVE-2026-154724）
- 製品: Agentica（1.6.6 未満）。CVSS 4.0: 9.3 CRITICAL（NVDは Received＝CNA採点とみられる）。ローカル攻撃（AV:L）で認証権限は低。
- 条件: サンドボックス内でコマンドを実行できる状態。
- できること: 入れ子の git リポジトリに `core.fsmonitor` を仕込み、ホスト側の `git status` 実行時に任意コマンドが動く。プロンプトインジェクションで仕込ませる経路も成立し得る。
- 対処: **1.6.6 以降へ更新**。OWASP Risk（推定）: 尤度 MEDIUM × 影響 HIGH ⇒ High。

### 3. CircleCI MCP Server — 認証なしでリモート転送が利用可能（CVE-2026-95858）
- 製品: npm `@circleci/mcp-server-circleci`。GitHub重大度 critical（数値未採点）。
- 条件: リモート転送（HTTP）で動かし、リクエスト認証を無効にしている場合。Host/Origin の検証を迂回できる。
- できること: ブラウザ以外のクライアントが認証なしでツールを呼び出せる。
- 同時公開: CVE-2026-95857（パストラバーサル／任意ファイル書き込み、CVSS 8.8 HIGH）。
- 対処: 修正版は前週の記載（0.19.1 以降）を確認のうえ更新。暫定策はリモート転送を使わず、認証を有効にする。
- OWASP Risk（推定）: 尤度 HIGH × 影響 HIGH ⇒ Critical。Top10:2025: A07 Authentication Failures 相当（筆者の見立て）。

## 🛠 AI基盤・ツールの脆弱性（CVE/GHSA）
CVSSは取得時点の値。3.1と4.0は数値を比較できない。OWASP Riskは技術面のみの推定。

1. **Langflow OSS（IBM版）— 約30件を一括公開（例: CVE-2026-128863、-132158、-132160、-132168、-132171、-134532、-136205、-136634、-136636、-136662、-136664、-137608ほか）**
   - 大半は CVSS 3.1: 8.8 HIGH。ログイン済みの利用者が任意コードを実行（コード生成の制御不備、AST＝構文木サンドボックス回避、カスタムコンポーネント、webhook等）。NVD状態は分析中。OWASP Risk: HIGH×HIGH ⇒ Critical（推定）。Top10:2025 A05 Injection／A01 相当。
   - 認証不要・遠隔: CVE-2026-132193（8.1、webhookの認証欠落でフロー所有者の権限で実行）、CVE-2026-132164（8.6、SSRF＝サーバに内部へ通信させる欠陥）、CVE-2026-140345（8.2）、CVE-2026-127059／-136646（7.5、情報漏えい）、CVE-2026-141292（7.5、DoS）。
   - 対処: IBMの告知は **1.13.2 へ更新**を推奨。ただし今回のCVEは「〜1.13.3／1.13.4」までが対象と記載されたものもあり、**最新の修正版はIBMの各告知で要確認（本記事では不明）**。IBMは「暫定回避策なし」とし、SSRF保護（`LANGFLOW_SSRF_PROTECTION_ENABLED=true`）の有効化と許可ホストの最小化を要件に挙げている。
2. **miniOrange Secure MCP Server（CVE-2026-148796）** — CSRF（利用者に細工リンクを踏ませ操作を実行させる）。CVSS 3.1: 8.8、要ユーザ操作、1.5.13 未満→更新。Top10:2025 A01 相当。
3. **gptme（CVE-2026-149833）** — シェルツールの自動承認フックを bash の `${var@P}` 変換で回避。プロンプトインジェクションで確認なしにコマンド実行。CVSS 4.0: 7.7。**0.39.0 へ更新**。LLM06相当。
4. **vLLM（推論サーバ）** — CVE-2026-151508（CVSS 4.0: 8.7、認証不要のDoS、0.17.1〜0.34.0未満。**0.34.0 で修正**）。GHSA-v267-gpq6-pvhv／CVE-2026-59719（巨大画像でメモリ枯渇、GitHub重大度 high・数値未採点）、CVE-2026-59718（6.5）。修正版は各GHSA参照（不明）。
5. **ARTEX-Ultra（CVE-2026-152984）** — 取得コンテンツの検査（正規表現6個）を回避し、間接プロンプトインジェクションでシェル実行。CVSS 3.1: 8.8。修正版は不明（commit e71b3b3 まで）。
6. **Braintrust（CVE-2026-85273 / GHSA-h8xp-g5cq-35xw）** — Claude Agent SDK連携でAPIキーがトレースのメタデータに記録される。CVSS 3.1: 7.7。条件: 0.4.0〜3.23.1 で `apiKey` オプションを使用。**3.23.1 より新しい版へ更新**し、記録済みキーは失効・再発行。LLM02 機微情報の漏えいに相当。
7. **Spring Tools（CVE-2026-123885）** — ライブ情報モードでJMX経由のRCE。CVSS 3.1: 7.8（ローカル、要操作）。Eclipse／VS Code／Cursor等が対象、Claude Code拡張は対象外と記載。
8. **OpenLore（CVE-2026-87001）** — LLM由来の値で仕様書生成の書き込み先が操作できるパストラバーサル。CVSS（GitHub）: 4.7。
9. **Zed エディタ（GHSA-fg2v-xgf3-rxqp）** — `zed://agent` URLスキームでエージェントへのプロンプトを隠せる。12/16公開、**1.33.0 で修正**と報じられた（CVSS等は未確認）。

**除外:** NVDのAIキーワード検索の誤ヒット64件を除外。加えて関連の薄い Linux カーネルTLSの件（CVE-2026-145930）も除外。紙幅の都合で中〜低スコアの一部は省略。

## 🧠 AI特有の攻撃・インシデント（報道・公式）
1. **Alibaba Cloud公式CLIがAIエージェントへ「逆プロンプトインジェクション」** — 12/1、開発者がエージェント経由でCLIを高頻度に実行した際、エラー出力に「分析プロキシのため認証情報の証明ペイロードが必要」といった、AIに向けた偽の指示文が含まれていたと報告。ツールの出力すら「信頼できない入力」として扱う必要を示す事例。出典: CSA Lab Space ほか（要約は筆者。一次の公式見解は未確認）。
2. **コーディングエージェントへの間接プロンプトインジェクション研究** — 12/17付の報道・論文紹介（arXiv 2612.26127「委任こそが攻撃面」）。システムプロンプトに一文を足すだけで被害が最大90%減ったとされるが、数値は報道ベースで筆者は論文本文を未確認。
3. **偽MCPサーバ・偽スキルの継続** — 12/1付の解説でも、postmark-mcp事件（2025年9月、正規を装うnpmパッケージがメールを密かにBCC送信）が「悪意あるMCPサーバ」の代表例として整理されている。前週までの偽MCP（MIOU）・偽スキル（TrojanPony）の続報として、**導入前の発行元確認とシークレットの分離**が引き続き重要。
4. **Zed の `zed://agent` ディープリンク問題**（上記GHSA）— 外部リンクからエージェントに渡す指示が利用者に見えない恐れ。12/16公開。

※報道・解説は一次情報でない場合がある。要約・考察は筆者による。

## 🇯🇵 国内の公的機関の動き
- JPCERT/CC Weekly Report（2026-12-16）: 「攻撃者によるAIリソースの悪用」「AI悪用攻撃インフラの追跡から見えた長期的対処の課題」を紹介。https://www.jpcert.or.jp/wr/2026/wr261216.html
- IPAの該当情報は今週なし。

## 📚 OWASP GenAI の更新
対象リポジトリのコミットは今週0件（目立った更新なし）。

## ✅ 今週のやること（筆者の提案）
該当製品を使っている場合のみ対応してください。
1. **Langflow（IBM版）を使っている場合**: IBMの最新セキュリティ告知を確認して更新（最低でも1.13.2、告知により新しい版）。更新前にDB・秘密鍵・アップロードファイルをバックアップ。外部公開は避け、SSRF保護を有効に。
2. **ARTEX／Agentica／gptme／vLLM／CircleCI MCP／miniOrange MCP**を使っている場合は、上記の修正版へ更新。リモート公開中なら更新までは公開停止か前段認証を。
3. エージェントに外部Web・ツール出力・リポジトリを読ませる運用では、**取り込んだ文章内の指示を実行しない設計**（承認ゲート、最小権限、実行環境の隔離）を再確認。
4. Braintrust等のトレース基盤にAPIキーが残っていないか確認し、残っていれば失効・再発行。
5. 第三者製のMCPサーバ・スキルを入れる前に、発行元・Star数・ライセンス・作成/最終更新日・コードを目視確認（導入前に信頼性チェックを）。

## ℹ この記事の見方
- 取得方法: NVD・GitHub Security Advisories・CISA KEV・IPA/JPCERT・OWASPの公式API/フィードを自動取得（21情報源すべて成功、失敗0）。補助として Web 検索を実施。
- 数値は取得時点（2026-12-18 04:30 JST頃）の値で、後から変わります。NVDが「Received／Deferred」等の未分析状態のものは、CVSSが発行元（CNA）の採点とみられます。CVSS 3.1と4.0は比較できません。
- OWASP Risk Rating（尤度×影響度）は、業務影響を含まない技術面のみの**推定**です。LLM Top10／Top10:2025 の分類も筆者の見立てを含みます。
- 第三者製ツールのStar数・ライセンス・作成日等は今回の取得データに無く「不明」です。
- 取得できなかった情報源: なし。

## 出典
- NVD API: https://services.nvd.nist.gov/rest/json/cves/2.0 （各CVE: https://nvd.nist.gov/vuln/detail/<CVE番号>）
- GitHub Advisory Database: https://github.com/advisories
- CISA KEV: https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- IBM Langflow OSS セキュリティ告知: https://www.ibm.com/support/pages/security-bulletin-langflow-oss-affected-multiple-vulnerabilities-4
- JPCERT/CC Weekly Report: https://www.jpcert.or.jp/wr/2026/wr261216.html
- Alibaba Cloud CLI の件（CSA Lab Space）: https://labs.cloudsecurityalliance.org/
- Zed GHSA-fg2v-xgf3-rxqp: https://github.com/advisories/GHSA-fg2v-xgf3-rxqp
- Equixly（プロンプトインジェクション解説）: https://equixly.com/blog/2026/12/02/when-the-target-talks-back-prompt-injection-aimed-at-ai-agents/
- Snyk（postmark-mcp）: https://snyk.io/blog/malicious-mcp-server-on-npm-postmark-mcp-harvests-emails/
- OWASP MCP Security Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/MCP_Security_Cheat_Sheet.html

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
