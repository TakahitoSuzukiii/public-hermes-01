作成日: 2026-12-18 / STATUS: INFO / TOPIC: CLOUDHOT / 対象期間: 2026-12-11〜2026-12-18

# クラウド公式ブログ 週間ホット記事（2026-12-18号）

## 📌 今週のハイライト
- **Cloudflare**が最も反響大。Workers から外部クラウドへ「静的キーなし」で認証できる OIDC バインディングが、はてブ52件で今週の最上位。
- Cloudflare は UDP 通信を C 言語プログラムで絞り込める Programmable Flow Protection の一般提供開始（GA）も HN で 33 ポイントを獲得。
- **AWS**は日本語記事で、ポスト量子暗号（PQC：量子コンピュータでも破られにくい暗号）への移行加速を紹介。反響は小さめだが関心の高いテーマ。
- **Microsoft**はセキュリティ系（攻撃グループ分析・AI を悪用した攻撃）の記事が中心。反響は小さい。
- **Google Cloud**は34件が公開されたが、取得時点で反響指標のある記事はなし。
- フィード外では、Cloudflare の 1.1.1.1（DNS サービス）のベルギーからの撤退記事が HN で 1,216 ポイントと突出。

## 🔥 今週これだけ読む3本
1. **You can't leak an OIDC token your Worker never sees: OIDC bindings for Workers**（Cloudflare）— はてブ52・HN 4pt。選定理由: 今週唯一、はてブで明確な反響があった公式記事。https://blog.cloudflare.com/oidc-workers-bindings/
2. **Programmable Flow Protection is now generally available**（Cloudflare）— HN 33pt。選定理由: 公式フィード内で HN の反響が最大。https://blog.cloudflare.com/programmable-flow-protection-ga/
3. **AWS はポスト量子暗号 (PQC) への移行を加速させています**（AWS）— はてブ1。選定理由: 日本語で読め、全サービスの TLS 対応方針に関わる実務的な話題。https://aws.amazon.com/jp/blogs/news/accelerating-pqc-migration-on-aws/

## 🏢 ベンダー別ホット記事

### Google Cloud
今週は反響の大きい記事なし。新着の主なもの:
- **Neo4j エージェントを使用して Gemini にナレッジとコンテキストのレイヤを追加**（2026-12-17／はてブ0・HN なし）— グラフデータベース Neo4j を使い、Gemini に知識の関係性を与える内容。 https://cloud.google.com/blog/ja/products/ai-machine-learning/add-knowledge-graphs-to-your-context-layer-in-gemini-with-the-neo4j-agent/
- **What's new in PostgreSQL 19, now available in Cloud SQL**（2026-12-18／はてブ0・HN なし）— PostgreSQL 19 が Cloud SQL（マネージドDB）で利用可能に。 https://cloud.google.com/blog/products/databases/postgresql-19-now-available-on-cloud-sql/

### AWS
- **AWS はポスト量子暗号 (PQC) への移行を加速させています**（2026-12-17／はてブ1・HN なし）— 4つの取り組みを紹介。公開エンドポイントの多くで既にポスト量子鍵交換に対応し、2027年3月までに各サービスの公開 TLS エンドポイント対応を進める旨が述べられています。 https://aws.amazon.com/jp/blogs/news/accelerating-pqc-migration-on-aws/
- **Splunk SecOps on AWS のご紹介**（2026-12-17／はてブ1・HN なし）— AWS のセキュリティサービスと Splunk の分析を組み合わせたエージェント型セキュリティ運用。 https://aws.amazon.com/jp/blogs/news/introducing-splunk-secops-on-aws-agentic-secops-built-for-aws/
- **部門横断の AI BPR**（2026-12-17／はてブ1・HN なし。英語版は HN 1pt: https://news.ycombinator.com/item?id=50929847 ）— 「AI を使っていますか？」と聞くのをやめ、業務プロセス再設計（BPR）に踏み込む事例。 https://aws.amazon.com/jp/blogs/news/cross-functional-aibpr-jp/
- **Accelerating PQC migration on AWS**（英語版、2026-12-17／はてブ1）— 上記 PQC 記事の原文。 https://aws.amazon.com/blogs/security/accelerating-pqc-migration-on-aws/

### Microsoft
今週は反響の大きい記事なし（最高でも HN 2pt）。新着の主なもの:
- **ShadowWraith & FrostyMorph: Reverse engineering Secret Blizzard's .NET arsenal**（2026-12-12／HN 2pt: https://news.ycombinator.com/item?id=50866954 ）— ロシア系攻撃グループが使う .NET 製ツールの解析。 https://www.microsoft.com/en-us/security/blog/2026/12/11/shadowwraith-frostymorph-reverse-engineering-secret-blizzards-net-arsenal/
- **Agentic offensive framework used in software supply chain attack affecting hundreds**（2026-12-15／HN 1pt: https://news.ycombinator.com/item?id=50912196 ）— 信頼されたソフトの更新機構を悪用した供給網攻撃で、AI エージェント由来の痕跡が見られたという内容。 https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/

※ 脆弱性（ASP.NET/IIS 関連の記事など）の詳細・スコアは CISA／JPCERT 週報を参照してください。

### Cloudflare
- **You can't leak an OIDC token your Worker never sees**（2026-12-16／はてブ52・HN 4pt: https://news.ycombinator.com/item?id=50933172 ）— Workers から AWS・Google Cloud 等へ、静的キーなしで認証する仕組み。OIDC（OpenID Connect：ID連携の標準規格）のトークンをコードに見せない設計が要点。 https://blog.cloudflare.com/oidc-workers-bindings/
- **Programmable Flow Protection is now generally available**（2026-12-14／はてブ0・HN 33pt・コメント3: https://news.ycombinator.com/item?id=50900996 ）— Magic Transit（ネットワーク防御）で、独自の UDP 通信フィルタを C プログラムで記述可能に。 https://blog.cloudflare.com/programmable-flow-protection-ga/
- **So much crawling goes to waste**（2026-12-16／はてブ0・HN 5pt: https://news.ycombinator.com/item?id=50920200 ）— クローラのリクエストの約3分の1が取得済みの内容、という測定結果と改善案。 https://blog.cloudflare.com/crawler-waste-freshness/
- **A year in milliseconds: 2026 Radar Year in Review**（2026-12-16／はてブ1・HN 3pt）— 年間のインターネット動向まとめ。 https://blog.cloudflare.com/radar-2026-year-in-review/
- **Open-sourcing Infire**（2026-12-11／HN 4pt）— Rust 製 AI 推論エンジンのオープンソース化。 https://blog.cloudflare.com/open-sourcing-infire/

## 🌐 Hacker Newsで話題（公式ブログのフィード外）
| タイトル | ポイント | コメント数 | HNリンク |
|---|---|---|---|
| Cloudflare's forced withdrawal of 1.1.1.1 from Belgium | 1216 | 735 | https://news.ycombinator.com/item?id=50836021 |
| The case of the bug that caused network cards to catch fire | 86 | 45 | https://news.ycombinator.com/item?id=50932698 |
| Windows 11 dropping Legacy BIOS boot code, ending unsupported PC bypasses | 45 | 30 | https://news.ycombinator.com/item?id=50917281 |
| AI Safety Can't Wait | 23 | 5 | https://news.ycombinator.com/item?id=50808212 |

## ℹ この記事の見方
- 人気指標は「はてなブックマーク数」と「Hacker News（HN）ポイント」で、**取得時点（2026-12-18）の値**です。score は両者の合計です。
- 人気の目安であり、正確性を保証しません。公開直後の記事は数値が小さくなります。
- 要約はタイトルと公式フィードの概要から読み取れる範囲で記載しています。
- 取得できなかった情報源: なし（全フィード取得成功）。

## 出典
- Google Cloud / AWS / Microsoft / Cloudflare 各公式ブログの RSS/Atom フィード
- はてなブックマーク API、Hacker News Algolia API

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
