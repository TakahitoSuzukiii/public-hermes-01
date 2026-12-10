作成日: 2026-12-10 / STATUS: INFO / TOPIC: TRENDING

# GitHub 週次トレンド（2026-12-10 版）

- 比較対象: 前回データ（2026-12-04）との差分
- 取得方法: GitHub 公式 REST Search API（候補プール 433 件）
- 掲載基準: スター 10,000 以上・開発者向け。ただし優先トピック（go / rust / typescript / python / nextjs / claude / hermes-agent）は 1 万未満でも「注目枠」として別記載
- 用語: **スター**＝GitHub 上の「お気に入り」数。人気の目安。**Riser**＝前回よりスターが大きく増えたリポジトリ。**Newcomer**＝今回のプールに新しく入ったリポジトリ（※古くからある定番が初めてプールに入っただけの場合も含む）

## 今週のまとめ

- 上位の伸びは **AI コーディングエージェント周辺**（Claude Code / Codex などを束ねる・拡張するツール、スキル集）が独占。
- 優先トピックのうち `claude` が最も多く、`hermes-agent` は stablyai/orca が該当。NousResearch/hermes-agent 本体は 27 万スターで高水準（今週の急伸ランキングには入らず）。
- Newcomers は新規リポジトリではなく、定番の学習資料・セキュリティツールがプール入りしたもの中心。

## 🚀 Risers（前週比スター増 上位）

### 1. stablyai/orca（+15,811 / 172,153★ / TypeScript）
- 概要: Claude Code・Grok・Codex などのボット群を、自分の契約のまま「艦隊」として動かせるツール。デスクトップ・モバイル・リモート実行に対応。
- 注目理由: 今週の伸び最大。複数エージェントを一括管理したい需要を反映。`hermes-agent` トピック付き（優先トピック）。
- 特徴: エージェント IDE／自動化／複数環境対応。
- https://github.com/stablyai/orca

### 2. Niko1221/Strata（+8,660 / 59,592★ / C++）
- 概要: 大型 AI モデルを一般的な PC で動かす推論エンジン。Windows / Linux / Mac にワンクリック導入。
- 注目理由: Intel・AMD・Nvidia・Apple すべてのハードに対応と謳う。2026-09 作成の新しいリポジトリで急成長。
- https://github.com/Niko1221/Strata

### 3. pingdotgg/t3code（+6,154 / 95,550★ / TypeScript）
- 概要: Claude Code や Codex を、どの PC・スマホからでも操作するためのツール。
- 注目理由: エージェントの遠隔操作需要。優先トピック: typescript, claude。
- https://github.com/pingdotgg/t3code

### 4. morluto/rea（+5,985 / 495,478★ / TypeScript）
- 概要: アプリの挙動からネイティブバイナリまで解析（リバースエンジニアリング）し、再構築を支援するエージェントスキル。
- 注目理由: 49 万スターと突出。優先トピック: rust, typescript, python, claude。※規模が極端に大きいため、利用前に内容の確認を推奨。
- https://github.com/morluto/rea

### 5. ccch1mneyyy/dsh-Go（+5,514 / 43,681★ / Dart）
- 概要: DeepSeek Harness をスマホ上で動かし、PC も遠隔操作できるアプリ（Flutter 製、中国語リポジトリ）。
- https://github.com/ccch1mneyyy/dsh-Go

### 6. VoltAgent/awesome-design-md（+5,400 / 138,571★）
- 概要: 有名ブランドのデザインシステムを DESIGN.md 形式でまとめた集。プロジェクトに置くと、コーディングエージェントが同じ見た目の UI を生成。
- https://github.com/VoltAgent/awesome-design-md

### 7. mattpocock/skills（+4,801 / 344,230★ / Shell）
- 概要: 作者の `.agents` ディレクトリをそのまま公開した、実務エンジニア向けスキル集。
- https://github.com/mattpocock/skills

### 8. affaan-m/ECC（+4,179 / 320,709★ / JavaScript）
- 概要: Claude Code・Codex・Cursor 等向けの、スキル・記憶・セキュリティを備えたエージェント性能最適化システム。優先: claude。
- https://github.com/affaan-m/ECC

### 9. tt-a1i/archify（+3,959 / 107,316★ / JavaScript）
- 概要: アイデア・計画・コードベースを、10 種類の図やワンページ解説に変換するエージェントスキル。優先: claude。
- https://github.com/tt-a1i/archify

### 10. DietrichGebert/ponytail（+3,535 / 208,356★ / JavaScript）
- 概要: AI に「一番怠け者の熟練開発者」のように考えさせ、不要なコードを書かせない方針のスキル。優先: claude。
- https://github.com/DietrichGebert/ponytail

### 11〜15（要点のみ）
- nextlevelbuilder/ui-ux-pro-max-skill（+3,357 / 162,087★ / Python）: UI/UX デザイン知見を AI に与えるスキル。https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- obra/superpowers（+3,076 / 335,866★ / Shell）: エージェント向けスキルフレームワーク兼開発手法。https://github.com/obra/superpowers
- pbakaus/impeccable（+2,882 / 124,899★ / Rust）: コーディングエージェントにデザイン語彙を教える。https://github.com/pbakaus/impeccable
- debpalash/VoiceStudio（+2,781 / 125,579★ / Python）: 完全ローカルで動く ElevenLabs 代替（音声クローン等）。https://github.com/debpalash/VoiceStudio
- storytold/craft-anything（+2,749 / 51,328★ / Rust）: ソフトの仕組みを理解し自作を支援。https://github.com/storytold/craft-anything

## 🆕 Newcomers（今回プール入り・スター 1 万以上）

- ossu/computer-science（212,449★ / HTML）: 無料で独学できるコンピュータサイエンス学習カリキュラム。https://github.com/ossu/computer-science
- Chalarangelo/30-seconds-of-code（129,715★ / JavaScript）: 短い技術記事・スニペット集。https://github.com/Chalarangelo/30-seconds-of-code
- papers-we-love/papers-we-love（112,261★ / Shell）: CS 論文を読み議論するコミュニティ。https://github.com/papers-we-love/papers-we-love
- swisskyrepo/PayloadsAllTheThings（83,386★ / Python）: Web セキュリティ診断・CTF 用ペイロード集。https://github.com/swisskyrepo/PayloadsAllTheThings
- Z4nzu/hackingtool（82,546★ / Python）: ハッキングツール詰め合わせ。※悪用厳禁、自分の環境や許可範囲のみで。https://github.com/Z4nzu/hackingtool
- AppFlowy-IO/AppFlowy（80,216★ / Dart）: Notion の OSS 代替、AI 協働ワークスペース。https://github.com/AppFlowy-IO/AppFlowy
- doocs/advanced-java（79,203★ / Java）: Java バックエンド面接・高並行／分散の知識まとめ（中国語）。https://github.com/doocs/advanced-java
- MHSanaei/3x-ui（51,515★ / Go）: 多プロトコル対応のプロキシ管理パネル。優先: go。https://github.com/MHSanaei/3x-ui
- LeCoupa/awesome-cheatsheets（46,765★ / JavaScript）: 言語・ツールのチートシート集。https://github.com/LeCoupa/awesome-cheatsheets
- PDFMathTranslate/PDFMathTranslate（38,967★ / Python）: レイアウトを保ったまま論文 PDF を翻訳。https://github.com/PDFMathTranslate/PDFMathTranslate
- elementalsouls/Claude-BugHunter（37,272★ / Python）: バグハンティング／レッドチーム向け Claude Code スキル集（85 スキル）。許可された範囲での利用が前提。https://github.com/elementalsouls/Claude-BugHunter

## ⭐ 優先トピック注目枠（1 万未満）

- vercel/next-forge（7,813★ / TypeScript）: Next.js アプリ向け本番水準の Turborepo テンプレート。優先: typescript, nextjs。https://github.com/vercel/next-forge
- sadmann7/skateshop（5,418★ / TypeScript）: Next.js 製のマルチストア EC（店舗ごとにサブドメイン）。優先: typescript, nextjs。https://github.com/sadmann7/skateshop

## 🎯 優先トピック該当（主なもの）

- hermes-agent: stablyai/orca、NousResearch/hermes-agent（270,030★）
- claude: anthropics/skills（206,643★）、ECC、ponytail ほか多数
- typescript: firecrawl/firecrawl（218,895★）、deepseek-ai/deepseek-harness（293,030★）
- python: yt-dlp/yt-dlp（214,440★）、unslothai/unsloth（83,136★）
- go: mvanhorn/last30days-skill ほか

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
