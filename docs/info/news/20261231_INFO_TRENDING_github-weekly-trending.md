作成日: 2026-12-31 / STATUS: INFO / TOPIC: TRENDING

# GitHub 週次トレンド（2026-12-31 週）

前週（2026-12-24）と比べてスターが増えたリポジトリと、今週新しく集計対象に入ったリポジトリのまとめです。掲載基準はスター10,000以上の開発者向けリポジトリで、優先トピックは1万未満でも「注目枠」に載せています。データはGitHub公式REST Search APIで取得しました。

## ひとことまとめ

- **AIコーディングエージェント（指示するとコードを書くAI）を操作・強化する道具が引き続き中心です。** 首位は前週と同じ `stablyai/orca`（+17,699）です。
- `dsh-Go`、`t3code` のように、スマホやPCからエージェントを操作するアプリが上位です。
- 新規では **Rust製ツール**（Windows用タスクマネージャー `Argus`、AI向け3Dモデリング `sculta`）が目立ちます。

> ⚠ スター数は人気の目安で、品質や安全性の保証ではありません。作成から短期間で数万スターのリポジトリもあるため、導入前に作者・更新状況・ライセンス・中身を確認してください。

## 1. 前週比で伸びたリポジトリ

| リポジトリ | 概要 | 注目理由（前週比） | 主な特徴 | スター数 | 主要言語 |
|---|---|---|---|---|---|
| [stablyai/orca](https://github.com/stablyai/orca) | 複数のAIエージェントをまとめて動かす | +17,699 | PC・スマホ・遠隔実行に対応 | 227,953 | TypeScript |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | スマホでAIエージェントを使うアプリ | +12,156 | スマホ単体で実行、PCの遠隔操作 | 87,095 | Dart |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | AIが自律的に侵入テスト（弱点診断）を行う | +9,276 | 自前サーバーで運用、証拠付きの指摘 | 60,688 | Go |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | Claude CodeやCodexを操作する画面 | +8,622 | どのPC・スマホからも操作 | 119,224 | TypeScript |
| [morluto/rea](https://github.com/morluto/rea) | リバースエンジニアリング（仕組みの解析）支援 | +8,430 | アプリの挙動からバイナリまで解析 | 518,112 | TypeScript |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | AIにWeb上の情報を検索・閲覧させる | +8,292 | Reddit・YouTube等に対応、API料金なしをうたう | 131,675 | Python |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 画面デザインの知識をAIに与えるスキル（手順書） | +7,681 | 複数のAIツールに対応 | 177,204 | Python |
| [mattpocock/skills](https://github.com/mattpocock/skills) | 現役エンジニア向けのAI用スキル集 | +6,572 | 作者が実際に使う手順書を公開 | 363,333 | Shell |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | 声と画面認識でPCを操作するエージェント | +5,693 | 任意のAIモデルを利用可能 | 48,160 | Python |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | AIエージェントの性能を引き出す道具一式 | +4,804 | スキル・記憶・セキュリティ | 332,569 | JavaScript |
| [opendatalab/MinerU](https://github.com/opendatalab/MinerU) | PDFやOffice文書をAIが読みやすい形式に変換 | +4,694 | Markdown・JSON出力、OCR（文字認識） | 90,359 | Python |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | AIで動画を編集・作成 | +4,215 | HTMLを書いてMP4を出力 | 117,514 | TypeScript |
| [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | 有名ブランドのデザイン仕様を分析した文書集 | +4,180 | `DESIGN.md` を置いてAIに画面を作らせる | 149,799 | 指定なし |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | AIのデザイン品質を高める道具 | +4,056 | 批評・監査で「AIっぽい雑さ」を防ぐ | 134,546 | Rust |
| [h4ckf0r0day/obscura](https://github.com/h4ckf0r0day/obscura) | AI向けヘッドレスブラウザ（画面なしで動くブラウザ） | +4,035 | 自動操作・情報収集向け | 47,188 | Rust |

> ⚠ `ARTEX` と `rea` は、自分が所有するか明示的に許可を得た対象にだけ使ってください。無許可の診断や解析は法律や規約に違反する恐れがあります。

## 2. 今週の新規ランクイン（スター1万以上）

「新規」は今週の集計対象に初めて現れたという意味で、最近作られたとは限りません。前週比は次回以降に分かります。

| リポジトリ | 概要 | 注目理由 | 主な特徴 | スター数 | 主要言語 |
|---|---|---|---|---|---|
| [ByteByteGoHq/system-design-101](https://github.com/ByteByteGoHq/system-design-101) | 複雑なシステムの仕組みを図で解説 | 設計の学習・面接対策の定番系教材 | 図解と平易な説明 | 92,183 | 指定なし |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) | 複数のAIモデルを使えるチャットアプリ | 優先: TypeScript / Next.js / Claude | Web・スマホ・PCに対応、従量課金制をうたう | 88,963 | TypeScript |
| [Ray-lea/Argus](https://github.com/Ray-lea/Argus) | Windows用のタスクマネージャー | 優先: Rust（2026年10月作成） | GPUI Kit（画面部品ライブラリ）を使用 | 46,329 | Rust |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | AIエージェント向けの3Dモデリングエンジン | 優先: Rust（2026年12月作成） | 約1.2MB、コマンド操作とMCP（AIと道具の接続規格）に対応 | 42,988 | Rust |
| [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | 自分専用のAIニュース収集ツール | 優先: Python | 情報を絞り込んで通知 | 24,884 | Python |
| [johnpapa/angular-styleguide](https://github.com/johnpapa/angular-styleguide) | Angular（Webアプリの枠組み）の書き方指針 | 優先: Angular | チームで書き方を揃える | 23,557 | Vim Snippet |

## 3. 優先トピック注目枠（新規・スター1万未満）

| リポジトリ | 概要 | 注目理由 | 主な特徴 | スター数 | 主要言語 |
|---|---|---|---|---|---|
| [Devin-AXIS/iPolloWork](https://github.com/Devin-AXIS/iPolloWork) | 人と複数のAIが協働する業務基盤 | TypeScript / Claude / Hermes Agent | 共有プロジェクト、プラグイン、文書や動画の編集 | 7,653 | TypeScript |
| [internet-court/internet-court-skill](https://github.com/internet-court/internet-court-skill) | AI同士の取引に信頼の仕組みを与えるスキル | Claude / Hermes Agent ほか | 権限の委任、支払い、預託、紛争解決 | 7,399 | TypeScript |
| [lingdojo/kana-dojo](https://github.com/lingdojo/kana-dojo) | 日本語学習サイト | TypeScript / Next.js | 初心者の開発参加を歓迎 | 4,086 | TypeScript |
| [bknd-io/bknd](https://github.com/bknd-io/bknd) | 軽量なバックエンド（裏側の仕組み）基盤 | TypeScript / Next.js | FirebaseやSupabaseの代替 | 3,807 | TypeScript |
| [Ryoku-dev/ryoku](https://github.com/Ryoku-dev/ryoku) | インストーラー付きのLinuxデスクトップ環境 | Go / Nix | Arch、Fedora、NixOS等に対応 | 2,489 | Go |

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
