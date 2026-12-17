作成日: 2026-12-18 / STATUS: INFO / TOPIC: HERMES

# 外部スキル(コミュニティ製)の導入(2026-12-18)

- **記録日:** 2026-12-18
- **種別:** SETUP(導入手順と判断記録)
- **概要:** 人気の外部スキル集 4 つを、信頼性チェックのうえで、**Hermes 公式のハブ経由(skills.sh の索引)**で、厳選して導入しました。ハブ経由なので、`hermes skills check` の追跡対象で、毎週金曜 00:00 の自動更新に含まれます(063 を参照)。
- **参照:** `hermes skills search / inspect / install --help`、Hermes 公式ドキュメント(https://hermes-agent.nousresearch.com/docs)。

## 1. 方針
- 全部は入れず、**価値の高いものだけを厳選**します。スキルの索引は、毎回のプロンプトに載り、トークンが増えるためです。
- 導入前に、スキルのフォルダを tgz に退避します。
- 監査(`hermes skills install` が自動で行うスキャン)の結果を、必ず確認します。
  - SAFE: そのまま導入。
  - CAUTION(ブロック): 指摘行を原典で読み、誤検知なら `--force`。
  - DANGEROUS: `--force` でも導入できません。内容を読んで報告し、鈴木さんが判断します。

## 2. 信頼性チェックの結果(API で取得した値)

| リポジトリ | ライセンス | 作者の実績 | スキル数 | 備考 |
|---|---|---|---|---|
| mattpocock/skills | MIT | 2017 年作成のアカウント、フォロワー約6万、公開リポ228 | 39 | 実行ファイルは雛形・設定のみ |
| obra/superpowers | MIT | 2009 年作成、フォロワー約1万、公開リポ234 | 15 | フック・プラグインがあるが、ハブ経由では入らない |
| cloudflare/security-audit-skill | MIT | 組織、2010 年作成、フォロワー約2万 | 2 | 依存の問い合わせで公開レジストリへ通信する機能あり |
| DietrichGebert/ponytail | MIT | 2023 年作成、公開リポ3つのみ(実績が薄い) | 7種 | 常時フックのプラグイン形式を含む |

- コードの検査は、正規表現で、ネットワーク・子プロセス・eval・難読化・資格情報を走査し、ヒットした箇所を読む方式です。**全ファイルの精読ではありません。**
- 星の数などは、API の値です(第三者の検証ではありません)。

## 3. 導入したもの(14個)
- **superpowers(7):** systematic-debugging、test-driven-development、verification-before-completion、writing-plans、requesting-code-review、receiving-code-review、brainstorming。
- **mattpocock(4+1):** diagnosing-bugs、tdd、handoff、research。grill-me は、Hermes の同梱版に解決されました(本体の更新に追従)。
- **ponytail(3):** ponytail、ponytail-review、ponytail-debt。

導入のコマンド(例):

```bash
cp -a ~/.hermes/skills ~/.hermes/backups/...   # 退避(tgz)
hermes skills install skills-sh/obra/superpowers/test-driven-development --yes
hermes skills check    # 追跡されていること(最新)の確認
```

## 4. 判断の記録

```mermaid
flowchart TD
    A["候補のスキル"] --> B["ハブで導入 + 自動監査"]
    B -->|SAFE| OK["導入(自動更新の対象)"]
    B -->|CAUTION| C["指摘行を原典で確認"]
    C -->|誤検知| F["--force で導入"]
    B -->|DANGEROUS| D["内容を報告 → ユーザー判断"]
    D -->|見送り| X["導入しない"]
```

- **systematic-debugging(CAUTION):** 指摘は `printenv IDENTITY >/dev/null && echo ...` の行でした。環境変数が設定されているかを調べるデバッグ例で、値は出力されません。誤検知と判断し、`--force` で導入しました。
- **security-audit(DANGEROUS、見送り):** 指摘は、GitLab CI のサンプルにある自社 CI API への `curl` と、弱点の兆候を列挙したキーワード(ssh、setuid など)で、実行コードではなく説明とサンプルが大半でした。ただし、ハブは DANGEROUS を通さないため、手動配置か見送りの選択になり、**見送り**としました。
- **ponytail:** 「スキルだけ」を導入しました。
  - 入れないもの: プラグイン(`pre_llm_call` などの常時フックで、毎ターン指示を注入するため。勝手に介入する形になり、HITL の方針と衝突します)、task-to-pr(勝手に PR を出す方向)、audit、gain、help。
  - 運用: 「ponytail で」などの**明示的な指示があった時だけ**適用します。説明文の「どのコーディング作業にも使う」では、自動適用しません。
  - 理由: 作者の実績が薄く、フックの全文は未精読のため、影響範囲を最小に絞りました。
- **research:** 同名の分類フォルダがあり、`research/research` に入りました(`--name` は効きませんでした)。紛らわしいですが、そのまま運用します。

## 5. 切り戻し
- 退避: `<hermes-home>/backups/skills-autoupdate/pre-hubinstall-*.tgz`。
- 個別の取り外し: `hermes skills uninstall <name> --yes`。

## 6. 留意点
- 導入後のスキルの総数が増え、毎回のプロンプトのトークンがわずかに増えます。使わないものは、アンインストールで整理できます。
- コミュニティ製のスキルは、自動更新で内容が変わります。更新時は、監査の評価が悪化した場合に、自動で復元されます(063 を参照)。ただし、更新前から評価が高い(CAUTION 以上)ものは、さらに悪化しても検知できません。
