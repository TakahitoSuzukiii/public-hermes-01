作成日: 2026-12-18 / STATUS: INFO / TOPIC: HERMES

# スキルの自動更新と整理の構築(2026-12-18)

- **記録日:** 2026-12-18
- **種別:** SETUP(構築手順)
- **概要:** Hermes のスキルを「出所」で3つに分け、安全に更新できるものだけを毎週自動で更新し、外部由来のものは検知して通知する仕組みを作りました。あわせて、廃止された古いスキルを整理しました。
- **参照:** `hermes skills --help`(check / update / audit / install / uninstall)、Hermes 公式ドキュメント(https://hermes-agent.nousresearch.com/docs)。

## 1. 方針:出所ごとに、経路を1つに寄せる

| 層 | 対象 | 更新方法 |
|---|---|---|
| A層 | Hermes 公式のハブ版(12個) | **毎週金曜 00:00 に自動更新**(監査つき・失敗時は自動復元) |
| B層 | 外部由来(archify、officecli など) | **検知して通知のみ。更新は手動**(信頼性チェックの後) |
| C層 | 自作(約17個。diagram-design も、ここに含める) | 対象外 |

同梱(builtin)3個は、Hermes 本体の更新に追従します。

## 2. A層:自動更新ジョブ
- cron の `no_agent` ジョブ `weekly-skills-autoupdate`(LLM 不使用、更新があった時と異常時のみ通知)。
- スクリプト: `~/.hermes/scripts/skills-autoupdate.py`

```mermaid
flowchart TD
    A["金曜 00:00"] --> B["hermes skills check"]
    B -->|更新なし| Z["無音で終了"]
    B -->|更新あり| C["skills を tgz に退避<br/>3世代保持"]
    C --> D["hermes skills update"]
    D --> E{"事後確認"}
    E -->|OK| F["更新したスキルを通知"]
    E -->|"監査の悪化 / スキル数の変化 / 異常終了"| G["退避から自動復元して通知"]
```

- 監査(`hermes skills audit`)の評価が、更新前より悪化した場合に、復元します。更新前から DANGEROUS のものは、さらに悪化しても検知できません(制約)。
- 砂場での試験: 更新なし(無音)、成功、スキル消失での復元、監査悪化での復元を確認済みです。

## 3. B層:archify の更新検知
- 同じスクリプトの末尾で、本家の公開マニフェスト(stable)を読み、導入版より新しければ、**1つの版につき1度だけ**通知します(メジャーは🚨、それ以外は🔔)。
- 自動更新はしません。理由: 実行ファイルと Node 依存を含む外部コードのため、更新前に信頼性チェックが必要だからです。
- 更新手順(手動): 退避 → 作者・ライセンス・sha256 の照合 → コードの目視(子プロセス・通信・難読化・資格情報) → 配置 → 付属サンプルで validate / render / check。
- 通知の文面は、版の偽装による試験で確認し、元に戻しました。

## 4. 実施した整理
- **上流で廃止された孤児3個を、アンインストール:** huggingface-hub、weights-and-biases(各社の公式スキル集に移行)、touchdesigner-mcp(プラグインのカタログへ移行)。
- **古い同梱の残骸10個を、`skills/.archive/` へ退避(削除ではなく、復元可能):** github-* の6個(現行の `github` に統合)、ocr-and-documents・nano-pdf(pdf 系に吸収)、session-librarian、plan(`/plan` コマンドに昇格)。
- **公式版へ入れ替え(ハブ管理へ移行):** blogwatcher、research-paper-writing(旧版は手元編集なし)、merge-reconciler(公式の agent-merge-conflict-arbiter に改名。本文は同一)。
- **archify を 2.17.0-dev.1 → 3.3.5(stable)へ更新:** 作者(2019年作成のアカウント、★11万)、Apache-2.0、zip の sha256 が公式のマニフェストと一致、コード検査(難読化・eval なし、外部通信は自社の更新マニフェスト・GitHub API・ローカル解析サーバーのみ、テレメトリなし)を確認しました。付属サンプルの検証・生成・チェックが成功しました。
- **officecli:** スキルは上流 v1.0.165 と完全一致、本体も最新のため、更新不要でした。

## 5. 退避と切り戻し
- `~/.hermes/backups/skills-autoupdate/` に、作業ごとの退避(`pre-uninstall-*`、`pre-official-swap-*`、`pre-archify3-*`)があります。
- 戻す手順: 該当 tgz を展開して `skills`(archify は `.agents` も)を置き換えます。
- 3系は、メジャー更新のため、図の出力が変わる可能性があります(旧 2.17 は、退避から戻せます)。

## 6. 留意点
- 本家の `.skill-lock.json` のハッシュは古いままです(`npx skills` で更新通知が出ることがありますが、実害なし)。
- 公式のハブ版の自動更新は、まだ実際の更新での失敗を再現していません(模擬のみ)。
