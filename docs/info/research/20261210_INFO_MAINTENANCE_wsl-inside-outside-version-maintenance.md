作成日: 2026-12-10 / STATUS: INFO / TOPIC: MAINTENANCE

# WSL の中と外：バージョン一覧・確認・更新コマンドと、再起動の要否(メンテナンス手順書)

- **記録日:** 2026-12-10
- **位置づけ:** WSL2(Windows上でLinuxを動かす仕組み。以下WSL)上でAIアシスタント(Hermes)を運用する環境で、「どのソフトが何の版か」「最新か」「どう更新するか」「更新後に再起動が要るか」を、WSLの中と外に分けてまとめた運用手順書。
- **検証状況:** 「確認コマンド」は、すべて2026-12-10に実機で実行した結果にもとづく。「更新コマンド」のうち、実行したものには【実行済】、今回は更新対象がなく実行しなかったものには【未実行】を付けた。
- **注意:** ホスト名・ユーザー名・IPなどの環境固有情報は載せていない(`<...>`で表記)。

## 0. 全体像(どこに何があるか)

```mermaid
flowchart TB
  subgraph WIN["WSLの外: Windows"]
    W1["Windows本体 - Windows Update"]
    W2["WSL本体とLinuxカーネル - wsl --update"]
    W3["Windowsアプリ - winget: Tailscale・Git・PowerShell等"]
  end
  subgraph LNX["WSLの中: Ubuntu"]
    L1["OSパッケージ - apt"]
    L2["Claude Code - npm"]
    L3["Hermes本体 - git・stableチャンネル"]
    L4["Node.js - Hermes同梱の置き場"]
    L5["ccproxy-api - pip"]
    L6["常駐サービス3本 - systemd --user"]
  end
  W2 -->|"カーネルを提供"| LNX
  L3 --> L6
  L5 --> L6
```

重要な点は、**WSLのLinuxカーネルは、Ubuntuの`apt`では更新されない**こと。カーネル(`uname -r`で見える版)は、Windows側の`wsl --update`で更新する。

## 1. WSLの中(Ubuntu)

### 1-1. バージョン一覧と確認コマンド

| 対象 | 確認コマンド | 2026-12-10時点の値 | 見方 |
| :-- | :-- | :-- | :-- |
| OS | `lsb_release -ds` | Ubuntu 24.04.5 LTS | LTSは長期サポート版 |
| カーネル | `uname -r` | 6.6.87.2-microsoft-standard-WSL2 | 末尾に`microsoft`があればWSL提供。aptでは上がらない |
| apt更新待ち | `apt list --upgradable` | 0件 | 何も出なければ最新。出る場合は`[upgradable from: 旧版]`と表示 |
| 再起動要否 | `ls /var/run/reboot-required` | ファイルあり | **ファイルがあれば再起動推奨**。理由は`cat /var/run/reboot-required.pkgs`(今回はdbus) |
| Claude Code | `claude --version` | 2.1.341 | 最新との比較は、次の行を使う |
| Claude Code最新版 | `npm view @anthropic-ai/claude-code version` | 2.1.341 | 上と同じ数字なら最新 |
| Hermes | `hermes --version` | v1.0.0 (2026.9.24) stable | `stable`は安定版の更新経路に乗っている意味 |
| Hermes更新確認 | `hermes update --check` | 時間切れ(後述) | 通常は「更新あり/なし」が出る |
| Node.js / npm | `node -v` / `npm -v` | v22.24.0 / 10.9.9 | 22系は長期サポート(LTS)枠。最新は`https://nodejs.org/dist/index.json`で確認 |
| ccproxy-api | `ccproxy --version` | 0.2.10 | 最新は`pip index versions ccproxy-api`の先頭 |
| 常駐サービス | `systemctl --user is-active hermes-gateway optimus-ccproxy optimus-taskboard` | active ×3 | `active`が正常。`failed`や`inactive`なら要調査 |
| Hermes全体状態 | `hermes status` | Gateway running・cron 26本有効 | Gatewayが`running`で、接続先(Discord等)が並べば正常 |
| 認証状態 | `hermes auth list` | anthropic 2件 | 認証情報が並ぶ。Claudeトークン残りは、認証ファイルの`expiresAt`(ミリ秒)から計算 |
| Hermes用Python | `<hermes>/venv/bin/pip list --outdated` | 多数が古い表示 | **Hermesが版を固定している。手で上げない** |

Hermesの更新確認(`hermes update --check`)は、今回、GitHubへの問い合わせが60秒で時間切れになった。代わりに、次の手順で最新を確認した。

```bash
cd ~/.hermes/hermes-agent
git fetch --tags origin
git describe --tags                    # 現在の版(今回は v1.0.0 = stable)
git tag --sort=-v:refname | head -3    # 新しいタグ(rc=試験版)が出ていないか
```

`rc`(Release Candidate、試験版)が付いたタグは、stableチャンネルでは更新対象にならない。

### 1-2. 更新コマンドと見方

| 対象 | 更新コマンド | 成功の見方 | 状況 |
| :-- | :-- | :-- | :-- |
| OSパッケージ | `sudo apt update`、`sudo apt upgrade` | 再度`apt list --upgradable`が0件。`kept back`が出たら`sudo apt full-upgrade`を検討 | 【実行済】(運用者) |
| 更新の予行 | `apt-get -s dist-upgrade` | `0 upgraded, 0 newly installed`なら最新 | 【実行済】 |
| Claude Code | `claude update`、または`npm install -g @anthropic-ai/claude-code@latest` | `claude --version`が最新版と一致 | 【実行済】(運用者)。今回の確認時点で最新 |
| Claude再ログイン | `claude`を起動して`/login`。または`hermes auth add anthropic` | ブラウザで承認後、`claude -p "OKとだけ返答"`で「OK」が返る | 【実行済】(運用者) |
| Hermes本体 | `hermes update` | `hermes --version`が上がる。**ゲートウェイが再起動され、実行中のエージェントが止まる** | 【実行済】(運用者) |
| Node.js | 下の手順(置き場を丸ごと差し替え) | `node -v`が新版で、`claude --version`も動く | 【実行済】22.23.2→22.24.0 |
| ccproxy-api | `pip install -U ccproxy-api`(導入方法により`pipx upgrade`) | `ccproxy --version`が上がる | 【未実行】(更新不要だった) |
| Hermes用Python | **手で更新しない**。`hermes update`に任せる | - | 方針 |
| OS側のpip一覧 | **手で更新しない**(Ubuntuが管理) | - | 方針 |

**Node.jsの更新手順(実行・検証済み)**

Hermesが`~/.hermes/node`にNode.jsを置いているため、公式配布物で差し替える。

```bash
V=v22.24.0; A=node-$V-linux-x64.tar.xz
curl -sfLO https://nodejs.org/dist/$V/$A
curl -sfL https://nodejs.org/dist/$V/SHASUMS256.txt | grep " $A$" > sha.txt
sha256sum -c sha.txt                          # "OK" が出ること(改ざん・破損の検出)
tar xf $A
cp -a ~/.hermes/node ~/.hermes/node.bak-<旧版>   # 切り戻し用の退避
cp -a --remove-destination node-$V-linux-x64/. ~/.hermes/node/
node -v && npm -v && claude --version
```

- `--remove-destination`が必要な理由: 実行中のファイルは上書きできず「Text file busy」になるため、いったん削除して置き直す。
- 切り戻し: 退避したフォルダを戻す。
- 差し替え後、動いていたNodeプロセス(MCPサーバ等)は旧版のまま動き続ける。**新版になるのは、次回の起動から**。

### 1-3. 更新後の簡易動作確認

```bash
claude -p "OKとだけ返答"                                  # Claudeログイン(「OK」が返る)
hermes status                                             # Gateway running、Jobsが有効
systemctl --user is-active hermes-gateway optimus-ccproxy optimus-taskboard   # active x3
~/.hermes/scripts/ccproxy-healthcheck.sh                  # STATE=OK
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8990/health          # 200
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:18790/api/info/tree  # 200
npx -y @playwright/mcp@latest --version                   # Node経由のMCPが起動する
```

## 2. WSLの外(Windows)

### 2-1. 確認コマンド(PowerShellまたはコマンドプロンプト)

| 対象 | 確認コマンド | 今回の値 | 見方 |
| :-- | :-- | :-- | :-- |
| WSL本体 | `wsl --version` | WSL 2.6.3.0 / カーネル 6.6.87.2-1 | 「WSL バージョン」と「カーネル バージョン」を確認 |
| WSL設定 | `wsl --status` | 既定のバージョン: 2 | WSL2で動いていればよい |
| ディストリ状態 | `wsl -l -v` | Ubuntu Running VERSION 2 | `VERSION 2`がWSL2。`Running`が起動中 |
| Windows | `[System.Environment]::OSVersion.VersionString` | 10.0.26300 | ビルド番号。更新状況は、設定の「Windows Update」で確認 |
| アプリ更新待ち | `winget upgrade` | 15件が更新可能 | 「バージョン」が現在、「利用可能」が最新 |
| Tailscale | `tailscale version` | 1.104.5 | 社内ビューアへのVPN経路。`winget upgrade`の一覧にも出る |

### 2-2. 更新コマンドと見方

| 対象 | 更新コマンド | 成功の見方 | 状況 |
| :-- | :-- | :-- | :-- |
| WSL本体とカーネル | `wsl --update` | `wsl --version`の版が上がる | 【未実行】(今回の最新は3.0.5。WSLが停止する) |
| WSLの停止 | `wsl --shutdown` | `wsl -l -v`が`Stopped`。次にWSLを開けば自動で再起動 | 【未実行】 |
| Windowsアプリ(個別) | `winget upgrade --id <ID>` | 一覧の「利用可能」が消える | 【未実行】 |
| Windowsアプリ(全部) | `winget upgrade --all` | 同上。**一括は意図しないアプリも上がるため、個別をおすすめ** | 【未実行】 |
| Windows本体 | 設定 > Windows Update | 「最新の状態です」 | 【未実行】 |

`winget upgrade`では、WSL本体(Microsoft.WSL)も更新対象として表示される。管理者権限が要る場合は、Windows側の管理者操作として、運用者が実施する。

## 3. 更新に伴う再起動・停止の要否

| 更新するもの | 再起動の要否 | 何が止まるか | 補足 |
| :-- | :-- | :-- | :-- |
| apt(通常パッケージ) | 通常は不要 | なし | `reboot-required`が出た場合は再起動を推奨(今回はdbus) |
| apt(`glibc`・`dbus`など中核) | **WSLの再起動を推奨** | WSL内の全サービスと、AIアシスタント | 使用中のプロセスは、旧ライブラリのまま動く。`wsl --shutdown`のあとWSLを開き直せば、systemdのサービスは自動起動する |
| Claude Code | 不要 | なし | 動作中のセッションは旧版のまま。新規セッションから新版 |
| Hermes(`hermes update`) | ゲートウェイの再起動を伴う(自動) | 実行中のエージェント・応答中の会話が中断 | 長い処理の最中は避ける |
| Node.js | 不要(新版は次回起動から) | なし | すぐ全部を新版にしたい場合は、関連サービスを再起動する |
| ccproxy-api | サービスの再起動が必要 | ccproxy経由の経路が一時停止 | 異常時に自動で別経路へ戻す安全装置あり |
| WSL本体(`wsl --update`) | **WSLの完全停止が必要** | WSL内の全て(AIアシスタント・Discord接続・cron) | WSLを開けば再開。Windows自体の再起動は通常不要 |
| WSLカーネル | WSL本体の更新に含まれる | 同上 | `uname -r`は、WSLの再起動後に反映される |
| Windowsアプリ(Tailscale等) | アプリにより異なる | Tailscaleは更新中に一時切断 | 切断中は、社内ビューア(Tailscale経由)に外から入れない |
| Windows Update | 再起動を求められる場合あり | Windows上の全て(WSLも停止) | cronの実行時刻(夜間・早朝)を避けて実施 |

### 実施の推奨順序

```mermaid
flowchart TD
  A["1. WSL内: apt upgrade・Hermes更新・Node更新"] --> B["2. 動作確認 - 1-3の簡易確認"]
  B --> C["3. Windows側: wsl --update"]
  C --> D["4. wsl --shutdown"]
  D --> E["5. WSLを開き直す - サービス自動起動"]
  E --> F["6. 再度、簡易確認と失敗cronの再実行"]
```

停止を伴う作業(WSL更新・再起動)は、まとめて1回で済ませる。cronの実行時刻と重ならないようにする(重なると、その回の実行が失敗する)。

## 4. つまずきやすい点(今回の実測)

- **Claudeログインの失効:** 「更新用の鍵」(リフレッシュトークン)が期限切れになると、自動更新ができず、Claudeを使う定期ジョブが一斉に`HTTP 401`で失敗する。復旧は、WSLでの再ログイン(`/login`)。ログのキーワードは`invalid_grant`と`Refresh token expired`。
- **`hermes update --check`の時間切れ:** 通信状況で`git ls-remote`が60秒で止まることがある。その場合は1-1の`git fetch --tags`で代替する。
- **Pythonの「古い」表示:** Hermes用の仮想環境とOS側のpipは、別々の持ち主(Hermes・Ubuntu)が管理する。「古い=更新すべき」ではない。
- **Node.js差し替えの「Text file busy」:** `--remove-destination`で回避する。

## 5. 参考リンク(公式)

- WSLのコマンド: https://learn.microsoft.com/ja-jp/windows/wsl/basic-commands
- WSLのリリース: https://github.com/microsoft/WSL/releases
- Ubuntuのパッケージ管理: https://documentation.ubuntu.com/server/how-to/software/package-management/
- Node.js 配布: https://nodejs.org/dist/
- winget upgrade: https://learn.microsoft.com/ja-jp/windows/package-manager/winget/upgrade

## 更新履歴

- 2026-12-10 初版。実機(Ubuntu 24.04・WSL 2.6.3.0)で確認した値と手順にもとづく。

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
