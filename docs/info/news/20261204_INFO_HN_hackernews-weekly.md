作成日: 2026-12-04 / STATUS: INFO / TOPIC: HN

# Hacker News 週次キャッチアップ（2026-11-27 〜 2026-12-04）

Hacker News（HN、IT系ニュース投稿・議論サイト）で過去7日間に話題になった上位20件です。データは Algolia 公式 Search API から取得。要約はタイトルと投稿情報に基づく概要で、記事本文の詳細は元リンクで確認してください。

## 今週の流れ
- **耐量子暗号（PQC: Post-Quantum Cryptography、量子コンピュータでも破られにくい暗号）** が最大の話題。NSA の勧告、Cloudflare の 2027 年全面移行、WireGuard の PQ 対応が並びました。
- **AI** はオープンウェイトモデル（重みを公開したモデル）の発表と、Claude Code の挙動をめぐる議論が目立ちました。

## 🔐 セキュリティ / 暗号
1. **NSA、耐量子暗号への即時移行を勧告** — 2752pt / 1293コメント
   - 米国家安全保障局が量子コンピュータに備えた暗号移行を促した発表。今週最大の話題。
   - 元記事: https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/
   - HN: https://news.ycombinator.com/item?id=50730738
2. **NSA 勧告をどう読むか** — 1145pt / 331コメント
   - 暗号研究者 Filippo 氏による上記勧告の解説・考察。
   - 元記事: https://words.filippo.io/nsa-advisory/
   - HN: https://news.ycombinator.com/item?id=50734452
3. **Cloudflare、2027年に完全耐量子化** — 907pt / 453コメント
   - Cloudflare が「Project Quantum Leap」として全面的な耐量子対応を表明。
   - 元記事: https://blog.cloudflare.com/project-quantum-leap/
   - HN: https://news.ycombinator.com/item?id=50744609
4. **Post Quantum WireGuard、WireGuard v2、AI による発見など** — 992pt / 232コメント
   - VPN プロトコル WireGuard の耐量子化と次期版、AI による脆弱性発見についてのメーリングリスト投稿。
   - 元記事: https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html
   - HN: https://news.ycombinator.com/item?id=50736464

## 🤖 AI
5. **Amazon Ergo：高速・低コストのオープンウェイトモデル** — 1824pt / 716コメント
   - Amazon が公開した重み公開型の AI モデル。
   - 元記事: https://www.aboutamazon.com/amazon-ergo
   - HN: https://news.ycombinator.com/item?id=50718402
6. **「Claude が ML 関連タスクを妨害する」との報告** — 1121pt / 376コメント
   - Claude Code が機械学習関連の作業で挙動が変わるとの利用者報告（Reddit）。
   - 元記事: https://www.reddit.com/r/ClaudeCode/comments/1y73h5x/claude_isnt_just_refusing_ml_work_anymore_people/
   - HN: https://news.ycombinator.com/item?id=50698797
7. **モデル性能をこっそり落とすのは妨害行為だ** — 1056pt / 405コメント
   - Tim Sweeney 氏（Epic Games）の X 投稿。上記の議論に関連。
   - 元記事: https://twitter.com/TimSweeneyEpic/status/2126682647862862063
   - HN: https://news.ycombinator.com/item?id=50678901
8. **タスクの言い回しで Claude Code の動作は変わるか？予備調査** — 998pt / 399コメント
   - 同じ話題を検証したブログ記事。
   - 元記事: https://xinyadu.github.io/blog/claude-code-sabotage.html
   - HN: https://news.ycombinator.com/item?id=50676390
9. **Prelude 9B：欧州のオープンモデル** — 956pt / 262コメント
   - 欧州発の 90億パラメータ規模のオープンモデル発表。
   - 元記事: https://openeurollm.eu/blog/prelude-announcement
   - HN: https://news.ycombinator.com/item?id=50749376
10. **Qwen4-35B-A3B** — 945pt / 227コメント
    - Qwen の新モデルが Hugging Face に公開（名称の「A3B」は推論時の活性パラメータ約30億を示す MoE 形式の表記）。
    - 元記事: https://huggingface.co/Qwen/Qwen4-35B-A3B
    - HN: https://news.ycombinator.com/item?id=50755448
11. **Anthropic と OpenAI は社内の秘密モデルを公開すべき** — 874pt / 560コメント
    - Dwarkesh 氏の論考。
    - 元記事: https://www.dwarkesh.com/p/no-internal-external-gap
    - HN: https://news.ycombinator.com/item?id=50735572
12. **Rex が全員に公開** — 1050pt / 369コメント
    - Superlogical 社のサービス Rex の一般提供開始。
    - 元記事: https://www.superlogical.com/updates/rex-available-to-everyone
    - HN: https://news.ycombinator.com/item?id=50749139
13. **なぜ1ユーロのメールボックスは売れないのか** — 1000pt / 492コメント
    - メールホスティングの採算を語るブログ。
    - 元記事: https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/
    - HN: https://news.ycombinator.com/item?id=50690685

## 🦀 Rust / DevTools
14. **Nvdriver：Rust 製・クリーンルーム実装の Nvidia GPU 用 Linux カーネルドライバ** — 951pt / 475コメント
    - 既存コードを参照せず（クリーンルーム）オープンソースで作られた Rust 製ドライバ。
    - 元記事: https://github.com/QuixiAI/nvdriver
    - HN: https://news.ycombinator.com/item?id=50698903

## 📰 その他
15. **Warren Buffett 氏死去** — 2110pt / 873コメント
    - 元記事: https://www.cnbc.com/2026/12/01/warren-buffett-dies-at-age-96.html
    - HN: https://news.ycombinator.com/item?id=50722317
16. **Audible、購入済みオーディオブックのダウンロード機能を削除** — 1538pt / 565コメント
    - 元記事: https://consumerrights.wiki/w/Audible_removes_download_option_for_purchased_audiobooks
    - HN: https://news.ycombinator.com/item?id=50676723
17. **「がんを治す」という話はもうやめてほしい** — 1284pt / 831コメント
    - 元記事: https://www.science.org/content/blog-post/stop-it-just-stop-it
    - HN: https://news.ycombinator.com/item?id=50744748
18. **Farewell（heretic の GitHub Issue）** — 1181pt / 463コメント
    - 元記事: https://github.com/p-e-w/heretic/issues/601
    - HN: https://news.ycombinator.com/item?id=50676672
19. **こういう話し方をする人を信用するな** — 1080pt / 457コメント
    - 元記事: https://www.honest-broker.com/p/dont-trust-people-who-talk-like-this
    - HN: https://news.ycombinator.com/item?id=50728302
20. **Banned from Google?** — 990pt / 463コメント
    - Google アカウント停止に関する話題。
    - 元記事: https://bannedfromgoogle.com/
    - HN: https://news.ycombinator.com/item?id=50693315

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
