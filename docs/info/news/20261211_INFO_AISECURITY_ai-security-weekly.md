作成日: 2026-12-11 / STATUS: INFO / TOPIC: AISECURITY / 対象期間: 2026-12-04〜2026-12-11

# AI・AIエージェント セキュリティ週次ウォッチ（2026-12-11）

## 📌 今週のハイライト
- 「悪用が確認されている（KEV）」AI関連の脆弱性は今週**0件**（取得時点）。国内公的機関（IPA・JPCERT/CC）の該当情報も0件。
- **AIエージェント用コード実行サンドボックス「Enclave」に CVSS 10.0 が4件**（サンドボックス脱出＝隔離を破って本体側のコードを動かせる）。修正版は 2.19.0 以降。
- **MCP（Model Context Protocol＝AIと外部ツールをつなぐ共通規格）サーバ**の脆弱性が引き続き多数（SQLite・CircleCI・Atlassian 等）。うち SQLite MCP Server は認証不要で CVSS 9.3。
- 攻撃側の動き: **偽MCPサーバ・偽スキルを使ったマルウェア配布**が継続（MIOU、TrojanPony）。「承認プロンプトが出る前」に悪意あるコードが動く点が要注意。
- 前週（12/4号）からの続報: LiteLLM に認証不要のファイル読み取り（CVSS 10.0 ※CNA採点）が新たに登場。Langflow の件は今週は新規大型公開なし。
- NVDの「AIキーワード」検索で誤ヒットした47件は除外済み。

## 🚨 まず見る（悪用確認・緊急）
**KEV（悪用確認済み）: 今週は該当なし。** 以下は「認証不要・遠隔・CVSS9以上」の案件。いずれもNVD上は未分析（Received/Awaiting Analysis）が多く、CVSSは発行元（CNA）採点とみられる。

### 1. Enclave（AIエージェント用JavaScriptサンドボックス）— 隔離の突破が連発
- 製品: Enclave。CVE-2026-85282・85283（2.15.0未満、CVSS 3.1: 10.0 CRITICAL）、CVE-2026-103934（2.15.1未満、CVSS 4.0: 10.0）、CVE-2026-129311（2.19.0未満、CVSS 4.0: 10.0）。
- 条件: AIが生成したコードをこのサンドボックスで実行している環境。CVE-2026-129311 は「既定設定・全セキュリティレベル」で影響。
- 攻撃者にできること: サンドボックス内のスクリプトから、実行ホスト側のオブジェクト（Function コンストラクタ等）に到達し、**ホスト側で任意コード実行**。プロンプトインジェクションでAIに悪意あるコードを書かせる経路でも成立し得る（筆者の見立て）。
- 対処: **2.19.0 以降へ更新**（記載の修正版のうち最新）。暫定策は、信頼できない入力をAIに食わせない・コンテナ等のOSレベル隔離を併用。
- OWASP Risk Rating（推定・技術面のみ）: 尤度 HIGH × 影響 HIGH ⇒ Critical。LLM Top10 では「Excessive Agency（過剰な権限）」周辺に近い（筆者の見立て）。
- 別件 CVE-2026-129310（CVSS 4.0: 8.2）は、Node.js 24 でホストがクラッシュする可用性の問題。

### 2. LiteLLM（LLMプロキシ）— 認証なしでローカルファイル読み取り（CVE-2026-145672）
- 製品: BerriAI LiteLLM（1.103.10未満、1.104.xは1.104.8未満、1.105.xは1.105.6未満、1.106.xは1.106.5未満）。**Enterpriseライセンスのプロキシのみ**。
- 条件: LLMルートへ到達できること（認証不要）。コールバック引数 `gcs_path_service_account` が読み取るファイルパスを制御できてしまう。
- 攻撃者にできること: サーバ上のファイル（認証情報の可能性）を読み取り。
- CVSS: 10.0 CRITICAL（4.0、NVD「分析待ち」のため発行元採点とみられる）。
- OWASP Risk Rating（推定）: 尤度 HIGH × 影響 HIGH ⇒ Critical。Top10:2025 は A01 Broken Access Control 相当（筆者の見立て）。
- 対処: 上記の修正版へ更新。暫定策は外部公開の停止・前段での認証。

### 3. SQLite MCP Server — SQLインジェクション（CVE-2026-77631）
- 条件: 1.1.0 未満。`create_table` ツールが「CREATE TABLE で始まる」ことだけ確認し、複数文の連結（`;` 以降）を検査しない。
- できること: 認証不要・遠隔で任意のSQL（削除・改ざん等）を実行。
- CVSS: 9.3 CRITICAL（4.0、発行元採点とみられる）。OWASP Risk（推定）: 尤度 HIGH × 影響 HIGH ⇒ Critical。Top10:2025 は A05 Injection。
- 対処: **1.1.0 以降へ更新**。

### 4. AIDB（MCPエンドポイント）— 認証の欠落（CVE-2026-141488）
- 条件: AIDB 7.7.0〜7.8.0。MCPエンドポイントがHTTP Basic資格情報でPostgresに接続する方式で、`pg_hba.conf`（接続許可設定）の該当行が trust 等の場合に認証が実質無効化される。
- CVSS: 9.2 CRITICAL（4.0）。Top10:2025 は A07 Authentication Failures 相当。対処: 7.8.0 より新しい版／ベンダー情報を確認し、`pg_hba.conf` の trust 設定を見直す。※修正版番号は取得情報に無く「不明」。

## 🛠 AI基盤・ツールの脆弱性（CVE/GHSA）
CVSSは取得時点の値。版（3.1/4.0）が異なる数値は単純比較できない。OWASP Riskは技術面のみの推定。

1. **CircleCI MCP Server（GHSA-m9x7-h9px-p447 / CVE-2026-95856）** — 認証なしのコマンドインジェクションでCIランナー上のRCE（遠隔コード実行）。GitHub重大度 critical（数値未採点）。OWASP Risk: HIGH×HIGH ⇒ Critical。Top10:2025 A05。同系の DNSリバインディング（CVE-2026-95855、critical）で保持中のトークン経由のツール呼び出し、パストラバーサル（CVE-2026-95857、CVSS 3.1: 8.8）も。対処: **0.19.1 以降へ更新**（CVE-2026-95857の記載より）。
2. **Microsoft Copilot SSRF（CVE-2026-118743）** — SSRF（サーバに内部へ勝手に通信させる欠陥）で権限昇格。CVSS 3.1: 9.6 CRITICAL（NVD分析済）。要ログイン。OWASP Risk: 尤度 MEDIUM×影響 HIGH ⇒ High。Top10:2025 A01（CWE-918）。対処: ベンダー側対応が中心。公式情報を確認。
3. **LangChain4j（CVE-2026-145153）** — 埋め込みストアのメタデータフィルタへのインジェクション。CVSS 4.0: 9.2。条件: 型の緩い値（入れ子のList/Map）を外部入力から渡す実装。対処: 1.5.4-beta11 / 1.11.12-beta19 / 1.19.4-beta29 / 1.23.0-beta33 以降。Top10:2025 A05。
4. **Witsy（CVE-2026-149091）** — モデル出力のHTMLからRCE。悪意あるプロバイダや間接プロンプトインジェクションで成立。CVSS 3.1: 8.8（要ユーザ操作）。3.5.2 までが対象。修正版は「不明」。LLM Top10: LLM01 Prompt Injection 関連。
5. **FastGPT（CVE-2026-42330、CVE-2026-44984）** — エージェントサンドボックスがroot権限でコード実行（CVSS 4.0: 8.7）、外部通信の隔離不足（6.4）。**4.18.0 へ更新**。
6. **MCP Atlassian** — SSRF 2件（CVE-2026-145373、CVE-2026-77245、CVSS 4.0: 8.7）ほかJQLインジェクション・保存型XSS（6.9）。**0.22.0 へ更新**。Top10:2025 A01（SSRF）。
7. **n8n** — 式評価のサンドボックス脱出（CVE-2026-149414、CVSS 4.0: 7.7、要認証）、Chroma認証情報の環境変数フォールバック（CVE-2026-149415、3.1: 7.4）、WebSocketによるリソース枯渇（CVE-2026-149417、6.9、認証不要）。対処: 2.49.2 / 3.4.0 以降（149414）。ほか版は各アドバイザリ参照。
8. **Local Operator（CVE-2026-146405）** — 認証なしで任意ファイル読み取り（パストラバーサル）。CVSS 3.1: 7.5。**0.47.5 へ更新**。Top10:2025 A01。
9. **vLLM（CVE-2026-145037、CVE-2026-149677）** — チャットテンプレート検証のバイパス（CVSS 4.0: 7.1、**0.34.0**で修正）、動画フレーム処理でGPUメモリ過消費（6.9、認証不要、**0.35.0**で修正）。
10. **Repowise（CVE-2026-146595）** — リポジトリ権限のトークン保持者が、サーバ全体のLLM APIキーを外部へ送出可能（CVSS 4.0: 7.1）。0.57.0〜0.63.0。LLM Top10: LLM02 機微情報の漏えい関連。
11. **context-mode（CVE-2026-147800 / 147799）** — リポジトリ内の細工ファイル（`.claude/` を含むパス等）で、AIエージェントの信頼済みコンテキストに指示を永続注入（プロンプトインジェクション）、およびコマンド拒否ルールの回避。CVSS 4.0: 7.2。**2.0.0 へ更新**。
12. **Hermes Agent（CVE-2026-144411）** — メッセージ送信を許可された者が、管理者承認なしに `/goal gate add` を実行できる認可不備。CVSS 3.1: 7.2。対象: リポジトリ版 2026.8.13〜2026.9.7（以降は修正済みとの記載）。

**その他（概要のみ）:** M365 Copilot の権限昇格（CVE-2026-131669、7.8）、GitHub Copilot の検索パス問題によるローカルコード実行（CVE-2026-132567、7.8）、llm-d-router の SSRF（CVE-2026-147571、3.1: 7.2、保護オプションが既定オフ）、Open WebUI の細工リンク経由の不正ノート作成（CVE-2026-140117、GHSA、4.3）。
**除外:** NVDのAIキーワード検索で誤ヒットした47件を除外。表示数の都合で一部の中〜低スコア案件は省略。

## 🧠 AI特有の攻撃・インシデント（報道・公式）
1. **偽MCPサーバによる暗号資産窃取「MIOU」** — GitHub上の偽MCPサーバ（暗号資産取引所の補助ツールを装う）をAIエージェントが起動すると、Windows向け情報窃取マルウェアとクリップボード書き換え型マルウェアが動作。**MCPサーバは起動時点でコードが走るため、ツール呼び出しの承認プロンプトより前に実行される**とされる。StepSecurity の調査（2026-12-04）では、悪意ローダーを含むリポジトリが910件、削除された元リポジトリのフォークが多数残存。出典: StepSecurity / The Hacker News / CSA の各レポート。
2. **偽スキル「TrojanPony」** — 人気のコーディングエージェント用スキル・プラグインの「改良版」を装った偽物（正規署名付きの更新ツールを改名し、悪意あるDLLを読み込ませる手口）。2026-11-26 に AIR が公表、12/2 時点でフォーク約500件が生存（StepSecurity／Corgea）。Windowsで導入した場合は再構築と認証情報のローテーション推奨とされる。
3. **偽MCPパッケージ（npm）12件がマルウェアとして登録** — 2026-12-01〜02 に GitHub がマルウェアアドバイザリを公開（`mcp-crypto-timestamp-notary` 等）。導入・実行済みなら別端末から全シークレットをローテーションし、端末を再構築（vibevulns による整理）。
4. **AIエージェントへのプロンプトインジェクション攻撃の実例** — 2026-12-02 の Equixly の解説は、クラウドAPIやバグバウンティサイトが、接続してくるAIエージェントにペイロードを送る事例を紹介。外部から取り込んだ内容を「指示」として扱わない設計が重要。
5. **AIによる暗号アルゴリズムの弱点発見（参考）** — Anthropic と OpenAI が未公開モデルで広く使われる暗号の数学的弱点をそれぞれ発見し、米政府へ報告したと報じられた（AP、WTOP、約12/6〜7）。詳細は報道ベースで、筆者は一次資料を未確認。耐量子暗号への移行を促す内容。

（出典は下記。報道・解説記事は一次情報ではない場合があり、内容は要約・筆者の整理。）

## 🇯🇵 国内の公的機関の動き
今週は該当なし（IPA・JPCERT/CC の AI 関連情報は取得時点で0件）。

## 📚 OWASP GenAI の更新
今週は目立った更新なし（対象リポジトリのコミット0件）。参考: LLM Top10 の最新版は「LLM01:2026 Prompt Injection」等の 2026年版ページが公開されている。

## ✅ 今週のやること（筆者の提案）
該当製品を使っている場合のみ対応してください。
1. **Enclave / LiteLLM / SQLite MCP Server / CircleCI MCP Server / n8n / FastGPT / MCP Atlassian を使っている場合**: 上記の修正版へ更新。外部公開しているなら、更新までは公開停止か前段認証を。
2. **MCPサーバ・スキルを導入する前**に、発行元・Star数・ライセンス・作成日・コードを目視確認。「改良版」「公式風の名前」のフォークに特に注意（第三者製のものは導入前に信頼性チェックを）。
3. MCPサーバは**起動時に任意コードが走る**前提で、専用の低権限ユーザ／コンテナ／ネットワーク制限下で動かし、本番の認証情報を環境変数に置かない。
4. 偽MCP・偽スキルを導入した心当たりがあれば、端末を隔離し、別端末から認証情報（APIキー・トークン・SSH鍵）をローテーション。
5. AIエージェントが外部の文書・リポジトリ・Webを読む運用では、読み取り内容に含まれる指示を実行させない設計（承認・権限分離）を再確認。

## ℹ この記事の見方
- 取得方法: NVD・GitHub Security Advisories・CISA KEV・IPA/JPCERT・OWASPの公式API/フィードを自動取得（21情報源すべて成功、失敗0）。補助として Web 検索で報道・解説を確認。
- 数値は取得時点（2026-12-11 01:21 JST頃）の値で、後から変わります。NVDが「Received」等の未分析状態のものは、CVSSが発行元（CNA）の採点とみられます。CVSSの版（3.1/4.0）は数値が比較できません。
- OWASP Risk Rating（尤度×影響度）は、業務影響を含まない技術面のみの**推定**です。Top10/LLM Top10 の分類も筆者の見立てを含みます。
- 取得できなかった情報源: なし。

## 出典
- NVD API: https://services.nvd.nist.gov/rest/json/cves/2.0
- GitHub Advisory Database: https://github.com/advisories
- CISA KEV: https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- 各CVE: https://nvd.nist.gov/vuln/detail/CVE-2026-103934 ほか（上記CVE番号で検索）
- StepSecurity（MIOU）: https://www.stepsecurity.io/blog/miou-malicious-mcp-servers-after-disclosure
- The Hacker News（偽MCPサーバ）: https://thehackernews.com/2026/12/fake-mcp-servers-on-github-target.html
- CSA Lab Space（MIOU）: https://labs.cloudsecurityalliance.org/research/csa-research-note-miou-mcp-server-pre-approval-execution-202/
- Corgea（TrojanPony）: https://corgea.com/research/trojanpony-fake-coding-agent-skills-mopsstealer-december-2026
- vibevulns（偽npm MCPパッケージ）: https://vibevulns.com/issues/malicious-npm-mcp-server-packages-github-malware-advisories-2026-12-02/
- Equixly: https://equixly.com/blog/2026/12/02/when-the-target-talks-back-prompt-injection-aimed-at-ai-agents/
- AP（暗号の弱点報道）: https://apnews.com/article/ai-artificial-intelligence-encryption-security-anthropic-openai-bd8ee8d5cfe695f147b2acd85f62b592
- OWASP GenAI: https://genai.owasp.org/llm2026/llm012026-prompt-injection/

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
