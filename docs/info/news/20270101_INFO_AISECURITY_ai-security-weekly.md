作成日: 2027-01-01 / STATUS: INFO / TOPIC: AISECURITY / 対象期間: 2026-12-25〜2027-01-01

# AI・AIエージェント セキュリティ週次ウォッチ（2027-01-01）

## 📌 今週のハイライト
- 「悪用が確認されている（KEV＝米CISAの悪用確認済み脆弱性リスト）」AI関連は今週**0件**（取得時点）。
- **dots.ocr（文書の文字認識AI）のデモ画面**に、ログインなしで遠隔からPythonを実行される欠陥（CVSS 3.1: 9.8）。修正版は確認できていません。
- **プロンプトインジェクション（AIが読む文章に偽の指示を混ぜる攻撃）からコマンド実行に至る欠陥**が目立ちました。MCP（Model Context Protocol＝AIと外部ツールをつなぐ共通規格）サーバやAIエージェントが対象です。
- AI企業側では、Googleが未公開モデルのコード持ち出しを公表、Mistralがコーディングエージェントの実行環境への侵入を認めたと報じられました。
- NVD（米国の脆弱性データベース）のAIキーワード検索の誤ヒット41件は除外済みです。

## 🚨 まず見る（悪用確認・緊急）
**KEV（悪用確認済み）: 今週は該当なし。** 「CVSS9以上かつ認証不要」は次の1件です。

### dots.ocr のGradioデモ（CVE-2026-160205）
- **何の製品:** 文書画像を読み取るAI「dots.ocr」に付属するデモ用Web画面（Gradio＝AIのデモ画面を作るライブラリ）。コミット 36d7248 まで。
- **どんな条件:** `demo/demo_gradio_batch.py` を起動し、外部から画面に到達できる場合（全ネットワークで待ち受ける設定 `0.0.0.0`）。ログインは不要です。
- **攻撃者に何ができるか:** 「上級スクリプト」欄に入力したPythonが実行され、簡易な安全制限も抜け出して、デモを動かすユーザ権限で任意のコードを実行できます。
- **対処:** 修正版は未確認（公式Issueは取得時点で未解決）。このデモを公開しない、localhost（自分の端末内）やVPN内に限定する、使わなければ停止する。
- **評価:** CVSS 3.1: 9.8 CRITICAL（4.0: 9.3）／発行元（CNA）採点。OWASP Risk Rating（技術面のみの推定）: 尤度7.38 HIGH × 影響7.0 HIGH ⇒ Critical。OWASP Top10:2025 は A05（インジェクション）。

## 🛠 AI基盤・ツールの脆弱性（CVE）
表記の注意:
- CVSSは「3.1／4.0」の順です。版が違う数値は比較できません。「NVD」はNVD自身の採点、「CNA」は発行元の採点です。
- OWASP Riskはすべて技術面のみの**推定**（業務影響は未採点）です。括弧内は「尤度×影響」です。
- 今週はGitHub Advisory（GHSA）側の該当はありませんでした。

1. **Gmail-MCP-Server 1.1.10〜1.1.11（CVE-2026-161558）**
   添付ファイル名の `../` を検査せず、攻撃メールの添付をAIに保存させると指定フォルダ外のファイルが上書きされ、コード実行に至り得ます。
   CVSS 8.8／8.7 HIGH（CNA）。OWASP Risk: Critical（6.12×6.5）。Top10 A01。
   対処: 修正版の公開は未確認。添付の自動ダウンロードを止める。
2. **pullfrog 0.1.206未満（CVE-2026-162880）**
   コーディングAIの隔離環境（サンドボックス）で設定ファイルが書き換え可能。リポジトリ内の偽指示でMCPサーバを追加され、隔離の外で秘密情報付きで起動されます。
   CVSS 3.1: 8.2（NVD）／4.0: 8.8（CNA）。OWASP Risk: High（4.62×6.5）。Top10 A06、LLM01・LLM06相当。
   対処: 0.1.206以上へ更新。
3. **@yawlabs/fetch-mcp 0.3.0〜0.7.0（CVE-2026-159632）**
   IPアドレス直書きの転送先を検査しないSSRF（サーバに意図しない宛先へ通信させる攻撃）。内部サービスやクラウドの認証情報を読まれ得ます。
   CVSS 7.4／8.3 HIGH（CNA）。OWASP Risk: Medium（5.88×4.5）。Top10 A01。
   対処: 0.7.1以上へ更新。
4. **mcp-server-starrocks 0.5.0未満（CVE-2026-163493）**
   グラフ描画ツールの式の検査を回避され、偽指示などでMCPサーバの権限でOSコマンドが実行されます。
   CVSS 7.5／7.7 HIGH（CNA）。OWASP Risk: High（4.62×6.5）。Top10 A05。
   対処: 0.5.0以上へ更新。
5. **Holix 1.1.26未満（CVE-2026-163503）**
   確認なしで動く計算ツールが式をそのまま評価。偽指示で確認機能を飛び越え、コマンドを実行されます。
   CVSS 7.5／7.7 HIGH（CNA）。OWASP Risk: High（4.62×6.5）。Top10 A05。
   対処: 1.1.26以上へ更新。
6. **AstronRPA 1.1.9まで（CVE-2026-162071）**
   画面を操作するAIエージェントで、モデルの出力文がそのままプログラムに組み込まれます。画面やWebページの偽指示からPythonが実行されます。
   CVSS 3.1: 7.5（NVD）／4.0: 7.7（CNA）。OWASP Risk: High（4.62×6.5）。Top10 A05。
   対処: 修正版は未確認。信頼できないページや文書を扱わせない。
7. **ECC（ecc-universal）1.9.0〜2.2.1（CVE-2026-160584）**
   MCPの死活確認フックがサーバ名を無害化せず、偽指示で失敗する呼び出しを起こされるとコマンドが実行されます。
   CVSS 7.5／7.7 HIGH（CNA）。OWASP Risk: High（4.62×6.5）。Top10 A05。
   対処: 2.2.2以上へ更新。
8. **Skyphone 0.3.5未満（CVE-2026-161875）**
   AIがAndroid端末を操作するツールで、アプリ名経由のコマンド注入。通知や画面上の偽指示で、権限付与やアプリ導入をされ得ます。
   CVSS 7.5／7.7 HIGH（CNA）。OWASP Risk: High（4.62×6.5）。Top10 A05。
   対処: 0.3.5以上へ更新。
9. **Dify-Plus 1.21.1-plus.2未満（CVE-2026-162881）**
   DingTalk（中国の業務チャット）連携ログインで、メール一致などを使い、同じ組織の利用者が最上位管理者を含む他人としてログインできます。
   CVSS 3.1: 7.5（NVD）／4.0: 7.7（CNA）。OWASP Risk: High（4.38×6.5）。Top10 A07。
   対処: 1.21.1-plus.2以上へ更新（本家Difyとは別の派生版です）。
10. **Dify 1.20.0／1.21.0（CVE-2026-160079）**
    エージェント機能のファイルパス検査に不備（パストラバーサル＝想定外の場所を参照される）。攻撃手法は公開済みで、ベンダー応答なしと記載されています。
    CVSS 3.1: 5.3／4.0: 5.5 MEDIUM（CNA）。OWASP Risk: Medium（5.75×4.5）。Top10 A01。
    対処: 修正版は未確認。公式の告知を確認し、API公開範囲を絞る。
11. **llm-d-router 0.4.0〜1.1.0（CVE-2026-160128／162006）**
    AI推論の振り分け役で、認証なしの長い入力により、メモリ枯渇で停止させられる、または処理能力を占有されます。
    CVSS 7.5／8.7 HIGH、5.3／6.9 MEDIUM（CNA）。OWASP Risk: High（6.0×4.25、160128について）。Top10はWeb向け分類の対応を確認できず。
    対処: 修正コミットは公開、修正版リリースは未確認。外部から直接到達させない。
12. **BaaRai ARTEX 0.7.3未満（CVE-2026-162806ほか）**（前週からの続報）
    AIによる侵入テストツール。偽指示から隔離を抜けて管理者用の鍵を読む（0.7.2で修正）、別タスクの通信内容を読む、保存したAPIキーが漏れる、などが追加で公開されました。
    162806: CVSS 3.1: 7.4（NVD）／4.0: 8.3（CNA）。OWASP Risk: Medium（5.88×4.5）。Top10 A01。
    対処: 0.7.3以上へ更新。

**関連（詳細略）:** godot-mcp（CVE-2026-161559、4.0: 7.3、コード実行）、reasoning-core（CVE-2026-163511、4.0: 7.3、モデル回答経由のコード実行）、Cloudpods（CVE-2026-162302、4.0: 6.0、他人のLLM用キーの利用）、browser-use（CVE-2026-160849、4.0: 5.3、接続許可リストの回避）。

**第三者製ツールについて:** 上記の多くは第三者が公開するツールです。今回の取得データにはStar数・ライセンス・作成日・最終更新日・所有者種別がないため「不明」です。導入前に信頼性チェック（コード目視・作者・ライセンス）を行ってください。

## 🧠 AI特有の攻撃・インシデント（報道・公式）
以下は主に Cloud Security Alliance（CSA）の2026-12-31付の整理ノートに基づきます。3件が同じ攻撃者によることを示す公開情報はありません。

1. **Google: 未公開モデルのコードが持ち出された**（2026-12-29公表）
   従業員の認証情報に関わる脆弱性を使い、独立した試験環境から Gemini 4 の2モデルのコードがコピーされたと公表されました。顧客・利用者データや学習データへの不正アクセスの兆候はないとしています。
   https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/
2. **Mistral: コーディングエージェント「Vibe」の実行環境に侵入**（侵入は11月3〜4日、2026-12-27に報道向け声明）
   一部の実行環境が到達され、顧客のソースコードやアップロードファイル、リポジトリ用トークンが影響を受けた可能性があります。実際に何がコピーされたかは確認できないとしています。該当サービスの利用者は、連携トークンの失効・再発行を検討してください。
   https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html
3. **Anthropic: 同様の侵入の試みを阻止**（2026-12-30、ロイター報道）
   被害は確認されていません。手口や対象は公表されていません。
4. **（参考・対象期間より前）AIコーディングエージェントを狙う自己増殖型ワーム「AI-Hulud」**（2026-12-15、TechCrunch）
   エージェントの設定ファイルを汚染して広がると報じられました。本文は未精読のため見出しレベルの情報です。
   https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/

筆者の見立て: 今週のCVEは「偽指示 → ツールの入力検査の甘さ → コマンド実行」という組み合わせが中心です。AIに確認画面を出させるだけでは不十分で、ツール側が引数を信用しない作りと、実行環境の隔離が必要だと考えます。

## 🇯🇵 国内の公的機関の動き
今週は該当なし（取得したIPA・JPCERT/CCのフィード内）。

## ✅ 今週のやること（筆者の提案）
該当製品を使っている場合のみ対応してください。

1. dots.ocr などのAIデモ画面が、ネットワークに公開されたままになっていないか確認する。
2. pullfrog、fetch-mcp、mcp-server-starrocks、Holix、ECC、Skyphone、Dify-Plus、ARTEX は修正版へ更新する。
3. 修正版が未確認の Gmail-MCP-Server、AstronRPA などは、外部からの文章やファイルを自動処理させない。
4. MCPサーバは最小権限で動かし、秘密情報を置いた環境と分ける。
5. AIサービスに預けたリポジトリ用トークンやAPIキーを棚卸しし、いつでも失効できる状態にする。

## ℹ この記事の見方
- 取得方法: NVD・GitHub Advisory・CISA KEV・国内機関などの公式API／フィード（21情報源、取得失敗なし）を週次で自動取得し、Web検索で補足しました。
- 数値は取得時点の値です。多くのCVEはNVDの分析前（Received／Deferred／Awaiting Analysis）で、今後変わる可能性があります。
- OWASP Risk Ratingは公開説明文をもとにした技術面のみの推定です。脅威・脆弱性の8要因と技術影響の4要因（機密性・完全性・可用性・追跡可能性）の平均から判定しています。採用値の例: dots.ocr は尤度 6,9,9,9,7,5,6,8／影響 7,7,7,7、偽指示からのコマンド実行系（4〜8番）は尤度 5,4,4,6,3,3,4,8／影響 7,7,5,7。
- 「LLM01」などは OWASP LLM Top10 の分類（LLM01＝プロンプトインジェクション、LLM06＝過剰な権限）です。

## 出典
- NVD: https://nvd.nist.gov/vuln/detail/CVE-2026-160205 （他のCVEも同じ形式のURL末尾を該当番号にした各ページ）
- https://www.vulncheck.com/advisories/dots-ocr-through-commit-36d7248-code-injection-via-batch-demo-script-panel
- https://github.com/studio-dots-ai/dots.ocr/issues/295
- https://github.com/pullfrog/pullfrog/security/advisories/GHSA-23x7-9v33-xfrv
- https://github.com/YawLabs/fetch-mcp/security/advisories/GHSA-5rr2-84x3-mw4g
- https://github.com/StarRocks/mcp-server-starrocks/releases/tag/v0.5.0
- https://github.com/BaaRai/ARTEX/releases/tag/v0.7.3
- https://labs.cloudsecurityalliance.org/wp-content/uploads/2026/12/CSA_research_note_frontier_lab_target_class_correlated_provider_risk_20261231-csa-styled.md
- https://owasp.org/Top10/2025/
- 上記「AI特有の攻撃・インシデント」記載の各URL

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
