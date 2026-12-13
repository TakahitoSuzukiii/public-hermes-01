作成日: 2026-12-14 / STATUS: INFO / TOPIC: CLAUDEAUTO

# Claude / Claude Code 業務自動化ナレッジ（週次 2026-12-14）

## 今週のテーマ

今週は「資料作成の自動化（Excel・PowerPoint）」「セキュリティレビューの自動化」「CI/CD（Continuous Integration / Continuous Delivery：継続的結合・継続的提供）とPlaywright（ブラウザ自動操作ツール）」「awesome系まとめリポジトリ」の4軸で、前週までと重ならない記事を選びました。各記事は検索結果で確認できた概要をもとに、要約・考察は自分の言葉で書いています（全文転載なし）。内容の詳細・最新性は必ず出典で確認してください。

## 1. 資料作成の自動化（Excel・PowerPoint）【優先度：高】

### 1-1. Claude Cowork で Excel・PowerPoint・文書を自動生成
- 出典: https://www.oflight.co.jp/ja/columns/claude-cowork-excel-ppt-document-automation-2026
- Claude Cowork（Claudeのデスクトップ向けエージェント機能）は、数式が動くExcelや構造化された文書を自然言語の指示で作れる、という趣旨の解説です。コピペ中心の定例レポート作りを「指示→成果物」に置き換える流れが具体例つきで紹介されています。
- 注意点: 生成された数式・数値は必ず人が検算すること。社内データを渡す前に取り扱いルールを確認。

### 1-2. Claude Code × python-pptx × openpyxl で月次KPI資料をワンコマンド生成
- 出典: https://aurant-technologies.com/blog/claude-excel-powerpoint-28013/
- python-pptx（PowerPointをPythonで操作するライブラリ）とopenpyxl（Excelを操作するライブラリ）をClaude Codeに書かせ、月次KPIのExcelから役員向けスライドを自動生成する仕組みの解説です。コード全文付きとのことで、サーバ運用の月次報告（稼働率・障害件数・パッチ適用状況）への転用がしやすい構成です。
- 注意点: 一度スクリプト化すれば再現性が高い反面、テンプレートのレイアウト崩れは目視確認が必要。

### 1-3. Claude Code でExcelレポートを自動生成（openpyxlで集計・グラフ）
- 出典: https://www.ai-agent-x.com/media/claude-code-excel-report/
- 週次営業レポートなどを例に、集計・グラフ挿入・書式設定をopenpyxlで自動化する手順を整理した記事です。運用保守の「週次ログ集計→グラフ付きExcel」にそのまま置き換えられます。
- 注意点: 例は営業レポート中心。インフラ向けは入力データ（監視CSV等）に合わせた調整が必要。

## 2. セキュリティ運用の自動化【優先度：高】

### 2-1. Claude Code の自動セキュリティレビュー（/security-review ＋ GitHub Actions）
- 出典: https://support.claude.com/ja/articles/11932705-claude-codeの自動セキュリティレビュー
- Anthropic公式ヘルプ。`/security-review` コマンドと GitHub Actions を使い、コード中の脆弱性を検出・修正提案させる方法を説明しています。PR（Pull Request：変更提案）ごとに自動で一次チェックが走るため、レビュー待ちの時間短縮に有効です。
- 注意点: AIの指摘は網羅的ではなく、既存の静的解析（SAST）や人のレビューの代替ではなく補完として使う。

### 2-2. Claude Security（脆弱性スキャン→検証→パッチ提案）
- 出典: https://code.claude.com/docs/ja/claude-security / https://claude.com/ja/product/claude-security
- コードベースをスキャンし、検出結果を検証したうえで、確認・承認できるパッチを提案する機能です。製品ページではClaude Enterprise向けのパブリックベータと記載されています。ゼロデイ（未公開脆弱性）報道後に「自社コードに該当箇所があるか」を素早く洗う用途が考えられます。
- 注意点: ベータ版かつ提供プランが限定的。導入前に対象プラン・データの扱いを確認。

### 2-3. Claude Code のセキュリティ設計（権限モード）
- 出典: https://code.claude.com/docs/ja/security
- 公式ドキュメント。autoモード（別の分類器モデルが操作を事前審査し、危険なものをブロック）など権限モードの考え方が載っています。運用自動化にエージェントを使う際の「どこまで任せるか」の線引きに必読です。
- 注意点: 本番サーバへ触らせる場合は、権限を最小にし、書き込み系は人の承認を挟む運用を推奨。

## 3. CI/CD・Playwright・インフラ自動化【優先度：中】

### 3-1. Claude Code × GitHub Actions 連携ガイド（anthropics/claude-code-action@v1）
- 出典: https://timewell.jp/columns/claude-code-github-actions-integration
- 公式Actionの導入手順、PR自動レビュー、Issue対応、セキュリティとコスト最適化をYAML例つきで整理した記事です。
- 注意点: Actionに渡すシークレット（APIキー）はリポジトリのSecretsで管理し、ログや設定ファイルに直書きしない。

### 3-2. Claude Code × Playwright MCPでE2Eテストを自律生成
- 出典: https://qiita.com/kenimo49/items/7a200b11db78d05425e9
- Playwright MCP（Model Context Protocol：AIと外部ツールをつなぐ共通規格）を接続すると、テストの生成→実行→失敗分析→修正までClaude Codeが進めてくれたという検証記事です。E2E（End-to-End：画面操作を通した総合）テストの保守負担軽減が期待できます。
- 注意点: 個人の検証事例のため、自社環境での再現確認が前提。

### 3-3. Claude Code DevOps自動化導入ガイド
- 出典: https://claudecode.digirise.ai/blog/claude-code-devops-deployment-automation
- GitLab CI／GitHub Actions連携、Terraform／Ansible（構成管理ツール）の生成、ロールバック戦略まで体系的にまとめた導入記事です。
- 注意点: 生成したIaC（Infrastructure as Code）は必ずplan／dry-runで差分を確認してから適用。

## 4. awesome系リポジトリ【優先度：低】

- 出典: https://github.com/hesreallyhim/awesome-claude-code ／ https://github.com/ComposioHQ/awesome-claude-skills ／ https://github.com/rohitg00/awesome-claude-code-toolkit
- Claude Codeのスキル・エージェント・フック・MCP設定などを集めた一覧です。検索結果上では、toolkit系は多数のagents/skills/pluginsを収録するとされています。
- 注意点: 外部スキルは導入前にStar数・作者・ライセンス・スクリプト内容（不審な外部通信等）を確認すること。特に「curlでインストールスクリプトを実行」型は中身を読んでから。

## 今週のまとめ

- 月次・週次のExcel／PPT報告は、Claude Code＋Pythonライブラリで「ワンコマンド化」できる。
- セキュリティは /security-review ＋ GitHub Actions で一次チェックを自動化し、人は判断に集中。
- 運用に使う権限モードの理解（公式security docs）が導入の前提。

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
