作成日: 2026-12-14 / STATUS: INFO / TOPIC: MATHPROOF

# 数学・物理・工学のAI証明ウォッチ(週次)構築手順

- **記録日:** 2026-12-14
- **種別:** SETUP(構築手順)
- **関連:** AI・AIエージェント週次ウォッチ群(skills / mcp / context / security)の「数学・物理・工学」版

## 1. 目的
AIによる数学・物理・工学の証明や問題解決の動向(ナビエ・ストークス方程式、ヤン・ミルズ理論、リーマン予想、abc予想、エルデシュ問題、形式検証など)を、週1回、日本語の記事にして公開リポへ自動でpushする。主張の誇張が多い分野のため、**信頼度区分を必須**にしている。

## 2. 全体像
```mermaid
flowchart TD
  A["cron 毎週土曜 03:30 JST"] --> B["fetch.mjs --topic math(LLM不使用・約30秒)"]
  B --> C["arXiv / 専門家ブログ・公式ブログRSS / Quanta / GitHub(形式化リポ)"]
  C --> D["out-math/latest.json"]
  D --> E["LLMが補助検索と裏取りを行い記事化"]
  E --> F["機微情報の検査"]
  F --> G["docs/info/news/ へ保存 + GitHubへpush + Discord通知"]
```

## 3. 構成
| 項目 | 内容 |
|---|---|
| cron名 | `weekly-ai-math-proof-watch`(土曜 03:30 JST) |
| データ取得 | `~/optimus/tasks/ai-watch/fetch.mjs --topic math`(Node標準のfetchのみ。依存の追加なし) |
| 出力 | `out-math/latest.json`(取得失敗した情報源は`errors`に記録。全滅なら`allFailed`) |
| 記事 | `docs/info/news/YYYYMMDD_INFO_MATHPROOF_ai-math-proof-weekly.md` |
| モデル | 最新Sonnet(軽量な定型処理のため) |
| ツール | web、terminal、file、github-mcp |
| 時刻の理由 | 土曜は 02:00(更新確認)と 04:30(設定ファイル動向)の間で、他のジョブと重ならない |

## 4. データ取得の情報源(すべて公開情報)
- arXiv(数学、数理物理、論理・AIの分類。AI語と数学語の**両方**を含むものだけ残す。礼儀として3.5秒間隔)
- 専門家のブログ、DeepMind / OpenAIの公式ブログ、Quanta Magazine(RSS)
- GitHub: Lean の mathlib、DeepMindの形式化リポジトリ、エルデシュ問題のデータベース(commits / releases / 最終更新)

## 5. 信頼度区分(記事の必須項目)
- 🟢 形式検証済み(Lean等で機械が確認)
- 🔵 査読・専門家が確認(根拠を明記)
- 🟡 プレプリント(未査読)
- 🔴 主張のみ(根拠が薄い・反論あり)
- 根拠が確認できなければ格上げしない。ミレニアム懸賞問題は、クレイ数学研究所の認定がない限り「解決」と書かせず、「主張」「部分的な進展」とする。
- 「AIが証明した」と「AIが人間の証明を補助した/形式化した」を区別し、人間の関与を明記する。

## 6. 構築手順
1. `fetch.mjs`のバックアップを取る。
2. `math`トピックを追加(使い方の説明文、許可リスト、末尾の`expected`直前へのブロック追加のみ。**既存4トピックは触らない**)。
3. 構文確認: `node --check fetch.mjs`。
4. 単独実行: `node fetch.mjs --topic math --days 7`。`errors`が0件であることを確認(今回は約30秒、エラー0)。
5. cron登録: `hermes cron create --name weekly-ai-math-proof-watch --deliver discord --model <最新Sonnet> --provider <プロバイダ> --workdir ~/optimus "30 3 * * 6" "<プロンプト>"`。
6. `enabled_toolsets`を既存ジョブに揃える(作成コマンドでは指定できないため、管理ツールのupdateで設定)。
7. 試験実行(手動)。公開リポへのpushまで走る。

## 7. 試験結果(2026-12-14)
- データ取得: 約30秒、エラー0。
- 記事生成: 約3分、公開リポへpush済み。
- 機微情報の検査: パス、ユーザー名、メール、トークンの出現は0件。「当環境」等の運用者表現も0件。
- 記事は、案件ごとに信頼度区分と根拠が付いていることを目視確認。

## 8. 失敗した方法・注意
- arXivの複合クエリは、関連しない論文が混ざる → 取得後にAI語×数学語でキーワード再フィルタ。
- 公式ブログのRSSは、空で返る週がある → 取れなかった情報源は記事末尾に明記する設計。
- 試験実行でも公開リポへのpushまで走る。事前に承認を得ておく。
- `--skill`などのオプションは、位置引数(スケジュール、プロンプト)より前に置く。

## 9. 既知の制約
- 数学的な正しさをLLMが判定しているわけではない。**他者の検証コメントや形式検証の有無を報告する**のが役割。
- 本文を取得できない出典は、見出しと要約のみの確認と明記する。

## 10. 参考(公式ドキュメント)
- Hermes: https://hermes-agent.nousresearch.com/docs
- arXiv API: https://info.arxiv.org/help/api/index.html
- Lean mathlib: https://github.com/leanprover-community/mathlib4

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
