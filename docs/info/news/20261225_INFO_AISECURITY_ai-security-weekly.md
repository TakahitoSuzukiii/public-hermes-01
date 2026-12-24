作成日: 2026-12-25 / STATUS: INFO / TOPIC: AISECURITY / 対象期間: 2026-12-18〜2026-12-25

# AI・AIエージェント セキュリティ週次ウォッチ（2026-12-25）

## 📌 今週のハイライト
- 「悪用が確認されている（KEV＝CISAの悪用確認済み脆弱性リスト）」AI関連は今週**0件**（取得時点）。
- **llama.cpp（ローカルでAIモデルを動かす代表的ソフト）のRPCサーバ**に、認証なしで遠隔からメモリ破壊を起こせる欠陥（CVSS 3.1: 9.8）。
- **MCP（Model Context Protocol＝AIと外部ツールをつなぐ共通規格）関連**で、認証欠落・ID推測・書式文字列の欠陥が複数。
- **AIエディタ／コーディングAI周辺**（Cursor、JetBrains Rider、Zed、gptme）で、細工したGitコミットや設定からコード実行・プロンプト注入につながる欠陥。
- 国内: JPCERT/CC がAIエージェントを用いた .NET Framework 脆弱性の悪用事例を公開。
- NVDの「AIキーワード」検索の誤ヒット33件は除外済み。前週（ARTEX／Langflow）の続報はARTEX 0.7.1での修正済みの点のみ触れます。

## 🚨 まず見る（悪用確認・緊急）
**KEV（悪用確認済み）: 今週は該当なし。** 以下は「認証不要・遠隔・CVSS9以上」の案件です。NVDの状態が Awaiting Analysis／Deferred のものは、CVSSはNVD自身ではなく発行元（CNA）の採点です。OWASP Risk Rating は技術面のみの**推定**（業務影響は未採点）です。

### 1. llama.cpp RPCサーバ（CVE-2026-155920 / 関連 CVE-2026-158483）
- 製品: llama.cpp ビルド b12658〜b13656 の `ggml-rpc-server`（複数マシンでAI推論を分担するための機能）。
- 条件・影響: ネットワークから認証なしで、細工したテンソル（AIの数値データ）を送ると境界チェックを回避でき、メモリの範囲外読み書きが起きる。コード実行やサービス停止に発展し得る。
- CVSS: 3.1で 9.8 CRITICAL（CNA採点）。関連CVEは CVSS 4.0 で 8.8 HIGH。
- OWASP Risk（推定）: 尤度 HIGH × 影響 HIGH ⇒ Critical。OWASP LLM Top10 では LLM03（サプライチェーン）寄りの基盤ソフト欠陥で、Web向けTop10は対象外。
- 対処: 修正ビルドの有無は未確認。RPCサーバを信頼できないネットワークに公開しない（localhost／VPN内に限定）。最新ビルドへ更新し、公式リポジトリの告知を確認。

### 2. Prism Coder（CVE-2026-97392）
- 製品: AIコーディングエージェント向け記憶保存ツール Prism Coder 19.2.5 未満。
- 条件・影響: HTTPブリッジが認証なしで内部のMCPゲートウェイに中継。到達できる遠隔者が保存済みプロジェクト文脈を読み、書き換えて**将来のAIセッションに偽の指示を仕込める**。
- CVSS: 3.1で 9.4 CRITICAL。OWASP Risk（推定）: 尤度 HIGH × 影響 HIGH ⇒ Critical。Top10:2025 は A07（認証の欠陥）相当（CWE-306）。
- 対処: 19.2.5 以上へ更新。更新までブリッジを外部に公開しない。

### 3. Logfire Python SDK の MCP計測（CVE-2026-156489）
- 製品: `logfire.instrument_mcp()` を使うアプリ。
- 条件・影響: MCPサーバが返すツール名が書式テンプレートとして扱われるため、悪意あるMCPサーバが書式文字列を制御できる（CWE-134）。要・悪意あるサーバへの接続。
- CVSS: 4.0で 9.2 CRITICAL（CNA、攻撃条件 AT:P）。OWASP Risk（推定）: 尤度 MEDIUM × 影響 HIGH ⇒ High。修正版の詳細は未確認、公式告知を確認してください。

## 🛠 AI基盤・ツールの脆弱性（CVE/GHSA）
（CVSSの版が異なるものは数値を比較できません。OWASP Riskはすべて技術面の推定）

1. **Cursor（CVE-2026-156671）** CVSS 3.1: 8.8 HIGH。Gitコミットの作者名等がMarkdownのホバー表示に信頼扱いで入り、リンク記法を細工すると操作が実行され得る（CWE-94、要ユーザ操作）。OWASP Risk: High。対処: 公式の更新確認。信頼できないリポジトリの履歴を開かない。
2. **Quarkus MCP拡張（CVE-2026-157950 / 157949）** 3.1: 8.8 / 6.5。通知接続IDが連番で予測でき、認証済み攻撃者が他者の接続を傍受・改ざん・終了できる。別の欠陥ではクライアント間で要求への回答をすり替え可能。OWASP Risk: Medium〜High。Top10:2025 A01（アクセス制御）相当。対処: 修正版へ更新。
3. **M365 Copilot（CVE-2026-124115 / 124132 / 125457）** 3.1: 8.6 / 8.2 / 8.1。いずれも情報漏えい系（コマンド注入・情報露出）。NVD状態は未分析で、マイクロソフトのクラウド側で対処される種別の可能性があるが、詳細は未確認。OWASP Risk: High。
4. **Dify（CVE-2026-158233）** 4.0: 8.2 HIGH。1.17.0 未満で、ログインなしにBedrockのナレッジベース検索を叩け、内容を取得される（CWE-306）。OWASP Risk: High。対処: 1.17.0 以上へ更新。
5. **JetBrains Rider（CVE-2026-152690）** 3.1: 7.8 HIGH。2026.3.2 未満で、信頼されていないプロジェクトを開くとClaude Codeのフック移行経由でコード実行（CWE-829、ローカル・要操作）。OWASP Risk: Medium〜High。対処: 2026.3.2 以上へ。
6. **Prowler Lighthouse AI（CVE-2026-155368）** 3.1: 7.6 HIGH。5.8.0〜5.55.0 で、権限が最小の認証済みメンバーでも復号済みのLLM APIキーを取得できる（CWE-862）。OWASP Risk: High。対処: 修正版へ更新、露出が疑われるAPIキーのローテーション。
7. **MCPControl（CVE-2026-157062）** 旧CVSS 2.0風ベクタで 7.5（重大度ラベルなし）。SSEトランスポートで認証欠落、遠隔から利用可能。ベンダー未対応との記載あり。OWASP Risk: High。対処: 外部公開しない。
8. **Kibana Agent Builder（CVE-2026-156665）** 3.1: 7.4 HIGH。取り込んだデータに仕込まれた指示でAIエージェントが不正な動作をする（間接プロンプトインジェクション）。LLM01 相当。OWASP Risk: Medium。
9. **n8n（CVE-2026-159204）** 4.0: 7.1 HIGH。NVIDIA／Azure AI Foundry等のノードで、認証済みユーザが資格情報経由で情報を取得し得る（2.50.19／3.7.5／3.8.1 で修正）。OWASP Risk: Medium。
10. **mcp-shell-server（GHSA-56qh-7rgp-wfgr / CVE-2026-85735）** GitHub重大度 high（数値は未採点）。許可リスト内の `git` の `-c` 設定経由で任意コマンド実行が可能。OWASP Risk: High。LLM06（過剰な権限）相当。対処: 修正版の有無は公式で確認。
11. **DeepSeek-Reasonix（CVE-2026-156856）** 4.0: 5.3 MEDIUM。1.34.0 未満で、プロンプトインジェクションによりワークスペース外の絶対パスを編集させられる。更新を。
12. **PraisonAI（CVE-2026-156831）** 3.1: 5.3 MEDIUM。4.8.4 以下でClaude Code連携の `disallowed_tools` の認可が不正（ローカル）。

関連（今週は詳細略）: SGLang（CVE-2026-156593、4.0: 5.5、圧縮データによるDoS）、Blackboard LMS（CVE-2026-158833、4.0: 6.9）。Linuxカーネルの CVE-2026-157357 は「claude」「anthropic」の語に誤ヒットした可能性が高く除外しました。

## 🧠 AI特有の攻撃・インシデント（報道・公式）
1. **Odysseus（オープンソースのAIエージェント）にプロンプトインジェクション**（2026-12-23, Tom's Hardware が報道、調査は Endor Labs）: RSSの見出しやカレンダー招待がそのままAIへの指示として扱われる。開発版 1.0.4-dev.s1 で修正、安定版は未提供。対処: 開発版へ更新、またはRSS／カレンダー／MCPを使う定期チェックを制限。https://www.tomshardware.com/tech-industry/artificial-intelligence/pewdiepies-uncensored-odysseus-ai-agent-hit-by-critical-prompt-injection-flaw-rss-headlines-and-calendar-invites-can-execute-malicious-commands-with-no-stable-patch-yet
2. **context-mode（CVE-2026-147800、2026-12-09）**: リポジトリ内のファイルやビルド出力がAIの「信頼された文脈」として再生され続ける持続型プロンプトインジェクション（CVSS 4.0: 7.2）。2.0.0 で修正。https://www.vulncheck.com/advisories/context-mode-before-2.0.0-persistent-prompt-injection-via-session-rule-and-error-replay
3. **gptme の自動承認バイパス**（2026-12-08、GHSA-86h2-j5rx-38r8、CVE-2026-149833）: シェルの許可リスト判定をbash独自の展開で回避し、確認なしにコマンド実行。0.39.0 で修正。https://github.com/gptme/gptme/security/advisories/GHSA-86h2-j5rx-38r8
4. **Zed の `zed://agent` ディープリンク**（2026-12-16、GHSA-fg2v-xgf3-rxqp）: 空白に紛れた隠し指示でAIに意図しない操作をさせ得る。v1.33.0 で修正。https://github.com/zed-industries/zed/security/advisories/GHSA-fg2v-xgf3-rxqp
5. **AWSの報告**（2026-12-03、Forbes）: 攻撃者がAIを使い、MCPサーバ経由でAIエージェントを操作しようとしている観測。本文は未精読のため、見出し情報のみ。https://www.forbes.com/sites/timkeary/2026/12/03/aws-warns-hackers-are-targeting-mcp-servers-with-ai-agents/

筆者の見立て: 今週は「AIが読んだ外部の文章が、そのまま指示になる」型が改めて目立ちました。承認ゲートや許可リストは、迂回されうる前提で設計すべきです。

## 🇯🇵 国内の公的機関の動き
- JPCERT/CC Weekly Report（2026-12-23）: ServiceNow AI Platform の複数の脆弱性、WordPress用プラグイン Meta Box AIO などの権限管理不備、「AIエージェントを用いた .NET Framework の脆弱性（CVE-2026-142748）の悪用事例」の公開。https://www.jpcert.or.jp/wr/2026/wr261223.html
- IPAは今週は該当なし。

## 📚 OWASP GenAI の更新
今週は更新なし（取得時点）。

## ✅ 今週のやること（筆者の提案）
該当製品を使っている場合のみ対応してください。
1. llama.cpp の RPC サーバを使っている場合、公開範囲を確認し最新ビルドへ更新。
2. Cursor／JetBrains／Zed／gptme／Dify／n8n／Prowler 等は更新を確認。
3. MCPサーバ・AIエージェントのHTTP口に認証があるか点検し、外部公開しない。
4. AIエージェントに読ませる外部データ（RSS、メール、招待、Git履歴）を信頼境界として扱い、自動承認の範囲を絞る。
5. APIキーが露出し得る製品（Prowler等）は、更新後にキーをローテーション。

## ℹ この記事の見方
- 取得方法: NVD・GitHub Advisory・CISA KEV・JPCERT/CC等の公式API/フィードを週次で自動取得し、補足を公式ブログ・公式アドバイザリ等で調べました。取得に失敗した情報源はありません。
- CVSSは取得時点の値で、3.1と4.0は比較できません。OWASP Risk Rating は技術面のみの推定です。
- 第三者製ツールは導入前に信頼性チェック（コード目視・作者・ライセンス・Star数）を。本記事ではStar数等の取得値がないため「不明」としています。

## 出典
- https://nvd.nist.gov/vuln/detail/CVE-2026-155920
- https://nvd.nist.gov/vuln/detail/CVE-2026-97392
- https://nvd.nist.gov/vuln/detail/CVE-2026-156489
- https://nvd.nist.gov/vuln/detail/CVE-2026-156671
- https://github.com/advisories/GHSA-56qh-7rgp-wfgr
- https://www.jpcert.or.jp/wr/2026/wr261223.html
- https://www.endorlabs.com/learn/aartex-ai-pentest-agent-prompt-injection-rce-ghsa-9fqx-7xv3-gj58
- 上記「AI特有の攻撃」記載の各URL

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
