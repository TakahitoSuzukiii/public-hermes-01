作成日: 2027-01-02 / STATUS: INFO / TOPIC: MATHPROOF / 対象期間: 2026-12-26〜2027-01-02

# 数学・物理・工学におけるAIによる証明・解決 週次ウォッチ（2027-01-02号）

共通の括り: **AIおよびAIエージェント**。

## 📌 今週のハイライト

- 🟢 **バーチ・スウィンナートン＝ダイアー予想（BSD予想）の「完全な公式」の主張（12/27公開）**: 付属のLean証明は外部の数学者が機械検証。ただし定義が予想の意味と合うかの確認、人間の理解、査読はこれからです。
- 🔴 **ナビエ・ストークス方程式の「外力なし」版（OpenAI, 12/31公開）**: 流体の式が自力で破綻するという主張。Lean証明は公開されたものの、外部の検証は確認できていません。
- 🔴 **大リーマン予想・宇宙検閲仮説の反証なども同時に公開（12/31）**: いずれも企業の公開のみで、外部検証は未確認です。
- 🟢 **エルデシュ問題324番にLeanの解答を記録（1/1）**: 機械検証の記録はありますが、人間の数学者による確認はまだで、問題の状態は「未解決」のままです。
- 📌 **クレイ数学研究所が12/23に声明**: リーマン予想とBSD予想の発表を重要な出来事としつつ、人間の厳密な理解が必要で、評価は急がないという姿勢です。**認定された解決はありません。**

## 🧮 今週の案件

### 1. BSD予想の完全な公式（OpenAI、12/27公開）— 前号の続報
- **問題の説明**: BSD予想＝楕円曲線（ある種の3次方程式が表す曲線）の有理数の解の「多さ」が、L関数（曲線の情報をまとめた関数）の特定の点での振る舞いから分かる、という予想。ミレニアム懸賞問題の一つです。
- **何が主張されたか**: 12/19の階数の一致（解の多さの部分）に続き、先頭の係数まで含む完全な公式を、より一般の対象（数体上のアーベル多様体）で証明したとする8本の論文とLean証明が公開されました。
- **誰が・どのAIで**: OpenAIの未公開の内部モデル。
- **人間の関与**: 原稿はモデルが作成したとされます。人間の関与の詳細は確認できていません。
- **信頼度区分と根拠**: 🟢（Lean部分）。ウォータールー大学のRubinstein氏が独立に検証状況を公開し、公開コミットの全18,108モジュールのコンパイル成功と、11件の命題が標準の公理だけに依存することを報告しています。ただし一部の検査は、2か所を修正した別の版で全件通過したものです。MITのSutherland氏の検査も12/29までに全88件が通ったと第三者のまとめが伝えています（筆者は同氏のページを直接確認していません）。
- **検証の状況**: 査読は未了です。Rubinstein氏は、命題の定義が数学の対象と合っているかの確認は「別の人間の作業」と明記しています。OpenAI自身も、原稿群は磨かれた論文ではなく「生の研究データ」に近いと述べています。
- **出典**: https://math.uwaterloo.ca/~mrubinst/openai_bsd/ ／ https://cairn-commons.com/guides/openai-math-proofs-october-2026 ／ https://github.com/openai/math

### 2. ナビエ・ストークス方程式の「外力なし」版（OpenAI、12/31公開）
- **問題の説明**: ナビエ・ストークス方程式＝水や空気などの流れを表す方程式。滑らかな状態から始めた流れの速度などが、有限の時間で無限大になる（破綻する）ことがあるかが問われています。
- **何が主張されたか**: 外から力を加えなくても有限時間で破綻する例があり、初期状態を少し変えても破綻する（安定である）とする5本の論文。9月のOpenAIの主張は外力を加えた形でした。
- **誰が・どのAIで**: OpenAIの内部モデル。
- **人間の関与**: 詳細は確認できていません。
- **信頼度区分と根拠**: 🔴。Lean証明は公開されていますが、社外での再ビルドや検査、専門家の確認は見つかっていません。
- **検証の状況と背景**: 11/20には、Buckmaster氏とAlpöge氏がClaudeを使った外力なしの破綻の証明を先に発表しています。両者とOpenAIの間には、9月から優先権（誰が先か）をめぐる論争があります。OpenAIは功績や先行研究の扱いを数学界に委ねるとしています。
- **出典**: https://github.com/openai/math/blob/main/history.md ／ https://vibemathlab.com/news/navier-stokes-unforced-blowup-openai-claim-clay-a-b-lean-2026-12 ／ https://github.com/tristanbuckmaster/navier-stokes/ ／ https://www.scientificamerican.com/article/ai-just-solved-the-real-navier-stokes-problem/

### 3. 12/31のその他の公開（大リーマン予想・物理の問題）
- **大リーマン予想とラングランズ相互律**: 大リーマン予想＝素数の分布に関わるリーマン予想を広い関数の仲間へ拡張した予想。ラングランズ相互律＝数論と対称性の理論を結ぶ大きな構想の中心部分。Lean化は一部にとどまると報じられています。🔴
- **宇宙検閲仮説の反証**: 一般相対性理論で、特異点（理論が破綻する点）は事象の地平面の内側に隠れる、という仮説。これが成り立たない初期条件の集まりを構成したと主張しています。🔴
- **ニュートン重力**: 6体以上の天体では、有限時間で無限の彼方へ飛び去る初期条件が無視できない割合で存在する、などの主張。🔴
- **人間の関与と検証**: いずれもOpenAIの内部モデルによる原稿で、1/1時点で外部の検査や専門家の査読は確認できていません。公開本数は集計元により45〜57本と幅があります。
- **出典**: https://github.com/openai/math/blob/main/history.md ／ https://officechai.com/ai/openai-ends-2026-with-claims-on-navier-stokes-blowup-cosmic-censorship-and-the-grand-riemann-hypothesis/ ／ https://i10x.ai/news/openai-mathematics-55-manuscripts-lean-formalization

### 4. クレイ数学研究所の声明（12/23、前号で触れられなかった分）
- Alpöge氏のリーマン予想の発表（11/20）と、BSD予想の文書公開（12/19）を重要な出来事と位置づけました。
- そのうえで、発表から「人間の厳密な理解」に至る道は険しく、懸賞の規則の根本（正しさと、理解に基づく広い受け入れ）は今も有効で、急がない評価に価値があるとしています。
- **したがって本記事では、どのミレニアム懸賞問題も「解決」と書きません。**
- **出典**: https://www.claymath.org/news/millennium-prize-problems-update/

### 5. エルデシュ問題
- **問題の説明**: 数学者エルデシュが残した多数の未解決問題。データベースで状況が管理されています。
- **324番**: 整数係数の多項式 f で、異なる組 (a, b) の和 f(a)+f(b) がすべて異なるものは存在するか、という問題。AIが書いたLean証明が記録されました（記録作業自体もAI支援）。証明の作者は、人間の数学者の確認はまだないと述べています。問題の状態欄は「open（未解決）」のままです。🟢（機械検証の記録のみ）
- **113番**: ある種のグラフの辺の数の上限に関する予想の反証を、2ページで短くまとめた論文。この予想はJanzer氏がすでに反証しており、今回は**別の短い証明**です。AIが見つけた確率的な議論を使い、人間が既存の構成と組み合わせています。🟡
- **出典**: https://github.com/teorth/erdosproblems/commit/9e3e09de10babb035c9b62a7e6f1581e72d7dcf3 ／ https://arxiv.org/abs/2612.43846

### 6. ヤン・ミルズ理論・P対NP・ABC予想
- 今週の取得データと検索では、新しい大きな動きは確認できませんでした。過去の主張（10月のヤン・ミルズ理論の存在、12/12のABC予想など）はいずれもクレイの認定や査読を確認できていません。ABC予想はミレニアム懸賞問題ではありません。

## 📄 arXivの動き

- **2612.50513**（12/29）Leanの形式的な記述を、規則に基づいて自然言語と数式に戻す仕組み。OpenAIのナビエ・ストークス証明とAnthropic側のリーマン予想証明を題材にしています。AI生成の証明で「意味のずれ」がないか、人が確かめる助けになります。翻訳用の辞書はClaude Codeを使って作成。 https://arxiv.org/abs/2612.50513
- **2612.43846**（12/27）エルデシュ問題113番の短い反証（上記案件5）。 https://arxiv.org/abs/2612.43846
- **2612.43941**（12/27）素数の逆数の和の下限を、リーマン予想を仮定してLeanで確かめやすくする証明。リーマン予想そのものの証明ではありません。 https://arxiv.org/abs/2612.43941
- **2612.45268**（12/28、改訂12/29）ホモトピー型理論（図形の性質を扱える論理体系）で、7次元球面のある構造を自動形式化した報告。 https://arxiv.org/abs/2612.45268
- **2612.49132**（12/30）LLM（大規模言語モデル）で検証済みコードを作る費用の小規模調査。自然言語の説明だけを与えた場合、Leanで「成功」に見えた例はすべて必要な定理が抜け落ちていた、と報告しています。形式検証でも命題の確認が欠かせないことを示します。 https://arxiv.org/abs/2612.49132
- **2612.49983**（12/31）ニューラルネットと反復法を組み合わせ、偏微分方程式を高精度で数値的に解く手法（工学向け。数学的な存在証明ではありません）。 https://arxiv.org/abs/2612.49983

## 🏛 公式・専門家の発信

- **DeepMind / OpenAIの公式ブログ、Terence Tao氏のブログ、Quanta Magazine**: 取得データ上、期間内の記事はありません。OpenAIの今週の発表は、公開リポジトリ（openai/math）の更新として行われました。
- **クレイ数学研究所**: 12/23の声明（上記案件4）。

## 🔧 形式化（Lean）の進捗（取得時点: 2027-01-02早朝）

- **google-deepmind/formal-conjectures**（予想の「文」をLeanで書き集めるリポジトリ）: ★1,602 / フォーク1,015 / 最終更新2027-01-01。MathOverflow（数学の質問サイト）由来の問いの形式化が1/1にまとまって追加されました。エルデシュ問題459・712（の派生形）の証明追加、OEIS（整数列の事典）の予想1件の反例も記録されています。多くは「文の形式化」で、予想の解決ではありません。
- **teorth/erdosproblems**: ★914 / フォーク173 / 最終更新2027-01-01。すでに「Lean」扱いの238問に証明へのリンクを追加（12/29）、324番のLean解答を記録（1/1）。161番では一部の場合の形式化を記録しています。
- **leanprover-community/mathlib4**: ★4,972 / 最終更新2027-01-01。期間内の新しいリリースは取得されていません。
- **leanprover/lean4**: ★11,351 / 最終更新2027-01-01。同上。

## 👀 次に見るべき点（筆者の見立て）

- 12/31公開分（ナビエ・ストークス、宇宙検閲など）に、社外の再検査や専門家のコメントが出るか。分野の専門家が要となる構成を確かめやすい流体と相対論から反応が出ると見ています。
- ナビエ・ストークスの外力なし版をめぐる、優先権の扱い。
- BSD予想などで、命題の定義の監査と、人間向けの解説が進むか。
- 「Leanは通ったが、命題がずれている」を見つける道具（自然言語への逆変換など）の重要性が増すと考えます。

## ℹ この記事の見方

**信頼度区分**
- 🟢 ①形式検証済み: Lean等の証明支援系で機械が確認。ただし命題が問題の意図に合うかは別途要確認。
- 🔵 ②査読済み・専門家が確認: 著名数学者等の検証コメントなど、根拠が確認できるもの。
- 🟡 ③プレプリント: 未査読・arXiv投稿のみ。
- 🔴 ④主張のみ: 根拠が薄い、反論がある、企業・本人の発表のみ。外部で検査されていないLean証明の公開もここに含めます。

区分の根拠が確認できない場合は格上げしません。ミレニアム懸賞問題を「解決」と書くのはクレイ数学研究所の認定がある場合のみです。「AIが証明した」と「AIが補助した」は区別して書いています。

**取得方法**: arXiv、Terence Taoブログ、DeepMind/OpenAI/Quantaのフィード、GitHubを自動取得（17件すべて成功）し、Web検索と公開ページの参照で補足しました。数値は取得時点のものです。**取得できなかった情報源**: 自動取得分はなし。Sutherland氏のBSD検証ページは直接確認できていません。OpenAIの原稿本文とLeanコードは、筆者は検査していません。

## 出典

- https://github.com/openai/math
- https://github.com/openai/math/blob/main/history.md
- https://math.uwaterloo.ca/~mrubinst/openai_bsd/
- https://cairn-commons.com/guides/openai-math-proofs-october-2026
- https://www.claymath.org/news/millennium-prize-problems-update/
- https://vibemathlab.com/news/navier-stokes-unforced-blowup-openai-claim-clay-a-b-lean-2026-12
- https://officechai.com/ai/openai-ends-2026-with-claims-on-navier-stokes-blowup-cosmic-censorship-and-the-grand-riemann-hypothesis/
- https://i10x.ai/news/openai-mathematics-55-manuscripts-lean-formalization
- https://github.com/tristanbuckmaster/navier-stokes/
- https://www.scientificamerican.com/article/ai-just-solved-the-real-navier-stokes-problem/
- https://github.com/google-deepmind/formal-conjectures
- https://github.com/teorth/erdosproblems
- https://github.com/leanprover-community/mathlib4
- https://github.com/leanprover/lean4
- arXiv: 2612.50513, 2612.43846, 2612.43941, 2612.45268, 2612.49132, 2612.49983

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
