作成日: 2026-12-14 / STATUS: INFO / TOPIC: MATHPROOF / 対象期間: 2026-12-07〜2026-12-14

# 数学・物理・工学におけるAIによる証明・解決 週次ウォッチ（2026-12-14号）

共通の括り: **AIおよびAIエージェント**。初回号のため「前週からの続報」は、直近の経緯を背景として簡潔に添えます。

## 📌 今週のハイライト

- 🔵 **ヤン・ミルズ方程式（素粒子の力を表す場の理論）の「部分的」構成**: OpenAI系・Anthropic(Claude)系の2グループが、短距離側の場を厳密に構成。Lean検証コードあり。ただし長距離側は未完で「質量ギャップ」（本命の核心）は未解決。Quanta誌(12/9)が専門家の評価を報道。
- 🔵 **リーマン予想（素数の分布の謎）**: 11/20発表のAlpöge氏(Anthropic社員)＋Claudeの証明をクレイ数学研究所(CMI)が12/4に声明。「歴史的意義」としつつ、懸賞金の認定には人間による理解・公刊・時間が必要として**監視中**。※認定は未了。
- 🔴 **abc予想ほか数論の多数の結果（12/7発表）**: Alpöge氏が結果の「主張」のみ公開、証明本体は未公開（Quanta 12/11時点）。
- 🔵 **単発の大型結果（12/2〜12/6）**: 不変部分空間問題の反例(Anthropic)、滑らかな4次元ポアンカレ予想の反証(OpenAI)、特異点解消の巨大Leanコード(匿名)。いずれもQuantaが紹介、検証状況は案件ごとに差あり。
- 🟡 **ナビエ・ストークス**: 9/8のOpenAIの主張以降、論争が継続。12/13にformal-conjecturesへ周期境界の補題が追加されたが、ごく一部の形式化にとどまる。

## 🧮 今週の案件

### 1. ヤン・ミルズ場の構成（部分的進展）
- **問題の説明**: ヤン・ミルズ理論＝陽子を束ねる力（強い力）を記述する量子場の理論。クレイ研究所の懸賞問題は「この場を数学的に厳密に作り、質量ギャップ（粒子に最低限の質量がある性質）を証明せよ」というもの。
- **何が主張されたか**: 11月に2グループが厳密な構成を発表。①OpenAIの内部モデルによるもの（独立委員会が「shepherd(見守り役)」として公開を管理、11/10にLean版を公開）、②Ethan Sussman氏とLevent Alpöge氏がClaudeで作成した約1,400ページ版（11/9公開、11/20にLean版追加）。
- **人間の関与**: 方針立案と検証は人間、本文の大半はAI生成。Balaban氏の過去の研究が骨格。
- **進んだ範囲**: 短距離(「ステップ1」)は統計量が一意の値に収束すると確認され、Dybalski氏が「相当な進展」、Imbrie氏が「大きな成果」と評価。長距離(「ステップ2」)は値の範囲を抑えただけで一意性は未証明（Imbrie氏「逃げ(cop-out)」）。**質量ギャップは未進展**。
- **信頼度区分**: 🔵（短距離部分: Leanで機械検証＋専門家のコメントあり）。ただし「Lean検証済み」は書かれた命題が正しいことの保証であり、命題が問題の意図を正しく表すかは別問題（後述）。問題全体は**未解決**。
- **関連**: OpenAIは10/6に公開した350超の結果の中で、より簡単なシグマ模型の質量ギャップの完全解決（約250ページ）を発表。Bauerschmidt氏らが数か月かけて精査中。Sussman氏・Alpöge氏の版もLean証明あり。
- **出典**: Quanta Magazine 2026-12-09 https://www.quantamagazine.org/ai-comes-for-quantum-field-theory-partially-solving-yang-mills-millennium-problem-20261209/

### 2. リーマン予想（11月発表の続報）
- **問題の説明**: リーマン予想＝素数の並び方を決めるゼータ関数の零点がすべて一直線上にあるという予想。
- **経緯**: Levent Alpöge氏(Anthropic所属の数学者)が内部版Claudeで証明を作成し11/20にLean形式で公開。Lean FRO／Mathlibイニシアチブが11/21に検証済みと発表。Luke Sernau氏が11/25に30万行へ簡約。Wikipediaによると、12/12にOpenAIが別手法の「拡張リーマン予想」の145ページ版＋Lean証明を公開（独立確認済みと同記事は記載、筆者は一次情報を未確認）。
- **CMIの立場（12/4声明）**: 「歴史的意義」と評価しつつ、人間による厳密な理解と広い受容が必要で、評価は「急がない」と表明。賞金の認定はまだ。※賞金規則（公刊・2年・広い受容）は二次報道(NeoTeo)による。
- **信頼度区分**: 🔵（Lean機械検証＋専門家の確認）。ただしミレニアム問題として「解決」と呼べるかは**CMI認定待ち**のため本稿では「主張・検証進行中」と扱う。人間が読める全体説明の学術誌掲載は未了。
- **出典**: CMI https://www.claymath.org/news/millennium-prize-problems-update/ ／ Wikipedia https://en.wikipedia.org/wiki/Alp%C3%B6ge%27s_proof_of_the_Riemann_hypothesis

### 3. abc予想などAlpöge氏の新発表（12/7）
- **問題の説明**: abc予想＝整数の足し算と掛け算（素因数）の関係を述べる数論の有名予想。過去に別の証明主張が論争になった経緯がある。
- **状況**: 12/7にAlpöge氏が「本人・匿名の同僚・Claudeで証明した」とする結果の**命題のみ**を公開。証明本体は記事執筆時点で未公開（Quanta 12/11）。
- **信頼度区分**: 🔴主張のみ（実績から信頼する数学者が多いが、検証できる成果物が未公開のため格上げしない）。
- **出典**: Quanta 2026-12-11 https://www.quantamagazine.org/the-ai-avalanche-continues-to-sweep-over-math-20261211/

### 4. 12/2〜12/6の単発結果（Quantaによる紹介）
- **不変部分空間問題の反例**（12/2、Anthropic）: 無限次元空間で「どの変換にも動かない部分空間がある」とは限らないことを示した、と報道。区分: 🟡〜🔵（Tao氏が歴史的意義を解説。検証状況は筆者未確認）。
- **滑らかな4次元ポアンカレ予想の反証**（12/4、OpenAI）: 4次元球と形は同じだが滑らかには変形できない奇妙な形を発見。付随してFreedmanの1981年の結果をLean形式化。Lean FROのKim Morrison氏が驚きを表明。区分: 🟢〜🔵（形式化を伴うが、主張の命題の妥当性の独立確認は筆者未確認）。
- **特異点解消**（12/6）: 匿名者が450万行のLeanコードを送付、KollárとBhattの両氏が公開。区分: 🟢（Lean検証。ただし作者不明・数学的な読解は進行中）。
- **出典**: 上記Quanta 12/11。

### 5. ナビエ・ストークス方程式（続報）
- **問題の説明**: 流体の動きを表す方程式で、特殊な状況で解が破綻（爆発）しうるかが懸賞問題。
- **経緯**: 9/8にOpenAIが解決を主張（Lean形式化付き、懸賞金は請求しないと表明）。Buckmaster氏(NYU)とAlpöge氏のグループが先行していたとして優先権の論争。10月にはarXivで「Lean証明が自然言語の証明と対応していない」との指摘論文（2610.08144）が出た。CMIは「処理は急がない」という立場で、認定はなし。
- **今週**: 新たな大きな動きは確認できず。formal-conjecturesに周期境界条件の定数解・圧力ゲージの補題が追加（12/13、#10182）。
- **信頼度区分**: 🟡〜🔴（Leanコードあり・認定なし・形式化の対応性に疑義。確認できず）。
- **出典**: 検索結果で確認（Wikipedia「Navier–Stokes priority controversy」、arXiv 2610.08144）。

## 📄 arXivの動き（latest.jsonより）

- **2612.17067** (12/10) 数学的発見のための合意ゲート式「横方向プロンプト」: 複数AIが同じ発想に偏る問題を、反例監査と禁止メモリで抑える再現可能な手法。🟡 https://arxiv.org/abs/2612.17067
- **2612.16713** (12/10) LeanNTBench: 教科書・専門書12冊の数論から474問(707の証明目標)を集めたLean 4のベンチマーク。 https://arxiv.org/abs/2612.16713
- **2612.15219** (12/9) Diffo: 「Leanで検証済み」のコードでも元プログラムとのずれがありうる点を、差分監査で検出する手法。形式検証の落とし穴の話。 https://arxiv.org/abs/2612.15219
- **2612.16993** (12/10) 人が設計し、AIが証明を書き、人が監査する検証の事例研究（nano-vLLMのMoE推論）。 https://arxiv.org/abs/2612.16993
- **2612.13082** (12/8) OpticsLab: LLMエージェントが実験室の実験を遂行できるかの評価。ミレニアム問題のAI解決主張との対比に触れる。 https://arxiv.org/abs/2612.13082
- **2612.10832** (12/7) RANS乱流モデルの補正を、Kolmogorov-Arnoldネットワーク(KAN)で学習し閉じた式として取り出す手法（工学・流体）。 https://arxiv.org/abs/2612.10832

## 🏛 公式・専門家の発信

- **Terence Tao ブログ（12/8）**: Raghu Meka氏のゲスト記事。AI生成の成果を著者名なしで公開できる新媒体anonymath.aiの紹介。投稿はAIモデルによる正しさ検証を経て掲載される、とのこと（人間の査読ではない点に注意）。 https://terrytao.wordpress.com/2026/12/08/anonymath-ai/
- **Quanta Magazine**: 12/9 ヤン・ミルズ記事、12/11 AI成果の連発に関する記事（上記）。
- **Clay数学研究所（12/4）**: リーマン予想声明（上記）。
- **Google DeepMind / OpenAI 公式ブログ**: 取得データ上は期間内の記事なし（OpenAIの12/12の発表はWikipedia経由の情報で、公式ブログ本文は未確認）。

## 🔧 形式化（Lean）の進捗

- **google-deepmind/formal-conjectures**: ★1,530 / フォーク887 / 最終更新2026-12-13。1日で数十コミット。Palomar（自動証明システムとみられるID）の証明のリンクが大量に追加。例: ErdosProblems/510を「反証済み」と記載、Kakeya予想の1次元の場合の証明、P対NPの条件付き基準の追加、コラッツ予想の正密度の変形など。※「証明済み」の多くは部分的な変形版で、元の予想の解決ではない。
- **teorth/erdosproblems**: ★898 / フォーク152 / 最終更新2026-12-13。formal-conjecturesからの形式化状況の自動反映が毎日実行。
- **leanprover-community/mathlib4**: ★4,835 / 最終更新2026-12-13。**leanprover/lean4**: ★10,924 / 最終更新2026-12-13。期間内のリリースはいずれもなし。

## 👀 次に見るべき点（筆者の見立て）

- リーマン予想の人間による理解（人間可読版の公刊、専門家の査読）とCMIの動き。
- Alpöge氏のabc予想などの証明本体が公開されるか、公開後に専門家が確認するか。
- ヤン・ミルズの長距離側と質量ギャップ。Hairer氏らの「人間化」プロジェクトの進捗。
- 「Lean検証済み」でも命題の意味の取り違えは起こりうる（Diffo論文やNS論争が示す）。区分🟢の中身を今後も見ていく必要がある。
- AIによる成果の公開速度が速く、週ごとの記録が追いつかない可能性。

## ℹ この記事の見方

**信頼度区分**
- 🟢 ①形式検証済み: Lean等の証明支援系で機械が確認。ただし命題が問題の意図に合うかは別途要確認。
- 🔵 ②査読済み・専門家が確認: 著名数学者等の検証コメントなど、根拠が確認できるもの。
- 🟡 ③プレプリント: 未査読・arXiv投稿のみ。
- 🔴 ④主張のみ: 根拠が薄い、反論がある、企業・本人の発表のみ。

区分の根拠が確認できない場合は「③または④・確認できず」とし、勝手に格上げしません。ミレニアム懸賞問題を「解決」と書くのはクレイ研究所の認定がある場合のみとしています。「AIが証明した」と「AIが人間を補助した」は区別し、人間の関与を併記しました。

**取得方法**: arXiv、Terence Taoブログ、DeepMind/OpenAI/Quantaのフィード、GitHub（formal-conjectures・erdosproblems・mathlib4・lean4）を自動取得（17源すべて成功）し、Web検索で補足。数値（Star数等）は取得時点（2026-12-14早朝）のもの。**取得できなかった情報源**: なし（ただしOpenAI/DeepMindは期間内の記事が0件）。一部の記述はQuanta・CMI・Wikipedia等の二次情報に基づき、一次論文は未確認です。

## 出典

- https://www.quantamagazine.org/ai-comes-for-quantum-field-theory-partially-solving-yang-mills-millennium-problem-20261209/
- https://www.quantamagazine.org/the-ai-avalanche-continues-to-sweep-over-math-20261211/
- https://www.claymath.org/news/millennium-prize-problems-update/
- https://en.wikipedia.org/wiki/Alp%C3%B6ge%27s_proof_of_the_Riemann_hypothesis
- https://terrytao.wordpress.com/2026/12/08/anonymath-ai/
- https://github.com/google-deepmind/formal-conjectures
- https://github.com/teorth/erdosproblems
- https://github.com/leanprover-community/mathlib4
- https://github.com/leanprover/lean4
- arXiv: 2612.17067, 2612.16713, 2612.15219, 2612.16993, 2612.13082, 2612.10832, 2610.08144

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
