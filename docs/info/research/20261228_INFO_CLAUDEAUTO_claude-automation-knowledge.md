作成日: 2026-12-28 / STATUS: INFO / TOPIC: CLAUDEAUTO

# Claude / Claude Code 業務自動化ナレッジ（週次 2026-12-28）

## 今週のテーマ
年末のため「毎月の定型資料づくりをスキルに閉じ込める」実例と、「AIが作った資料・集計を検証する」観点を中心に紹介します。あわせて、CI/CD（継続的インテグレーション/デリバリー：自動テスト・配備の仕組み）におけるAIエージェントのセキュリティ、Playwright（ブラウザ自動操作ツール）によるQA自動化も取り上げます。

## 1. ITインフラ運用のルーティン自動化（Excel・PPT資料）

### 1-1. Claude Codeのスキル機能で月次報告（Excel→PowerPoint）を自動化
- 出典: https://tinoue-benefit.work/2026/05/22/claude%e3%82%b9%e3%82%ad%e3%83%ab%e6%a9%9f%e8%83%bd%e3%81%a7%e6%9c%88%e6%ac%a1%e5%a0%b1%e5%91%8a%e8%b3%87%e6%96%99%e3%82%92%e8%87%aa%e5%8b%95%e4%bd%9c%e6%88%90%e3%81%97%e3%81%a6%e3%81%bf%e3%81%9f/
- 内容: SKILL.md（業務手順・ルールを書いたテキスト）に、入出力フォルダ、Excelの列定義、スライド構成、配色・フォントを書いておくと、「月次報告を作って」の一言で4枚構成のPPTXが生成されるという検証記事です。
- 便利な点: 担当者が変わっても同じ書式・品質になり、属人化を防げます。SKILL.mdを共有フォルダに置いて配れば、チーム展開も容易です。運用レポート（稼働率・障害件数の月次報告など）にそのまま応用できます。
- 注意点: SKILL.mdに書いていない判断はAIが独自に行います。Excelのシート名・列名が月ごとにぶれると読み込みに失敗するため、先にフォーマットを統一してください。

### 1-2. 非エンジニア向け：Excel集計とパワポ作成の実例と検証手順
- 出典: https://enthriver.net/2026/12/08/claude-code-non-engineer-excel/
- 内容: 3か月分のCSV集計を題材に、(1)まず調べるだけ頼む、(2)ルールを決めて集計、(3)スライド化、と段階を分ける進め方を紹介。「合計は数式で」「元ファイルは変更しない」など指示の5要素（対象・形・ルール・禁止・確認方法）も整理されています。
- 便利な点: 最初のスライドに「円」の折り返し重なりや、グラフ軸の日本語ラベル欠落（フォント未指定が原因）があった事例が正直に書かれており、生成物を目視確認する重要性が分かります。件数→総額→抜き取り→除外理由→名寄せの検算手順は、そのまま運用レポートの品質チェックに使えます。
- 注意点: 顧客情報や給与を含むファイルは、送信してよいか事前に決めてから渡してください。

## 2. セキュリティ運用の自動化・CI/CD

### 2-1. CI/CDにAIエージェントを入れる際のリスク（Microsoft Security Blog）
- 出典: Microsoft Security Blog「Securing CI/CD in an agentic world: Claude Code Github action case」（2026年6月公開。URLは検索結果の経由リンクのため、タイトルで検索して確認してください）
- 内容: Claude Code GitHub Actionのように、プルリクエストの差分・タイトル・説明を読んで動くAIは、そこに仕込まれた悪意ある指示（プロンプトインジェクション）の影響を受けうる、という整理です。
- 便利な点: 自動レビューを導入する前に、権限の最小化やトリガー条件を見直す観点が得られます。
- 注意点: 検索結果の要約を基にしており、全文は未精読です。導入前に原文と公式ドキュメントを確認してください。

## 3. Playwright・QA自動化

### 3-1. Playwright CLI用スキル（公式ドキュメント）
- 出典: https://playwright.dev/agent-cli/skills
- 内容: コーディングエージェントがplaywright-cliを正しく使うための参照資料（スキル）を、作業フォルダの `.claude/skills/playwright-cli` にコピーして使う仕組みです。
- 便利な点: ブラウザ操作の作法をエージェントに事前学習させられ、管理画面の定期確認やスクリーンショット取得の自動化に応用できます。
- 注意点: 認証情報はスキルや指示文に書かず、環境変数などで渡してください。

### 3-2. Claude CodeでQA自動化（スキル＋Playwright＋CI）
- 出典: https://towardsai.com/p/machine-learning/how-to-use-claude-code-for-qa-automation-skills-playwright-and-ci
- 内容: `/init` でプロジェクトを読ませ、Playwright MCP（Model Context Protocol：AIと外部ツールをつなぐ規格）を接続し、チームのテスト作法をskill.mdに書く流れの解説です。
- 便利な点: 手順を実行させたうえで@playwright/testのテストコードに落とさせられるため、手作業の確認を回帰テストへ変換できます。
- 注意点: 2026年8月時点の記事のため、コマンド名等は最新ドキュメントで再確認してください。

## 今週のまとめ
- 定型資料は「SKILL.md＋入出力フォルダ固定」で再現性が出る。
- 生成物は必ず開いて確認し、件数・総額で検算する。
- CI/CDへAIを入れるなら、権限とトリガーの設計が先。

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
