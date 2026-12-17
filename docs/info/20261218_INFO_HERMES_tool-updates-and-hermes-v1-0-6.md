作成日: 2026-12-18 / STATUS: INFO / TOPIC: HERMES

# 周辺ツールの自動更新の整備と、Hermes 本体 v1.0.6 への更新(2026-12-18)

- **記録日:** 2026-12-18
- **種別:** SETUP(構築手順・作業記録)
- **概要:** 古かったツールを更新し、週次の夜間自動更新を整備し、Hermes 本体を v1.0.0 から v1.0.6 へ更新した作業の記録です。マスキング済み(実値・認証情報は記載しません)。
- **参照した公式情報:** Go 公式のインストール手順(https://go.dev/doc/install)、GitHub MCP Server のリリース(https://github.com/github/github-mcp-server/releases)、`hermes update --help` / `--plan` / `--check`(ローカルの公式 CLI のヘルプ)。

## 0. 全体像

```mermaid
flowchart TD
    A["現状調査<br/>各ツールの版を公式の最新と照合"] --> B["仕分け<br/>自動更新できる/できない"]
    B --> C["週次の夜間自動更新を追加<br/>uv / Claude CLI / github-mcp"]
    B --> D["sudo が必要なものは手動<br/>Chrome / Go"]
    C --> E["更新前バックアップ(全体)"]
    D --> E
    E --> F["手動更新<br/>github-mcp v2 / Hermes 本体"]
    F --> G["事後確認<br/>MCP / cron / 設定の差分"]
    G --> H["版管理の記録を更新<br/>config v13 / USER v6"]
```

## 1. 更新前の状況と仕分け

| 対象 | 更新前 | 更新後 | 方法 |
|---|---|---|---|
| uv | 0.12.3 | 0.13.17 | 週次ジョブ(自動) |
| Claude CLI | 2.1.341 | 2.1.352 | 週次ジョブ(自動) |
| github-mcp-server | 1.8.0 | 2.4.1 | 手動(メジャー更新のため自動対象外) |
| Chrome | 159.0.8154.58 | 159.0.8154.112 | 手動(sudo)。土曜の apt 更新にも含まれる |
| Go | 1.26.5 | 1.27.5 | 手動(sudo・公式の tar 展開)。自動更新は不要と判断 |
| Hermes 本体 | v1.0.0 | v1.0.6 | 手動(`hermes update`。ゲートウェイ再起動を伴う) |

**自動更新にしない理由**
- Go / Chrome: root 所有のため sudo が必要(Prime は sudo を使えない運用)。
- github-mcp のメジャー更新: 破壊的変更の恐れがあるため通知のみ。
- Hermes 本体: ゲートウェイの再起動を伴うため手動。

## 2. 週次の夜間自動更新(LLM 不使用・無音方式)

- スクリプト: `~/.hermes/scripts/auto-update.sh <uv|claude-cli|github-mcp> [--dry]` と、薄いラッパー3本(`auto-update-<名前>.sh`)。
- 動作: 更新できた時と失敗した時だけ通知(無音=異常なし)。旧版を `~/.hermes/backups/auto-update/` に3世代退避。
  - uv / github-mcp: 更新後の動作確認に失敗したら旧版へ自動で戻す。
  - github-mcp: 公式のチェックサムを照合。メジャー版が変わる場合は適用せず、1回だけ通知。
- 状態: `~/.hermes/state/auto-update.json`。

| ジョブ | スケジュール(JST) |
|---|---|
| weekly-uv-autoupdate | 毎週火曜 00:30 |
| weekly-claude-cli-autoupdate | 毎週水曜 02:00(既存の LLM ジョブをスクリプト化し、更新先を `~/.local` 側へ修正) |
| weekly-github-mcp-autoupdate | 毎週木曜 00:30 |
| weekly-apt-update-report | 毎週土曜 05:30(apt 週次更新と unattended-upgrades の結果通知) |

**判明した事項**
- WSL には、すでに systemd タイマーによる `apt update` + `apt upgrade`(毎週土曜 04:30)と、`unattended-upgrades`(毎日)がある。Chrome(Google の apt リポジトリ)はこれに含まれる。
- 以前の Claude CLI 更新ジョブは、使われていない nvm 側のコピーを更新しており、実際に使われる `~/.local` 側が古いままだった。

## 3. 更新前のバックアップ

保管先: `~/.hermes/backups/pre-update-20261218/`(権限 700。機密を含むため外へ出さない)。
- `hermes-agent.tgz` / `installs.tgz` / `node.tgz` / `hermes-config-state.tgz` / `usr-local-go.tgz` / `opt-google-chrome.tgz` / `claude-cli-npm.tgz`
- `db/`(SQLite の整合コピー)、`github-mcp-server.v1.8.0`、`uv` の旧版
- `VERSIONS.txt`(更新前の版)、`SHA256SUMS.txt`、`ROLLBACK.md`(切り戻し手順)
- 検証: すべてのアーカイブを展開テストして読み取り成功を確認。
- 追加: `hermes update --backup` による公式のフルバックアップ(zip、`hermes import` で復元)。

## 4. 手動更新の手順と検証

### 4.1 Chrome(sudo)
```
sudo apt update
sudo apt install --only-upgrade google-chrome-stable
google-chrome --version
```
検証: ヘッドレス起動で空ページの取得に成功。

### 4.2 Go(sudo。公式手順)
```
curl -LO https://go.dev/dl/go1.27.5.linux-amd64.tar.gz
echo "<公式のSHA-256>  go1.27.5.linux-amd64.tar.gz" | sha256sum -c -
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go1.27.5.linux-amd64.tar.gz
/usr/local/go/bin/go version
```
注意: 古い `/usr/local/go` を削除してから展開する(上書き展開は古いファイルが残るため非推奨)。

### 4.3 github-mcp-server v1.8.0 → v2.4.1
1. 公式リリースの tar とチェックサムを取得し、照合。
2. 一時フォルダで、新旧の両方を MCP の実通信(初期化、道具一覧、`get_me`)で検証。旧 44個、新 47個。削除された道具はなし、追加は `ui_get` / `update_issue_comment` / `update_issue_status`。
3. 旧版を退避してから、`~/go/bin/github-mcp-server` を入れ替え、再検証。
4. 反映は Hermes の再起動後。

### 4.4 Hermes 本体 v1.0.0 → v1.0.6
- 事前確認(読み取りのみ): `hermes update --check`(stable v1.0.6 が候補)、`hermes update --plan`(再起動は drain-first)。
- 実行(WSL のターミナルで鈴木さんが実施。Prime 自身はゲートウェイを再起動できない):
  ```
  hermes update --backup
  ```
- 実行中、処理中のチャット応答が終わるまで更新が待機する(「live work is never interrupted」)。応答が終われば自動で再開し、ゲートウェイが再起動された。
- 失敗した方法・誤解: 週次の通知ジョブが main と比較していたため「5,825コミット遅れ」と過大に表示されていた。実際は stable チャネルの v1.0.0 → v1.0.6(7章のとおり、通知ジョブは修正済み)。

## 5. 事後確認の結果

- Hermes v1.0.6、ゲートウェイと ccproxy は稼働、MCP 4/4 有効、cron 32件すべて有効(モデル固定20件も維持)。
- 脆弱性ウォッチを、新しい管理版 Python で `--dry` 実行して成功。cron スクリプト5本の構文も正常。
- 管理版 Python には openpyxl がないが、月次トレーニングレポートは、スクリプト側のフォールバック(venv の site-packages を読み込む)で import できることを確認(openpyxl 3.1.5)。**修正は不要**。

## 6. 設定の差分の整理(版管理 config v13 / USER v6)

- `config.yaml`: 記録(v12)との差分は、Hermes の更新による自動変更が大半(`_config_version` 49 → 59、承認コマンド一覧の追加、プラグインの追加)。
- **`delegation.max_iterations: 250` は復元しない**と判断した。理由: Hermes 本体の設定移行(56 → 57)が、「250 では長い委譲タスクが途中で打ち切られる」ため、意図的に 250 を外し、上限なし(`agent.max_turns` と同様)にしたもの。復元すると、公式が直した不具合を戻すことになる。上限が必要になった場合のみ、`delegation.max_iterations` を明示する。なお更新前のバックアップ時点で、すでに `delegation: {}` だった。
- `USER.md`: 記録(v5)には、旧テンプレートの余り行が含まれていた。実ファイルは、その後のメモリ更新で、新しい項目が追加され、余り行も除かれた状態。実ファイルが正しいため、これを v6 として登録した。
- 登録の方法: `versioned_edit.sh` に「現状の採用」コマンドがなく、`edit` はドリフト検知時に旧版へ戻して**実ファイルを上書きしてしまう**ため使わず、`sysfile-versions/<key>/` のスナップショットと `meta.json`(版、パス、hash)を、同じ形式で手作業で更新した。事前に `sysfile-versions` を退避済み。結果、5ファイルすべて「記録と一致」。

## 7. 既知の事項・方針の記録

- **TTS の音量パッチ(対応不要・記録):** `config.yaml` の `tts.edge.volume: 3.5` を、edge-tts に渡す3行のローカルパッチは、TTS の処理が別ファイル(`speech/synthesis/providers.py`)へ移動した際に、失われていた。v1.0.6 でも音量の処理はない。鈴木さんの判断で**当て直しは不要**。古い退避(stash、11/9 の更新時のもの)は、そのまま残している。
- **`hermes-update-check.sh` の修正(対応済み):** 旧版は `origin/main` との差のコミット数を出しており、stable チャネルの実態と合わず過大表示だった。公式の `hermes update --check` の出力で判定する形に直した(毎週土曜 02:00 のスケジュールは変更なし)。
  - 最新なら無音。更新があれば「現在 v1.0.6 → stable vX.Y.Z」を1メッセージで通知。判定不能(ネットワーク失敗、コマンド無し、公式の文言変更)のときは、無音にせず警告を出す。
  - 終了コードではなく出力の文言で判定する(更新あり時の終了コードは未確認のため)。現在版は `vX.Y.Z` 形式のタグだけから取る(`git describe` は別系統の `canary` タグを返すため)。
  - 検証: 実機(最新で無音)、更新ありの模擬、失敗の模擬(終了コード 3)、コマンド無しの模擬、構文チェック。変更前は scratch に退避。
- Go は自動更新しない(使う用途が見当たらないため)。Chrome は土曜の apt 更新に任せる。

## 8. 切り戻し

`~/.hermes/backups/pre-update-20261218/ROLLBACK.md` を参照。Hermes 本体は、公式のフルバックアップの zip を `hermes import` で復元する方法もある。
