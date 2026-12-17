作成日: 2026-12-17 / STATUS: INFO / TOPIC: TRENDING

# GitHub 週次トレンド（2026-12-17 版）

比較期間: 2026-12-10 → 2026-12-17（前週比）。GitHub 公式 REST Search API で取得。
掲載基準: スター数 10,000 以上・開発者向け。優先トピック（go / rust / typescript / python / nextjs / claude / hermes-agent）は 1 万未満でも注目枠として別掲します。
用語: **riser**＝前週よりスターが大きく増えたリポジトリ、**newcomer**＝今週あらたに監視プール（約419件）へ入ったリポジトリ（新規作成とは限りません）。

## 今週のポイント
- AI コーディングエージェント（Claude Code / Codex 等）を「操作・管理・拡張」する周辺ツールが上位を独占。
- 最大の伸びは **stablyai/orca**（+19,230）。Hermes Agent 関連トピックも付与されています。
- 優先トピック該当は計30件。`NousResearch/hermes-agent`（Hermes Agent 本体）も +3,797 で riser 入りしました。

## 1. Risers（スター増加 上位15件）

### stablyai/orca ― +19,230 / 191,383★ / TypeScript
- 概要: 自分の契約（Claude Code, Codex 等）で複数のボットを同時運用するエージェント IDE。デスクトップ・モバイル・リモート実行に対応。
- 注目理由: 週間増加数が最大。トピックに hermes-agent / openclaw を含む。
- 特徴: worktree 活用、swarm（群制御）、ターミナル統合。
- https://github.com/stablyai/orca

### ccch1mneyyy/dsh-Go ― +17,506 / 61,187★ / Dart
- 概要: DeepSeek Harness をスマホ本体で動かし、PC も遠隔操作できるアプリ（中国語説明）。
- 注目理由: 短期間での急伸。公開物の内容は利用前に要確認。
- https://github.com/ccch1mneyyy/dsh-Go

### heygen-com/hyperframes ― +11,224 / 109,493★ / TypeScript
- 概要: オープンソースの AI 動画エディタ。HTML を書いて動画を生成・リメイク。Claude Code / Codex と連携可。
- https://github.com/heygen-com/hyperframes

### pingdotgg/t3code ― +8,150 / 103,700★ / TypeScript
- 概要: Claude Code や Codex 等を PC・スマホから操作する UI。
- https://github.com/pingdotgg/t3code

### morluto/rea ― +7,151 / 502,629★ / TypeScript
- 概要: アプリの挙動からネイティブバイナリまで何でも解析（リバースエンジニアリング）し再構築するツール。
- 注目理由: 50 万スター超の巨大リポジトリ。Rust / Python も使用。
- https://github.com/morluto/rea

### DietrichGebert/ponytail ― +6,860 / 215,216★ / JavaScript
- 概要: AI エージェントを「最も怠惰なシニア開発者」のように考えさせ、不要なコードを書かせない指示セット。
- https://github.com/DietrichGebert/ponytail

### mksglu/context-mode ― +6,306 / 42,046★ / JavaScript
- 概要: ツール出力をコンテキストに入れない無料ローカルプラグイン。SQLite FTS5 検索で「コンテキスト内のバイト数 99% 減」をうたう。
- https://github.com/mksglu/context-mode

### mattpocock/skills ― +6,299 / 350,529★ / Shell
- 概要: 「現場のエンジニア向け」エージェント用スキル集（作者の .agents ディレクトリ由来）。
- https://github.com/mattpocock/skills

### Niko1221/Strata ― +5,693 / 65,285★ / C++
- 概要: 大規模 AI モデルを一般的な PC で動かす推論エンジン。Windows/Linux/Mac にワンクリック導入、Intel/AMD/Nvidia/Apple 対応とのこと。
- https://github.com/Niko1221/Strata

### tt-a1i/archify ― +4,471 / 111,787★ / JavaScript
- 概要: アイデア・計画・コードベースを 10 種類の図や 1 ページ回答に変換。アーキテクチャ診断、PR ウォークスルーも。
- https://github.com/tt-a1i/archify

### cloudflare/security-audit-skill ― +4,396 / 88,491★ / JavaScript
- 概要: 多段階のセキュリティ監査を行うコーディングエージェント用スキル。結果は機械可読で独立検証される。
- https://github.com/cloudflare/security-audit-skill

### langbot-app/LangBot ― +4,119 / 25,529★ / Python
- 概要: Discord / Slack / LINE / Telegram / 企業微信などのチャットで動く AI エージェント基盤（ワークフロー・知識ベース・プラグイン）。
- https://github.com/langbot-app/LangBot

### debpalash/VoiceStudio ― +3,820 / 129,399★ / Python
- 概要: 完全ローカルで使える ElevenLabs 代替。音声クローン、動画吹き替え、文字起こし、オーディオブック作成。
- https://github.com/debpalash/VoiceStudio

### NousResearch/hermes-agent ― +3,797 / 273,827★ / Python
- 概要: 「共に成長するエージェント」。Prime が動いている Hermes Agent 本体。
- https://github.com/NousResearch/hermes-agent

### obra/superpowers ― +3,725 / 339,591★ / Shell
- 概要: エージェント向けスキルフレームワーク兼ソフトウェア開発メソドロジー。
- https://github.com/obra/superpowers

## 2. Newcomers（今週プール入り・1 万★以上）

- **yangshun/tech-interview-handbook** 144,009★ / TypeScript ― 技術面接対策の資料集。 https://github.com/yangshun/tech-interview-handbook
- **d3/d3** 114,148★ / Shell ― SVG・Canvas・HTML によるデータ可視化の定番。 https://github.com/d3/d3
- **Anduin2017/HowToCook** 104,900★ ― プログラマーのための家庭料理ガイド。 https://github.com/Anduin2017/HowToCook
- **KnowifyLab/Understand-Anything** 96,778★ / TypeScript ― あらゆるコードを探索・質問できる対話型ナレッジグラフに。 https://github.com/KnowifyLab/Understand-Anything
- **MunGell/awesome-for-beginners** 92,553★ ― 初心者向けプロジェクト集。 https://github.com/MunGell/awesome-for-beginners
- **openai/openai-cookbook** 78,407★ / Jupyter Notebook ― OpenAI API の例とガイド。 https://github.com/openai/openai-cookbook
- **redis/redis** 78,021★ / C ― リアルタイムデータ向けキャッシュ・データ構造サーバ。 https://github.com/redis/redis
- **asgeirtj/system_prompts_leaks** 74,814★ / JavaScript ― 主要チャットボットのシステムプロンプト流出集（真正性は未検証）。 https://github.com/asgeirtj/system_prompts_leaks
- **dani-garcia/vaultwarden** 72,788★ / Rust ― Rust 製の Bitwarden 互換サーバ。 https://github.com/dani-garcia/vaultwarden
- **gogs/gogs** 48,052★ / Go ― 自前で Git サービスを立てる軽量ツール。 https://github.com/gogs/gogs
- **BaaRai/ARTEX** 44,794★ / Go ― AI 自律ペネトレーションテストシステム（自己ホスト型）。利用は許可された環境に限ること。 https://github.com/BaaRai/ARTEX
- **KnifeLemon/Filee** 37,235★ / C# ― 300 以上の形式をオフライン変換する無料ファイルコンバータ。 https://github.com/KnifeLemon/Filee
- **cft0808/edict** 17,173★ / Python ― OpenClaw 用マルチエージェント編成システム（9 エージェント＋ダッシュボード）。 https://github.com/cft0808/edict

## 3. 優先トピック注目枠（1 万★未満）
- **i18next/next-i18next** 6,169★ / TypeScript（nextjs）― Next.js 向け多言語対応。 https://github.com/i18next/next-i18next
- **ln-dev7/circle** 4,810★ / TypeScript（nextjs）― Linear 風のプロジェクト管理 UI（Next.js + shadcn/ui）。 https://github.com/ln-dev7/circle
- **denialwm/denial** 1,811★ / Rust ― ガラス効果・3 種レイアウトを持つ Wayland コンポジタ。 https://github.com/denialwm/denial

## 4. 優先トピックの動き
- **claude**: orca, hyperframes, t3code, ponytail, context-mode, archify など多数。エージェント周辺ツールの週間増加が目立つ。
- **hermes-agent**: orca（+19,230）と hermes-agent 本体（+3,797）が該当。
- **typescript**: 上位 riser の大半が TypeScript。
- **python**: LangBot, VoiceStudio, hermes-agent。
- **go / rust / nextjs**: gogs, ARTEX（go）、vaultwarden, denial（rust）、next-i18next, circle（nextjs）が newcomer 側で登場。

## 注意
- スター数は人気の指標であり品質・安全性の保証ではありません。導入前にライセンス、作者、コード内容の確認を推奨します。
- 説明文は GitHub の記載を要約したもので、機能は未検証です。

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
