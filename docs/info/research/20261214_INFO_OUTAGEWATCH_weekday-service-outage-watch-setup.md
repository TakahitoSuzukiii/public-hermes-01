作成日: 2026-12-14 / STATUS: INFO / TOPIC: OUTAGEWATCH

# サービス停止ウォッチ(平日夕方の大手ITサービス障害監視)構築手順

- **記録日:** 2026-12-14
- **種別:** SETUP(構築手順)
- **関連:** 脆弱性ウォッチ(`048_INFO_SETUP_weekday-cve-watch.md`)、インシデントウォッチ(`049_INFO_SETUP_weekday-incident-watch.md`)の「サービス停止版」

## 1. 目的
国内の大手ITサービス(大規模ゲームを含む)と、海外の大手クラウド・テックの「サービス停止・障害・メンテナンス延長」の新着を、平日夕方に1回Discordへ通知する。AI不使用・無料・追加導入なし(Python標準ライブラリのみ)。きっかけは、人気ゲームの長期停止(サーバー移行)の報道を取りこぼしたくない、という要望。

## 2. 全体像
```mermaid
flowchart TD
  A["cron 平日16:15 JST"] --> B["service-outage-watch.py(AI不使用)"]
  B --> C["公式ステータス: GitHub / OpenAI / Anthropic / AWS / Google Cloud / Slack"]
  B --> D["一般報道RSS: ITmedia NEWS / Impress Watch / Yahoo IT"]
  B --> E["Googleニュース検索(許可リストの媒体のみ)"]
  C & D & E --> F["停止語の判定 + 解説記事の除外 + 大手サービス名の限定 + 同一事案の統合 + 通知済みURL除外"]
  F --> G["Discordへ通知(新規なしでも1行)"]
```

## 3. 構成
| 項目 | 内容 |
|---|---|
| スクリプト | `~/.hermes/scripts/service-outage-watch.py` |
| cron | `weekday-service-outage-watch`(平日 16:15 JST、`no_agent`型) |
| 状態ファイル | `~/.hermes/state/service-outage-watch.json`(通知済みURL、30日で破棄) |
| 対象期間 | 直近72時間(月曜に金〜日の分を拾うため)。環境変数`OUTWATCH_HOURS`で試験時に変更可 |
| 時刻の理由 | 17:00のタスクボード巡回、毎時0分の処理、既存ウォッチ(07:30と11:30)を避け、退勤前に当日分を見られる |

## 4. 判定ルール
- **公式ステータス:** 各社の履歴フィード(GitHub、OpenAI、Anthropic、AWS、Google Cloud、Slack)の直近72時間分を、キーワード判定なしで対象にする(掲載自体が障害の記録のため)。サービスごとに新しい順で最大3件、超過分は件数のみ表示する。
- **報道:** 件名に停止系の語(サービス停止、障害、ログインできない、緊急メンテナンス、メンテナンス延長、システム障害、通信障害など)が必須。かつ、本文または件名に**大手サービス名**(ゲームタイトル、通信、決済、金融、SNS、クラウド等)を含むもの。
- **除外:** 解説・決算・株価・キャンペーン記事。脆弱性のみの記事(脆弱性ウォッチの担当)。許可リスト外のGoogleニュースの媒体。
- **状態表示:** 🔴継続/不明、🟢復旧(件名に復旧・解消・resolved等を含む)。区別は件名からの機械判定で、利用者の対処は出典で確認する前提。
- **同一事案の統合:** 同じ事案を複数媒体が報じた場合は、件名の4文字連続の一致で同一事案とみなして1件にまとめ、「+ほかN媒体」と表示。
- **範囲外のゲーム:** 全ゲームではなく、大手の大規模障害・メンテ延長のみ(通知過多の防止)。

## 5. 通知の形式
```
🔴 [報道] 人気ゲームのサービス停止続く、サーバー移行へ
　🕒 12/11 18:30 JST｜スポニチ +ほか2媒体｜🔗 URL
🔴 [公式] GitHub: Disruption with some GitHub services｜12/13 10:20 JST｜🔗 URL
```
新規なしの日は「✅ 新規なし」、情報源が全滅した日は「⚠️ 判定できません」、一部失敗は末尾に「取得失敗」を明示。Discord上限のため1通は約1,990字以内(超過分は「ほかN件」)。

## 6. 構築手順
1. 上記スクリプトを`~/.hermes/scripts/`に配置(標準ライブラリのみ。依存の追加なし)。
2. 構文確認: `python3 -m py_compile service-outage-watch.py`。
3. 試験(状態ファイルを更新しない): `OUTWATCH_STATE=<試験用ファイル> OUTWATCH_HOURS=96 python3 service-outage-watch.py --dry`。
4. cron登録(AI不使用): `hermes cron create --name weekday-service-outage-watch --deliver origin --script service-outage-watch.py --no-agent "15 16 * * 1-5" "<説明>"`。
5. 試験で作った状態ファイルを本番の場所へ移し、初回に過去分がすべて新規として届くのを防ぐ。

## 7. 試験結果(2026-12-14)
- 正常系(`--dry`、直近96時間): 新規13件を検出。大手ゲーム会社の複数タイトルの緊急メンテ(クラウド移行)と長期停止、航空会社の予約・会員サービス停止、Microsoft 365の世界規模の障害、GitHubの公式障害を拾えた。同一事案の複数媒体は「+ほかN媒体」に統合された。
- 重複除外: 通常実行の直後にもう一度実行すると「✅ 新規なし」になることを確認(試験用の状態ファイルで実施。本番の状態ファイルは触らない)。
- 構文確認(`py_compile`)は成功。

## 8. 失敗した方法・直した点
- 公式ステータスが1サービスで多数並び、通知が長くなる → サービスごとに最大3件へ制限した。
- Microsoft 365・Azureは公式ステータスのフィードを対象にしていない。報道とGoogleニュースで補う(Microsoft 365の障害は報道で検出できた)。
- 公式ステータスは復旧済みの履歴も含む。🟢復旧の表示で区別する。
- 試験実行は、状態ファイルを更新しない`--dry`で行うこと(通常実行だと既読になる)。

## 9. 既知の制約
- キーワード判定のため、過検知・見落としがある。運用しながら語を調整する前提。
- 報道ベースのため、速報性は公式より遅い。重大な障害は、各社の公式ステータスで確認する。
- 復旧状態は件名からの推定。公式ステータスは履歴のため、「復旧済みの過去72時間分」も新規として届く(初回は特に多い)。

## 10. 参考(公式ドキュメント)
- Hermes cron: https://hermes-agent.nousresearch.com/docs
- 各社ステータス: https://www.githubstatus.com/ 、https://status.openai.com/ 、https://status.claude.com/ 、https://health.aws.amazon.com/health/status 、https://status.cloud.google.com/

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
