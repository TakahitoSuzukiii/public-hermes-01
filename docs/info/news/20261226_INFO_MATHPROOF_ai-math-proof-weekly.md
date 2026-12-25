作成日: 2026-12-26 / STATUS: INFO / TOPIC: MATHPROOF / 対象期間: 2026-12-19〜2026-12-26

# 数学・物理・工学におけるAIによる証明・解決 週次ウォッチ（2026-12-26号）

共通の括り: **AIおよびAIエージェント**。前週（12/19号）からの続報を中心にまとめます。

## 📌 今週のハイライト

- 🟢 **OpenAIのベアル予想（Beal conjecture）の証明主張（12/15公開、今週も報道が続く）**: MITのSutherland氏らがLean証明を独立に検証し「全チェック合格」。ただし論文の議論とLean証明は別物で、人間による論文の査読は未了です。
- 🟡 **トンプソン群Fが「自動的（automatic）でない」ことのAI支援証明（arXiv, 12/22）**: 論文は「すべてLeanで検証済み」と記載。ただし査読は確認できていません。
- 🟡 **クレシュチェフ＝マーティン予想（Kleshchev–Martin）の関連論文（arXiv, 12/24）**: 先行するAI支援証明を人間が数学的に解釈し直した論文で、Lean 4による形式化リポジトリも公開されています。
- 🔴 **ナビエ・ストークス方程式（OpenAI, 9月発表）は今週も未決着**: クレイ研究所は「見かけ上は決着」とコメントしつつ、認定には査読付き論文が必要という立場です。「解決」とは書けません。
- 🟢 **形式化の継続**: formal-conjecturesやエルデシュ問題データベースに、Lean形式化の記録が毎日追加されています。

## 🧮 今週の案件

### 1. ベアル予想（OpenAI、12/15発表）— 今週の報道
- **問題の説明**: ベアル予想＝x^i + y^j = z^k（指数i, j, kはすべて3以上）を満たす整数の組では、x, y, zが必ず共通の素因数を持つ、という予想。フェルマーの最終定理を一般化したもので、ベアル氏が100万ドルの懸賞を出しています（クレイ研究所の問題ではありません）。
- **何が主張されたか**: OpenAIの内部モデルが証明したと主張。Scientific Americanによると論文は約40ページ（Leanコードを除く）で、新しい手法の副産物としてフェルマーの最終定理の新証明も得たとされます。
- **人間の関与**: AIが生成した議論が中心と報じられています。人間の関与の詳細は確認できていません。
- **検証の状況**: MITのAndrew Sutherland氏が、Lean証明（925モジュール、約17.6万行）を複数のLeanカーネルで独立に検証し、全チェック合格と報告。文の定義がgoogle-deepmind/formal-conjecturesのBeal予想の記述と一致することも確認。一方、Sutherland氏自身が「Leanファイルが論文の主張と一致するかは別問題」と明記しています。OpenAI自身の文書でも、Lean証明は論文中の証明と異なるとされます（DataCampの記事が引用）。論文側の議論の人間による査読は未了で、MIT Poonen氏は「Leanの証明書があっても仕事は半分」とコメント（Scientific American）。
- **信頼度区分**: 🟢 Lean部分は形式検証済み。ただし「論文の議論」と「人間による理解・査読」は未確認のため、予想の「解決」とは断定せず「形式検証された主張」として扱います。
- **出典**: https://math.mit.edu/~drew/beal/index.html ／ https://www.scientificamerican.com/article/ai-solves-the-beal-conjecture-a-difficult-generalization-of-fermats-last-theorem/ ／ https://www.euronews.com/2026/12/16/openai-claims-another-breakthrough-in-million-dollar-maths-challenge

### 2. ナビエ・ストークス方程式（OpenAI、9/8発表）— 状況の整理
- **問題の説明**: ナビエ・ストークス方程式＝流体（水や空気）の動きを表す方程式。「滑らかな初期状態から出発しても、速度が有限時間で無限大になる（特異点ができる）ことがあるか」がミレニアム懸賞問題です。
- **何が主張されたか**: OpenAIの発表によれば、内部モデル（約1万のAIエージェントを使用）が、外力を加えた設定で有限時間の特異点が生じる例を構成し、Lean形式化もあるとされます。論文は166ページ。
- **留意点**: 数学者Budd氏（plus.maths.orgの記事）は「外力（forcing）が加わった形での話で、最もきれいな形の問題が解けたとは考えていない」と述べつつ、多くの専門家は外力の影響は小さいとみているとも紹介。Lean検証でも「暗黙の前提がLeanに伝わっていない危険」を指摘しています。
- **クレイ研究所の立場**: 9/11の声明で「見かけ上は決着したという発表を受け止め、検討する」とし、賞の手続きは「急がない」としています。懸賞の授与には査読付き学術誌への掲載が必要という趣旨が報じられています。**認定は確認できないため、「解決」ではなく「主張」と書きます。**
- **信頼度区分**: 🔴〜🟢の中間。Lean検証は報じられていますが、専門家の完全な検証は未了（Eyink氏「人間側で完全に検証した人はいないと思う」＝Science News）。本記事では企業発表中心のため🔴扱いとし、格上げしません。
- **出典**: https://openai.com/index/navier-stokes-solution/ ／ https://www.claymath.org/news/navier-stokes-announcement/ ／ https://plus.maths.org/navier-stokes-millennium-problem-solved-ai ／ https://www.sciencenews.org/article/ai-math-puzzle-navier-stokes-openai

### 3. リーマン予想・BSD予想など（Quantaの年末総括より）
- Quantaの12/23の記事（年末特集）は、11/20にAlpöge氏が「Claudeと協働してリーマン予想の証明を発見したと信じる」と投稿し、証明が1,700万行のLeanコードで出されたこと、OpenAIがバーチ・スウィンナートン＝ダイアー予想（BSD予想）の解決を主張したことなどを紹介しています。記事は「purported（とされる）」という表現を使っています。
- 筆者の確認範囲では、これらのクレイ研究所による認定は確認できません。人間が読める形での理解も途上とQuantaは伝えています（「Leanで正しいことは確認できたが、誰も理解していない」旨の発言あり）。
- **信頼度区分**: 🟢（Lean検証）だが、命題の意図通りの確認・人間の理解・査読は未了。「解決」とは書きません。
- **出典**: https://www.quantamagazine.org/the-year-mathematics-changed-forever-20261223/

### 4. トンプソン群Fは自動的でない（arXiv 2612.37669, 12/22）
- **問題の説明**: トンプソン群F＝ある種の関数の合成が作る群。「自動的（automatic）」とは、群の要素を有限オートマトン（簡単な機械）で扱える性質のこと。
- **何が主張されたか**: AI支援で「Fは（非同期でも）自動的でない」ことを証明し、**すべての結果をLeanで検証した**と論文が述べています。
- **人間の関与**: 「AI支援」と明記。分担の詳細は筆者未確認。
- **信頼度区分**: 🟡（プレプリント。Lean検証の主張はあるが、第三者の確認は未確認）。
- **出典**: https://arxiv.org/abs/2612.37669

### 5. クレシュチェフ＝マーティン予想（arXiv 2612.41395, 12/24）
- **何が主張されたか**: ある代数（アフィンA型の巡回KLR代数）の既約加群が自己拡大を持たないというクレシュチェフ＝マーティン予想について、Boehmler氏とMarczinzik氏による先行のAI支援証明を、Brundan・Savage・Webster各氏が数学的な言葉で解釈し直した論文。Lean 4でのリポジトリ（bwebste/KleshchevMartinLean）も公開。
- **信頼度区分**: 🟡（プレプリント）。先行の証明も含め、査読の状況は確認できず。人間が内容を理解して再構成した点は前向きな動きです。
- **出典**: https://arxiv.org/abs/2612.41395 ／ https://github.com/bwebste/KleshchevMartinLean

### 6. ヤン・ミルズ予想・P対NP・エルデシュ問題（今週）
- ヤン・ミルズ、P対NPについては、取得データ・検索で新しい大きな動きは確認できませんでした。
- エルデシュ問題は後述のLean形式化の項のとおり、個別問題の形式化記録が進んでいます。

## 📄 arXivの動き

- **2612.41395** (12/24) クレシュチェフ＝マーティン予想の解釈論文（上記案件5）。https://arxiv.org/abs/2612.41395
- **2612.39160** (12/23) Mathformer: 教科書・論文の証明を、依存する定義や引用まで再構築してLeanに自動形式化するエージェント型の手法。https://arxiv.org/abs/2612.39160
- **2612.38572** (12/23) QEDCheck: 自律AI研究が書く論文・コード・ログの矛盾を、Z3（制約ソルバー）とLean 4で横断的に検証する仕組み。https://arxiv.org/abs/2612.38572
- **2612.36966** (12/22) FinLean: 金融理論の発見と形式検証をLeanで行う試み。https://arxiv.org/abs/2612.36966
- **2612.37669** (12/22) トンプソン群Fは自動的でない（上記案件4）。https://arxiv.org/abs/2612.37669
- **2612.35487** (12/21) トンネル効果の減衰における冪乗則の裾を、共鳴幅から予測する物理の論文。AI支援の証明をLean 4で検証したと記載。https://arxiv.org/abs/2612.35487
- **2612.32119** (12/19) 補償付きスケール化ギブンスQR法（連立一次方程式の解法）。Lean検証とAI支援の開発を併記した数値計算の論文。https://arxiv.org/abs/2612.32119

## 🏛 公式・専門家の発信

- **Terence Tao氏のブログ**: 12/19「Lean kernel challenge – stage 1 report」＝SAIRが行うLeanカーネル（証明の最終チェッカー）の性能競技の第1段階が完了、との短報。12/20〜21に2件のゲスト記事（AIと数学の関わりを論じたAdam Larios氏の随筆、人工知能の倫理に関するTanya Klowden氏の寄稿）。いずれも本文は詳しく確認していません。
- **Quanta Magazine**: 12/23「The Year Mathematics Changed Forever」（年末特集。上記案件3）。
- **OpenAI / Google DeepMind**: 取得データ上、期間内の公式記事なし。

## 🔧 形式化（Lean）の進捗（取得時点: 2026-12-26早朝）

- **google-deepmind/formal-conjectures**: ★1,573 / フォーク980 / 最終更新2026-12-25。ラムゼー・トゥーラン予想、ゴロム定規、ヤヌシュ・Greenの未解決問題、Moore graphなどの形式化追加。エルデシュ問題1002を「解決済み」とし形式証明をリンク、623番は「ZFC（標準的な集合論）から独立」と記録。多くは「文の形式化」で、予想の解決ではありません。
- **teorth/erdosproblems**: ★907 / フォーク164 / 最終更新2026-12-25。Palomar登録のLean形式化を問題96・97・603・903・52・833・800などに記録。formal-conjecturesからの状況反映が自動実行されています。
- **leanprover-community/mathlib4**: ★4,917 / 最終更新2026-12-25。v4.38.0-rc2（12/19）。
- **leanprover/lean4**: ★11,203 / 最終更新2026-12-25。v4.38.0-rc2（12/19）。

## 👀 次に見るべき点（筆者の見立て）

- ベアル予想・ナビエ・ストークス・リーマン予想とも、「Lean検証済み」と「人間の理解・査読」のギャップが焦点。人間向けの解説論文が出るかを見たいところです。
- クレイ研究所やAMSが、査読付き論文の掲載を待つ姿勢を維持するか。
- トンプソン群Fなど「AI支援＋Lean検証」を名乗るプレプリントに、専門家のコメントが付くか。
- 年末年始で発表が減るか、続くか。

## ℹ この記事の見方

**信頼度区分**
- 🟢 ①形式検証済み: Lean等の証明支援系で機械が確認。ただし命題が問題の意図に合うかは別途要確認。
- 🔵 ②査読済み・専門家が確認: 著名数学者等の検証コメントなど、根拠が確認できるもの。
- 🟡 ③プレプリント: 未査読・arXiv投稿のみ。
- 🔴 ④主張のみ: 根拠が薄い、反論がある、企業・本人の発表のみ。

区分の根拠が確認できない場合は「③または④・確認できず」とし、格上げしません。ミレニアム懸賞問題を「解決」と書くのはクレイ数学研究所の認定がある場合のみです。「AIが証明した」と「AIが補助した」は区別して書いています。

**取得方法**: arXiv、Terence Taoブログ、DeepMind/OpenAI/Quantaのフィード、GitHub（4リポジトリ）を自動取得（17源すべて成功）し、Web検索で補足。数値は取得時点のものです。**取得できなかった情報源**: なし（DeepMind・OpenAIのフィードは期間内0件）。Taoブログのゲスト記事2件の本文は未確認です。

## 出典

- https://math.mit.edu/~drew/beal/index.html
- https://www.scientificamerican.com/article/ai-solves-the-beal-conjecture-a-difficult-generalization-of-fermats-last-theorem/
- https://www.euronews.com/2026/12/16/openai-claims-another-breakthrough-in-million-dollar-maths-challenge
- https://openai.com/index/navier-stokes-solution/
- https://www.claymath.org/news/navier-stokes-announcement/
- https://plus.maths.org/navier-stokes-millennium-problem-solved-ai
- https://www.sciencenews.org/article/ai-math-puzzle-navier-stokes-openai
- https://www.quantamagazine.org/the-year-mathematics-changed-forever-20261223/
- https://terrytao.wordpress.com/2026/12/19/lean-kernel-challenge-stage-1-report/
- https://terrytao.wordpress.com/2026/12/20/ai-and-the-infinite-beach-of-mathematics/
- https://github.com/google-deepmind/formal-conjectures
- https://github.com/teorth/erdosproblems
- https://github.com/leanprover-community/mathlib4
- https://github.com/leanprover/lean4
- https://github.com/bwebste/KleshchevMartinLean
- arXiv: 2612.41395, 2612.39160, 2612.38572, 2612.36966, 2612.37669, 2612.35487, 2612.32119

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
