作成日: 2026-12-27 / STATUS: INFO / TOPIC: HN

# Hacker News 週次キャッチアップ（2026-12-20 〜 2026-12-27）

Hacker News（HN）の公式 Algolia Search API から、過去7日間で話題になった上位20件を集めました。タイトルの日本語は要約です。

## 今週の傾向

- AI が圧倒的。特に Anthropic（Claude）への不満・解約・乗り換え話が目立ちました。
- オープンソースAIの政策議論（ワシントンでの働きかけ）が注目されました。
- セキュリティ: anacron のバックドア、Proxmox VE の権限昇格、ZeroTier のインシデントなど。
- Rust: Rust 1.101 リリース、CUDA を上回る性能を示す記事など。
- Go / TypeScript / Python は今週、上位に入った話題なし。

## 上位20件（pt=ポイント / c=コメント数）

1. 「そのトークナイザは渡せない」（AIが依頼を拒否した例）2924pt/815c https://news.ycombinator.com/item?id=50999227 / 元: https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1
2. オープンソースAI支持派がワシントンで巻き返しを組織化 2003pt/736c https://news.ycombinator.com/item?id=51027595 / 元: https://www.semafor.com/article/12/23/2026/open-source-ai-backers-are-organizing-for-a-washington-fight
3. さようなら、Anthropic 1795pt/924c https://news.ycombinator.com/item?id=50983207 / 元: https://verne.sh/goodbye-anthropic/
4. 自サイトのXSS監査をClaudeが「Defense Access」なしでは完了しない 1773pt/528c https://news.ycombinator.com/item?id=51002442 / 元: https://www.comentr.com/aiml/01MAE52ZVHW781P059B8JC3B27
5. Tell HN: みんな何かを作っているが誰も何も使っていない 1753pt/1270c https://news.ycombinator.com/item?id=51061881
6. Starship キャッチ成功（第16回飛行）1709pt/1074c https://news.ycombinator.com/item?id=51012156 / 元: https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-22-2026-starship-launch-double-landing-attempt
7. Tell HN: Claude が私の作業をすべて止めている 1649pt/746c https://news.ycombinator.com/item?id=51019938
8. Tell HN: メリークリスマス 1644pt/475c https://news.ycombinator.com/item?id=51039205
9. Mistral Discovery: 科学者の手に最先端AIを 1594pt/337c https://news.ycombinator.com/item?id=51008586 / 元: https://mistral.ai/news/mistral-discovery/
10. Opusが変異SFTデータからタンパク質配列全体を黙って削除 1541pt/488c https://news.ycombinator.com/item?id=51046440 / 元: https://twitter.com/wufang40615703/status/2136311263143874671
11. Shellvetica（シェルを題材にした作品）1485pt/168c https://news.ycombinator.com/item?id=51025885 / 元: https://eieio.games/shellvetica/
12. Ask HN: Claude Code からどこへ移行した？ 1415pt/562c https://news.ycombinator.com/item?id=51002896
13. オープンモデル入門 1402pt/202c https://news.ycombinator.com/item?id=50991550 / 元: https://gist.github.com/abalashov/8d0dcc9f036381b235c0e229541b78c0
14. Freenet 1.0（分散型通信基盤）1401pt/574c https://news.ycombinator.com/item?id=51052051 / 元: https://freenet.org/about/news/freenet-1-0/
15. 「他者から学んだことへの恩返しとして良くない」（Mistral共同創業者のX投稿）1375pt/588c https://news.ycombinator.com/item?id=50988103 / 元: https://twitter.com/arthurmensch/status/2134902728568774739
16. Ask HN: AI抜きのフロントページを別に作れないか？ 1333pt/586c https://news.ycombinator.com/item?id=51004044
17. Anthropic Max サブスクリプションを解約します 1313pt/362c https://news.ycombinator.com/item?id=51002983
18. Opus 5.6 と Sonnet 5.6 1293pt/1401c https://news.ycombinator.com/item?id=50995718 / 元: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
19. Jensen Huang「Nvidiaは最先端AIモデル企業にもなる」1282pt/757c https://news.ycombinator.com/item?id=51036170 / 元: https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda
20. DeepSeekの低価格がAnthropicの規制働きかけを招く可能性 1243pt/664c https://news.ycombinator.com/item?id=51000839 / 元: https://mutable.cc/blog/deepseek-is-crushing-anthropic/

## 優先トピック別の動き

### Rust
- Beating optimized CUDA with ordinary Rust（425pt/155c）https://news.ycombinator.com/item?id=51025260
- Show HN: Inferrax（Rust+Metalで95B MoEを23GiBで動かすLLMエンジン）338pt https://news.ycombinator.com/item?id=51022963
- Rust 1.101 リリース 196pt https://news.ycombinator.com/item?id=51037898
- Bazel を Java から Rust へ段階移植（Project Skymetal）193pt https://news.ycombinator.com/item?id=51052680

### Security
- anacron 上流に2025年12月からバックドア（732pt/295c）https://news.ycombinator.com/item?id=51041924
- KFC Japan 漏えい（最大1745万アカウント）263pt https://news.ycombinator.com/item?id=51048325
- 2026年のCVE件数が急増という分析 250pt https://news.ycombinator.com/item?id=50982994
- Proxmox VE：コンテナコンソール利用者がホストでroot実行可能 https://news.ycombinator.com/item?id=51063954
- ZeroTier データセキュリティインシデント 211pt https://news.ycombinator.com/item?id=51045551

### DevTools
- Linux on Apple Silicon M1-M6（879pt/734c）https://news.ycombinator.com/item?id=51006486
- エージェントログを公開してOSS LLM研究に貢献する提案 946pt https://news.ycombinator.com/item?id=50996047

### Go / TypeScript / Python
該当する上位スレッドなし。

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
