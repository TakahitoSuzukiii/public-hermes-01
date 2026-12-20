作成日: 2026-12-21 / STATUS: INFO / TOPIC: CLAUDEAUTO

# Claude / Claude Code 業務自動化ナレッジ（週次 2026-12-21）

## 今週のテーマ

先週までは「Excel/PPTの月次レポート」「/security-review」が中心でした。今週は (1) 公式 Skills（スキル：Claudeに作業手順を教える仕組み）による文書生成の標準化、(2) 新しい脆弱性スキャン機能「Claude Security プラグイン」、(3) AIエージェントをCI/CD（継続的結合・継続的提供）に載せる際のセキュリティリスク、(4) awesome系の厳選まとめサイト、の4軸です。内容は検索結果の概要を基に自分の言葉で要約しています。詳細・最新性は出典で確認してください。

## 1. Excel・PowerPoint 資料作成の自動化【優先度：高】

### 1-1. 公式 document-skills で PDF・Excel・Word・PowerPoint を扱う
- 出典: https://qiita.com/TakanobuSano/items/2c9d2686bdbc5e085191
- Anthropic公式の anthropics/skills リポジトリにある document-skills を入れると、Claude Codeが文書ファイルの処理手順を身につけ、コード以外の成果物（報告書・資料）も作れるという解説です。サーバ運用の月次報告書を「手順書ごと再利用」できる点が便利です。
- 注意点: 生成物の数値は必ず人が検算。社内データを渡す範囲は事前に決める。

### 1-2. 資料作成向けSkillsの選び方まとめ
- 出典: https://www.keydrop.net/posts/claude-skills-documents/
- 公式の pptx / docx / xlsx / pdf に加え、Marp（Markdownからスライドを作るツール）やMermaid（図をテキストで描く記法）のコミュニティ製Skillsを、用途別に整理しています。導入方法と選び方つきで、最初の一歩に向きます。
- 注意点: コミュニティ製は品質・安全性にばらつきがあるため、導入前にコードを確認。

### 1-3. Office系スキルの実装例（GitHub）
- 出典: https://github.com/tfriedel/claude-office-skills
- PPTX・DOCX・XLSX・PDFの作成・編集をClaude Codeから行うためのスキル集です。中身のスクリプトを読めるので、自社テンプレート向けに改造する土台になります。
- 注意点: 第三者製のため、導入前にスター数・作者・ライセンス・スクリプト内容（外部通信の有無）を確認すること。

## 2. セキュリティ運用の自動化【優先度：高】

### 2-1. Claude Security プラグイン（脆弱性スキャン→パッチ案）
- 出典: https://code.claude.com/docs/en/claude-security / https://claude.com/marketplace/plugins/claude-security
- Claude Codeのセッション内で、リポジトリ構造の把握、コンポーネント単位の脅威モデリング、調査エージェントによる探索と検証を行い、結果を「レビューして適用できるパッチ」に変える機能です。スキャンは手元のマシン上で動くとされています。従来の規則ベースのスキャナーが苦手な複数ファイルにまたがる脆弱性の発見が狙いです。
- 注意点: 検出結果は誤検知もありうるため、人の確認が前提。パッチ適用は必ずレビュー後に。

### 2-2. Claude Security の使い方（ヘルプセンター）
- 出典: https://support.claude.com/en/articles/14661296-use-claude-security
- 複数リポジトリをまたぐデータフローの追跡など、利用手順がまとまっています。製品ページ（https://claude.com/product/claude-security）によると、Claude Enterprise向けのパブリックベータとの記載があります。
- 注意点: 提供プラン・機能は変わりやすいので契約状況を確認。

## 3. CI/CD・SRE・自動化のリスク管理【優先度：中】

### 3-1. Claude Code GitHub Action とシークレット漏えいリスク
- 出典: Microsoft Security Blog「Securing CI/CD in an agentic world: Claude Code Github action case」（2026-06-05公開。URLはmicrosoft.comのSecurity Blog内で題名検索してください）
- AIエージェントが信頼できないGitHub上の内容（Issueなど）を処理すると、ワークフローのシークレット（認証情報）が漏れうる、という調査です。Anthropicは Claude Code 2.1.128 で該当問題を緩和したと報じられています。Prompt Injection（AIへの命令混入攻撃）の実例として、運用設計の教材になります。
- 注意点: 最小権限、外部入力を扱うジョブへシークレットを渡さない、実行権限の分離（同ブログ系解説の「Rule of Two」的な考え方）を徹底。

## 4. awesome系まとめ【優先度：低】

### 4-1. Awesome Claude Skills 系ディレクトリ
- 出典: https://awesomeclaude.ai/awesome-claude-skills / https://github.com/travisvn/awesome-claude-skills / https://awesome-skills.com/
- 公式19種を含む約300件のスキルを、重複・リンク切れ除去のうえ検索できるサイト（更新日2026-12-17と記載）や、セキュリティレビュー済みと称するリストがあります。探索の入口に便利です。
- 注意点: 「検証済み」の自称は鵜呑みにせず、導入前に信頼性チェック（スター数・作者・更新状況・ライセンス・コード確認）を行う。

### 4-2. Microsoft 365 連携の入門
- 出典: https://www.piste-ai.com/blog/claude-code-microsoft365-integration
- Excel・Word・PowerPoint・Outlookの定型業務をAIに任せる導入4ステップの解説です。非エンジニア向けの社内展開資料として使えます。
- 注意点: 連携時はメール・文書の権限範囲と書き込み承認フローを必ず設計する。

## まとめ
- 文書生成は公式Skillsで手順を標準化すると再現性が上がる。
- 脆弱性スキャンはClaude Securityプラグインで「発見→パッチ案」まで自動化、適用は人が判断。
- AIをCI/CDに載せるなら、外部入力とシークレットの分離が必須。

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
