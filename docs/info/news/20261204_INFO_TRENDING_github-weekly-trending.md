作成日: 2026-12-04 / STATUS: INFO / TOPIC: TRENDING

# GitHub 週次トレンド（2026-12-04 版）

- 比較対象: 前回データ（2026-11-19）との差分（今回は約2週間分の増加）
- 調査対象プール: 435 リポジトリ（スター 10,000 以上）
- 取得方法: GitHub 公式 REST Search API（スター数は取得時点の値）
- 掲載基準: スター 10,000 以上・開発者向け。1 万未満でも優先トピック（go / rust / typescript / python / nextjs / claude / hermes-agent）は「注目枠」で別記載。

## 今週のポイント

- **「AI エージェントを操る道具」が圧倒的**。Claude Code / Codex を複数同時に動かす基盤（orca, t3code）、エージェントに「スキル」を足す仕組み（skills 系）が上位を占めました。
- **「スキル（Skills）」＝エージェントに追加で教える作業手順書**。mattpocock/skills、ponytail、hallmark など、設計・デザイン・コーディング作法を配るリポジトリが伸びています。
- 「無料でモデルを使う」系（dsh-our-free-model、free-claude-code、freellmapi）も急伸。ただし第三者提供の無料中継は**規約違反・情報漏えいの恐れ**があるため、利用前に提供元と利用条件を必ず確認してください。

## 1. 伸びたリポジトリ（Risers：前回比のスター増加順）

### stablyai/orca（+26,724 ⭐ / 計 156,342）
- 言語: TypeScript / [リンク](https://github.com/stablyai/orca)
- 概要: 自分の契約している Claude Code・Codex などのボット群を、デスクトップ／モバイル／リモート環境から一括運用するツール。
- 注目理由: 今週の増加数トップ。トピックに **hermes-agent** を含み、当環境とも近い領域。
- 特徴: git の worktree（作業ツリー分離）で複数エージェントを並列実行、ターミナル統合。

### pingdotgg/t3code（+23,276 ⭐ / 計 89,396）
- 言語: TypeScript / [リンク](https://github.com/pingdotgg/t3code)
- 概要: Claude Code や Codex を、PC やスマホのどこからでも操作する UI。
- 注目理由: 約 1.35 倍にスター増。スマホからエージェントを操る需要の高まりを示す。

### morluto/rea（+19,955 ⭐ / 計 489,493）
- 言語: TypeScript / [リンク](https://github.com/morluto/rea)
- 概要: エージェントを使ってアプリの挙動からネイティブバイナリまでリバースエンジニアリングする。
- 注目理由: スター 48 万超の巨大リポジトリで、なお増加が続く。トピックは rust / typescript / python / claude。
- 注意: 解析対象の利用許諾・法令（著作権等）を守って使うこと。

### Ebony-Vinyl/dsh-our-free-model（+13,351 ⭐ / 計 94,190）
- 言語: JavaScript / [リンク](https://github.com/Ebony-Vinyl/dsh-our-free-model)
- 概要: 「dsh」にプラグインを入れるだけで、登録・API キーなしで DeepSeek や Kimi 系モデルが無制限・無料で使えると謳う。
- 注意: 提供元が不明確な無料中継は、入力内容が第三者に送られる可能性あり。業務・機密データには使わない。

### firecrawl/firecrawl（+13,023 ⭐ / 計 216,835）
- 言語: TypeScript / [リンク](https://github.com/firecrawl/firecrawl)
- 概要: Web ページを取得・整形してエージェントに渡す「Web データ基盤」。
- 注目理由: エージェントの Web 検索・クロール部品として定番化。

### mattpocock/skills（+11,466 ⭐ / 計 339,429）
- 言語: Shell / [リンク](https://github.com/mattpocock/skills)
- 概要: TypeScript 界隈で著名な開発者が、自身の `.agents` ディレクトリのスキル集を公開。
- 注目理由: 実務者の「作法」をそのまま取り込めるため。

### cathrynlavery/diagram-design（+10,674 ⭐ / 計 79,143）
- 言語: HTML / [リンク](https://github.com/cathrynlavery/diagram-design)
- 概要: Claude Code・Codex・Cursor 等で使える、図解（ダイアグラム）生成スキル。54 種のデザイン。

### HKUDS/CLI-Anything（+10,604 ⭐ / 計 70,948）
- 言語: Python / [リンク](https://github.com/HKUDS/CLI-Anything)
- 概要: あらゆるソフトを CLI（コマンド操作）化して、エージェントが扱えるようにする試み（CLI-Hub 付き）。

### storytold/craft-anything（+10,438 ⭐ / 計 48,579）
- 言語: Rust / [リンク](https://github.com/storytold/craft-anything)
- 概要: ソフトの仕組みを理解し、自分用に作り直すためのツール。2026-10-31 作成の新顔で、約 1 か月で 4.8 万スター。

### DietrichGebert/ponytail（+10,143 ⭐ / 計 204,821）
- 言語: JavaScript / [リンク](https://github.com/DietrichGebert/ponytail)
- 概要: 「最も怠け者のシニア開発者」のように考えさせ、書かないで済むコードは書かせない、というスキル。

### その他の増加（+10,000 未満）
- mvanhorn/last30days-skill（+10,022 / 計 80,644 / Python）: Reddit・X・YouTube などを横断し直近 30 日の話題を調べるスキル。
- affaan-m/ECC（+9,468 / 計 316,530 / JavaScript）: エージェント運用の最適化一式（スキル・記憶・セキュリティ）。
- heygen-com/hyperframes（+8,929 / 計 95,827 / TypeScript）: オープンソースの AI 動画編集。
- Nutlope/hallmark（+8,929 / 計 66,856 / CSS）: 「AI くささ」のないデザインを促すスキル。
- debpalash/VoiceStudio（+8,809 / 計 122,798 / Python）: 完全ローカルで動く ElevenLabs 代替（音声クローン・吹替）。

## 2. 新規ランクイン（Newcomers：今回プールに初登場）

2週間分の差分と集計範囲の関係で、古参の定番も「初登場」として含まれます。

- [obra/superpowers](https://github.com/obra/superpowers)（332,790 ⭐ / Shell）: エージェント向けスキル群とソフト開発手法。
- [Snailclimb/JavaGuide](https://github.com/Snailclimb/JavaGuide)（159,786 ⭐ / JavaScript）: Java・バックエンド面接ガイド（中国語）。
- [d3/d3](https://github.com/d3/d3)（114,079 ⭐）: SVG・Canvas でデータを可視化する定番ライブラリ。
- [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)（93,790 ⭐ / Python）: PDF・画像を AI 向け構造化データにする OCR。
- [MunGell/awesome-for-beginners](https://github.com/MunGell/awesome-for-beginners)（92,112 ⭐）: 初心者向け OSS 案件の一覧。
- [ventoy/Ventoy](https://github.com/ventoy/Ventoy)（81,467 ⭐ / C）: 1 つの USB で複数 OS の ISO を起動。
- [anuraghazra/github-readme-stats](https://github.com/anuraghazra/github-readme-stats)（79,847 ⭐ / JavaScript）: README に統計カードを動的表示。
- [remotion-dev/remotion](https://github.com/remotion-dev/remotion)（77,637 ⭐ / TypeScript）: React で動画をプログラム生成。
- [FuelLabs/fuel-core](https://github.com/FuelLabs/fuel-core)（56,721 ⭐ / Rust）: Fuel v2 のフルノード実装。
- [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)（38,167 ⭐ / Dart）: DeepSeek Harness をスマホで動かし PC を遠隔操作。2026-10 作成の新顔。
- [vorssaint/vorssaint-utils](https://github.com/vorssaint/vorssaint-utils)（37,501 ⭐ / Swift）: macOS メニューバー用ツール集。
- [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills)（37,153 ⭐ / Python）: MITRE ATT&CK 等に対応したセキュリティ用 817 スキル。
- [Leey21/awesome-ai-research-writing](https://github.com/Leey21/awesome-ai-research-writing)（36,533 ⭐）: AI を使った研究論文執筆のまとめ。
- [freestylefly/awesome-gpt-image-2](https://github.com/freestylefly/awesome-gpt-image-2)（36,425 ⭐ / JavaScript）: GPT Image 向けプロンプト・事例集。

## 3. 優先トピック注目枠（スター 1 万未満・新規）

- [op7418/CodePilot](https://github.com/op7418/CodePilot)（6,538 ⭐ / TypeScript）: 複数モデル対応のエージェント用デスクトップクライアント。MCP・スキル拡張可。topics: nextjs, claude。
- [ethanniser/NextFaster](https://github.com/ethanniser/NextFaster)（4,879 ⭐ / TypeScript）: Next.js の高速 EC テンプレート。
- [nix-community/awesome-nix](https://github.com/nix-community/awesome-nix)（5,569 ⭐）: Nix 資料集。
- [NixOS/nixops](https://github.com/NixOS/nixops)（2,221 ⭐ / Python）: NixOS マシンへのデプロイツール。

※ 1 万以上の優先トピック新規: [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori)（18,008 ⭐ / Python、エージェント向け記憶基盤）、[gin-gonic/gin](https://github.com/gin-gonic/gin)（89,698 ⭐ / Go）、[elie222/rakazo](https://github.com/elie222/rakazo)（11,007 ⭐ / TypeScript、topics に hermes-agent）、[primefaces/primeng](https://github.com/primefaces/primeng)（12,487 ⭐ / TypeScript）、[dotansimha/graphql-code-generator](https://github.com/dotansimha/graphql-code-generator)（11,273 ⭐ / TypeScript）。

## 4. 優先トピック別の動き

- **claude**: 約 20 件がヒット（orca, t3code, diagram-design, ponytail, hallmark, ECC 等）。スキル集が中心。
- **hermes-agent**: stablyai/orca、elie222/rakazo が topics に含む。
- **typescript**: orca, t3code, firecrawl, hyperframes, remotion など。
- **python**: CLI-Anything, VoiceStudio, PaddleOCR, Memori など。
- **rust**: craft-anything（新顔）, fuel-core, impeccable など。
- **go**: gin, magpie（複数契約プランの共有化）, alibaba/open-code-review。
- **nextjs**: CodePilot, NextFaster（いずれも 1 万未満）。

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
