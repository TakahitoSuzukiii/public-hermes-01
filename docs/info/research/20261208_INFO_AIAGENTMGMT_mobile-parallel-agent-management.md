作成日: 2026-12-08 / STATUS: INFO / TOPIC: AIAGENTMGMT

# AIタスク/エージェントの「並列・マルチタスク」をスマホで管理する：GitHub動向と構成案(2026年12月)

- **記録日:** 2026-12-08
- **位置づけ:** Orca・Herdr(Rexの仲間)など、複数のAIコーディングエージェントを並列で動かし、スマホから見張る・返答するためのツール群を、GitHubの指標(Star・Fork・ライセンス・最終更新・セキュリティ勧告)を軸に整理した調査記事。
- **データ取得日:** 2026-12-08(GitHub API、各リポジトリのREADME、公式ドキュメント、Hacker Newsの検索API)。Starなどの数値は取得時点の目安。

## 0. 結論(先に要点)

1. **今のトレンドは「エージェントの司令塔(オーケストレータ)+スマホで承認」** です。1人が複数のAI(Claude Code・Codexなど)を同時に走らせ、「止まって人の返事を待っているもの」をスマホで拾う、という使い方が主流になっています。
2. **要件1「並列・マルチタスク管理」** は、Orca・Herdr・cmux・Vibe Kanban・Shepherdrが担います。いずれも、1タスクごとに`git worktree`(同じリポジトリの作業コピーを分ける仕組み)を割り当てて、衝突を避けます。
3. **要件2「複数テナント(Anthropic・OpenAIなど複数のAI提供元)をまとめる」** は、2通りの方法があります。
   - **(A) エージェント側で束ねる:** Orca・Happy・Happierのように、Claude Code・Codex・Grokなどの「ツール」を同じ画面から呼ぶ方式。ログインは各自のサブスクリプションを使います。
   - **(B) API側で束ねる:** LiteLLM・Portkeyのような「AIゲートウェイ」で、複数提供元のAPIを1つの入口にまとめる方式。キーの一元管理・使用量・上限制御ができますが、**ゲートウェイ自体が攻撃対象**になります(後述)。
4. **要件3「スマホ操作・VPNなどのセキュリティ」** は、**Tailscale(WireGuardベースのVPN)の中だけで公開する** 構成が、現実的で安全です。Collie・Shepherdrは、最初からTailscale前提の設計です。
5. **おすすめ(筆者の見立て):** まず「Orca(または Herdr+Shepherdr/Collie)+Tailscale」の小さな構成で試し、複数提供元のAPI統合が必要になった段階で、ゲートウェイを足す。いきなり全部入りにしない。

## 1. 用語(初心者向け)

- **エージェント:** 自分で考えてコマンドを実行し、コードを書き換えるAI(例: Claude Code、Codex)。
- **並列/マルチタスク:** 複数のエージェントを同時に走らせ、別々の作業を進めさせること。
- **オーケストレータ:** それらの起動・監視・結果の回収をまとめて行う司令塔。
- **git worktree:** 1つのリポジトリから、作業用フォルダを複数切り出す仕組み。エージェントごとに分ければ、互いのファイルを壊しません。
- **マルチプレクサ:** 1つの画面で複数の端末(ターミナル)を管理する道具(tmuxなど)。切断しても作業が続きます。
- **テナント(本記事での意味):** AIの提供元・アカウント・契約の単位(Anthropic、OpenAI、Googleなど)。
- **AIゲートウェイ/プロキシ:** 複数のAI提供元のAPIを、1つの窓口と1つの書式にまとめる中継サーバ。
- **Tailscale/VPN:** 自分の端末同士だけをつなぐ閉じたネットワーク。外部のインターネットからは見えません。

## 2. GitHub指標の一覧(2026-12-08時点)

| 区分 | リポジトリ | Star | Fork | ライセンス | 最終更新 | 作成日 | 所有者 |
|---|---|---|---|---|---|---|---|
| 司令塔(IDE型) | stablyai/orca | 163,119 | 10,484 | MIT | 12/7 | 2026-03-17 | 組織 |
| 司令塔(端末型) | herdrdev/herdr | 54,679 | 4,418 | Apache-2.0 | 12/5 | 2026-03-27 | 組織 |
| 司令塔(Mac端末) | manaflow-ai/cmux | 29,108 | 2,732 | 表記なし※ | 12/7 | 2026-01-28 | 組織 |
| カンバン型 | BloopAI/vibe-kanban | 28,935 | 3,082 | Apache-2.0 | 12/5 | 2025-06-14 | 組織 |
| スマホ+暗号化 | slopus/happy | 25,000 | 2,174 | MIT | 12/7 | 2025-07-18 | 組織 |
| スマホ+司令塔 | happier-dev/happier | 2,626 | 279 | MIT | 12/7 | 2025-12-16 | 組織 |
| スマホ/ブラウザUI | siteboon/claudecodeui | 14,939 | 2,197 | AGPL-3.0 | 12/7 | 2025-06-25 | 組織 |
| スマホ(Herdr用) | ovis-sh/ovis | 2,357 | 351 | MIT | 12/7 | 2026-09-17 | 組織 |
| スマホ(Herdr/Rex用PWA) | AltanS/collie | 1,744 | 223 | MIT | 12/7 | 2026-06-28 | 個人 |
| 多数台管理(Herdr用) | eliasstravik/shepherdr | 1,200 | 153 | MIT | 12/3 | 2026-09-18 | 個人 |
| アカウント切替 | realiti4/claude-swap | 5,206 | 569 | MIT | 12/7 | 2026-01-11 | 個人 |
| AIゲートウェイ | BerriAI/litellm | 64,684 | 13,883 | 表記なし※ | 12/7 | 2023-07-27 | 組織 |
| AIゲートウェイ | Portkey-AI/gateway | 13,487 | 1,428 | MIT | 11/20 | 2023-08-23 | 組織 |
| VPN | tailscale/tailscale | 40,486 | 3,665 | BSD-3-Clause | 12/7 | 2020-01-31 | 組織 |

※ GitHub APIが`NOASSERTION`(判定不能)を返したもの。独自条件の可能性があるため、導入前にLICENSEファイルを要確認。

**数値の読み方(筆者の見立て):**
- Orcaは、作成から約9か月で16万Starと突出しています。一方、Hacker Newsでの投稿(9/26)は3ポイントにとどまり、Herdrの投稿(404pt・368pt)とは反応が大きく異なります。Star数の伸び方の理由は、確認できていません。**Star数だけで、品質や信頼性を判断しないでください。**
- Orcaのオープンな課題(issue)が約11,700件あります。活発とも、手が回っていないとも読めます。
- 個人が作るツール(Collie・Shepherdr・claude-swap)は、更新が速い反面、継続性は作者次第です。

## 3. 主要ツールの解説

### 3-1. Orca(stablyai/orca)
- **何か:** 「エージェント用IDE」。ClaudeCode、Codex、Grokなどを、同じ画面で複数並べて動かします。[1]
- **並列:** 作業ごとに`git worktree`で分離。大きな課題を1つのエージェントに渡すと、子のエージェントに分割して回収する「オーケストレーション」機能があります。[1]
- **スマホ:** iOS・Androidの専用アプリを、デスクトップ(またはRemote Orca Server)とペアリングします。エージェントの状態確認、チャット、端末入力、通知に対応します。[1][2]
- **遠隔実行:** Remote Orca Server、SSH、WSLホストに対応。ノートPCがスリープしても、サーバ側で動き続けます。[1]
- **複数アカウント:** 公式ドキュメントに「Codexアカウントのホットスワップ」「使用量・レート制限の追跡」があります。[2]
- **ボット機能:** Slack・Linear・GitHubから依頼して、自分のClaude Code/Codexで修正→テスト済みPRまで進めます。[1]

### 3-2. Herdr(herdrdev/herdr)と、その周辺
- **何か:** エージェントのための「ランタイム」。接続が切れても背景で動き続けるマルチプレクサ。各ペインを「作業中・停止(返答待ち)・待機」で表示します。[3]
- **複数台:** 手元と複数のSSH先を、1つのウィンドウで束ねられます。[3]
- **HN:** 7/2(404pt)、10/30(ネイティブアプリ公開、368pt)、8/6(YC参加の発表、281pt)と、継続して注目されています。
- **周辺(Herdrの上に作られたスマホ・管理ツール):**
  - **Ovis:** スマホ・ブラウザ・デスクトップから操作。直接接続(同じWi-FiまたはTailscale)か、暗号化された中継経由を選べます。[4]
  - **Collie(ColliePWA):** スマホ用のWebアプリ。自分のPCで動かし、**Tailscale経由でのみ公開**。待機中のエージェントを優先表示します。[5]
  - **Shepherdr:** 「スペース」(フォルダ)ごとのチャットで指示するとタスクに分解し、タスクごとのworktreeで実行。人の判断が必要なものは「カード」で通知。Tailnet内で完結します。[6]

### 3-3. Happy / Happier(複数提供元+暗号化スマホ)
- **Happy:** Claude・Codex・Grok・Geminiなどを同じアプリで扱い、**契約済みのサブスクリプションを再利用**。スマホアプリは端末間でエンドツーエンド暗号化(E2EE)。MITライセンス。[7]
- **Happier:** 100以上のエージェントのチームを、スマホ・デスクトップ・ブラウザから統括する「コントロールルーム」。自前でサーバを立てる(セルフホスト)ことも可能。[8]

### 3-4. その他
- **cmux:** Mac用の端末。エージェントが人を待つとペインが光ります。Windowsには使えません。[9]
- **Vibe Kanban:** かんばん形式で課題を計画し、エージェントに実行させる。**READMEに「提供終了(sunsetting)」と明記**されており、新規採用は避けるのが無難です。[10]
- **CloudCLI(claudecodeui):** ブラウザ/スマホからClaude Code等を操作。**過去に重大(Critical)な脆弱性の勧告が3件**(2026年3月、シェルコマンドの注入など。認証なしで遠隔コード実行になるもの含む)。外部公開は避け、最新版の確認が必要です。[11]

## 4. 要件2:複数テナント(Anthropic・OpenAIなど)の束ね方

```mermaid
flowchart TB
  subgraph A["方式A: エージェント側で束ねる"]
    O["Orca / Happy / Happier"] --> C1["Claude Code<br/>(Anthropicの契約)"]
    O --> C2["Codex<br/>(OpenAIの契約)"]
    O --> C3["Grok・Gemini等"]
  end
  subgraph B["方式B: API側で束ねる"]
    AG["各エージェント"] --> GW["AIゲートウェイ<br/>(LiteLLM / Portkey)"]
    GW --> P1["Anthropic API"]
    GW --> P2["OpenAI API"]
    GW --> P3["その他のAPI"]
  end
```

| 観点 | 方式A(エージェント側) | 方式B(ゲートウェイ) |
|---|---|---|
| 使う契約 | 既存のサブスクリプションをそのまま利用 | APIキー(従量課金)が中心 |
| 導入の軽さ | 軽い | サーバ運用が必要 |
| 一元管理 | 画面は一元、課金・上限は提供元ごと | キー・使用量・上限・ログを一元化 |
| 主なリスク | サブスクの利用規約(後述) | **ゲートウェイ自体の脆弱性**、キーの集中 |

- **アカウント切替:** 同一提供元で複数アカウントを持つ場合は、claude-swap(Claudeの複数アカウント切替、上限に近づくと自動切替)などがあります。[12] 規約面の注意は同様に必要です。
- **ゲートウェイの安全性:** LiteLLMには、今年だけで**重大(critical)の勧告が2件**(9/30 管理者権限への昇格、10/27 認証なしのファイル読み取りでマスターキーが漏えい)、さらに高(high)・中(medium)が複数あります(11月)。[13] 使う場合は、**最新版を保ち、Tailscale内のみに閉じ、キーの権限を最小化**してください。
- **筆者の見立て:** 「複数の提供元を同じ画面で扱いたい」だけなら、まずは方式Aで十分です。ゲートウェイは、「予算の上限を一元で掛けたい」「キーを各端末に配りたくない」といった理由が明確になってからが妥当です。

## 5. 要件3:スマホ操作とVPN・セキュリティ

```mermaid
flowchart LR
  Phone["スマホ<br/>(Tailscale入り)"] -->|"WireGuard暗号化"| TN["Tailnet<br/>(自分の端末だけ)"]
  TN --> Srv["自宅/開発サーバ<br/>Orca Server / Herdr"]
  Srv --> W1["worktree1 + Claude Code"]
  Srv --> W2["worktree2 + Codex"]
  Net["インターネット"] -. "遮断(公開しない)" .-> Srv
```

**推奨する守り方(多層):**
1. **公開しない:** インターネットに直接ポートを開けない。Tailscaleのtailnet内だけで到達できるようにする(Collie・Shepherdrはこの前提)。[5][6]
2. **端末の承認と失効:** ペアリングした端末は、紛失時にすぐ外せること(Ovisは設定から切断可能)。[4]
3. **通信の暗号化:** Happy/Happierは、サーバを経由してもE2EE。中継を使うか、直接つなぐかを選べる点も確認。[4][7]
4. **最小権限:** エージェントの実行権限(ファイル・ネットワーク)、キーの権限を絞る。承認が必要な操作は、スマホの承認カードで人が確認する。
5. **更新の追従:** 下記のとおり、スマホ連携ツールには「ペアリング」「認証」周りの勧告が出た実績がある。

**スマホ連携ツールの勧告実績(GitHub Security Advisories、公開分):**
- **Ovis:** 2026-11-15〜19に高(high)4件を含む5件(例: 認証なしのペアリングコードで、持続的な操作用端末を取得できる問題、DNSリバインディングで、ローカルのみの設定に到達できる問題)。修正の有無は、各勧告のページで要確認。[4]
- **CloudCLI:** 2026-03に重大3件(上記)。
- **Orca・Herdr・Happy・Happier・cmux:** 公開された勧告は、0件(取得時点)。ただし、**「勧告が無い=安全」ではなく、「報告・公開の仕組みを使っていない」可能性もあります**。

## 6. 構成案(筆者の見立て)

| 段階 | 構成 | 向く場面 |
|---|---|---|
| 最小(まず試す) | Orca(サーバ側)+ Orcaモバイル + Tailscale | 1つの画面で並列、スマホで承認 |
| 軽量・端末派 | Herdr + Collie(PWA)+ Tailscale | 端末中心、オープンソースで組みたい |
| 多数タスクの自動化 | Herdr + Shepherdr + Tailscale | 指示→タスク分解→レビュー→マージまで |
| 複数提供元・暗号化 | Happy/Happier(自前サーバ可) | 複数のAIを同じアプリ、端末間暗号化 |
| 費用・キーの一元管理 | 上記 + LiteLLM/Portkey(Tailnet内) | 上限管理・監査が必要になった時 |

## 7. 確認できていないこと・注意点

- **サブスクリプションの規約:** Claude等の契約を、第三者ツールから使うことが各社の規約上どこまで許されるかは、本調査では確認していません。導入前に、各社の最新の利用規約を確認してください。
- **Starの質:** Orcaの伸び方など、Star数の背景は未検証です。
- **セキュリティ勧告:** 一覧は、GitHubの公開勧告の取得時点のものです。各修正の適用状況は、個別に未確認です。
- **Windows/WSL対応:** Orcaは公式ドキュメントにWSLホスト対応の記載がありますが、実機での動作は未検証です。cmuxはMac専用です。
- **Rexとの関係:** Rexは、Superlogical社の非公開(クローズド)ソフトで、GitHubに公開リポジトリがありません。Collieは「Herdr and Rex mobile app」を名乗り、Rexへの対応は実験的とREADMEに記載されています。

## 参考リンク

1. Orca リポジトリ(README): https://github.com/stablyai/orca
2. Orca 公式ドキュメント(モバイル・実行方式): https://orca.dev/docs/mobile
3. Herdr リポジトリ: https://github.com/herdrdev/herdr
4. Ovis リポジトリ: https://github.com/ovis-sh/ovis
5. Collie(ColliePWA): https://github.com/AltanS/collie
6. Shepherdr: https://github.com/eliasstravik/shepherdr
7. Happy: https://github.com/slopus/happy
8. Happier: https://github.com/happier-dev/happier
9. cmux: https://github.com/manaflow-ai/cmux
10. Vibe Kanban: https://github.com/BloopAI/vibe-kanban
11. CloudCLI(claudecodeui): https://github.com/siteboon/claudecodeui
12. claude-swap: https://github.com/realiti4/claude-swap
13. LiteLLM(勧告): https://github.com/BerriAI/litellm/security/advisories
14. Portkey Gateway: https://github.com/Portkey-AI/gateway
15. Tailscale: https://github.com/tailscale/tailscale
16. Hacker News(Herdr): https://news.ycombinator.com/item?id=50298436

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
