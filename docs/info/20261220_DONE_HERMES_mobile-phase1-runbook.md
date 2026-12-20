作成日: 2026-12-20 / STATUS: DONE / TOPIC: HERMES

# フェーズ1 作業手順書:Hermes モバイル版の導入(スマホから操作する)

- **記録日:** 2026-12-18
- **種別:** GUIDE(作業手順書)
- **状態:** DONE(2026-12-20 に実施し、実機で分かった内容に更新済み。結果は `067_DONE_SETUP_mobile-phase1-result.md`)
- **所要時間の目安:** 60〜90分(ブロック単位で、いつでも中断できます)
- **前提の計画:** `065_INFO_PLAN_agent-platform-renewal-research.md`
- **参照(公式):** https://hermesagent.com/docs/user-guide/mobile

## 実機で分かったこと(2026-12-20 の更新)
- **`:8443`(ポート付き)の URL は、アプリで使えました。** ブロック5の代替案は不要でした。
- **ゲートウェイの再起動は、Prime(エージェント自身)のコマンドからは実行できません**(自分自身を止めるため、安全装置が拒否します)。ブロック2とブロック4の再起動は、**鈴木さんが PowerShell で実行**します: `wsl -e bash -lc "hermes gateway restart --yes"`
- **`config.yaml` を直接編集すると、版管理スクリプトが自動でロールバックします。** 設定の追記は、変更後の内容を一時ファイルに作り、`versioned_edit.sh edit config <一時ファイル>` で登録します(1回目に「ドリフト」でロールバックされた場合は、同じコマンドをもう1回実行すると登録されます)。
- **Nous の承認画面では、「Hermes Cloud マシンの作成・起動」のチェックを外して**から接続します(自分のサーバーにつなぐだけなら不要な権限です)。
- **承認の通知は、未検証です。** 鈴木さんが直接頼んだ操作は、スマート承認で、承認なしに実行されます(ファイル作成、`chmod -R 777` で確認)。

## 0. このガイドの読み方
- **ブロック(1〜7)ごとに区切ってあります。** 各ブロックの終わりに、**✅ チェックポイント**があります。すべてに合格してから、次へ進みます。
- 1つでも不合格なら、**そこで止まり**、そのブロックの「戻し方」を実行します(最後の「6. 切り戻し」にも、まとめてあります)。
- 操作する人は、次のように示します。
  - 🧑 **鈴木さん**: スマホ、ブラウザ、Windows の操作です。
  - 🔱 **Prime**: 「ブロックNをお願い」と言えば、代行します(WSL のコマンド)。
- コマンドは、**コピーして貼るだけ**です。`<...>` の部分だけ、自分の値に置き換えます。
- 🚨 ゲートウェイを再起動すると、Prime との会話が、数十秒、止まります(再起動後に、自動で復帰します)。

## 1. 作業の全体像

```mermaid
flowchart LR
    B0["ブロック0<br/>準備"] --> B1["ブロック1<br/>バックアップ(必須)"]
    B1 --> B2["ブロック2<br/>Webapp を有効化"]
    B2 --> B3["ブロック3<br/>Tailscale で公開(自分だけ)"]
    B3 --> B4["ブロック4<br/>Nous ログインと登録"]
    B4 --> B5["ブロック5<br/>スマホで接続"]
    B5 --> B6["ブロック6<br/>プッシュ通知"]
    B6 --> B7["ブロック7<br/>承認の試験と最終確認"]
```

## 2. 守ること(安全のルール)
- **Tailscale Serve を使い、Funnel は使いません。** Serve は、自分の Tailscale につないだ端末だけが入れます。Funnel は、世界中に公開されるので、**絶対に使いません**。
- **ルーターのポート開放は、しません。**
- Webapp は、`127.0.0.1`(この PC の中だけ)で待ち受けさせます。
- いまの Discord、cron、社内ドキュメントビューアは、触りません(追加のみです)。Discord は、**モバイルが失敗した時の、予備の経路**として、そのまま残ります。

## 3. 手順

### ブロック0:準備(約10分)
🧑 次の4つを確認します。
1. スマホの **Tailscale アプリが「接続中」**であること(すでに、このネットワークに参加しています)。
2. **Nous Portal のアカウント**に、メールアドレスとパスワードで、ログインできること(Hermes のモバイルアプリのサインインに使います)。
3. スマホのストア(Google Play)で、**開発元が Nous Research** の「Hermes Agent」であること(偽物に注意します。インストールは、ブロック5で行います)。
4. 作業中に、**Windows の PowerShell**(Tailscale 用)と、**WSL のターミナル**(Hermes 用)を、1つずつ開いておきます。

✅ **CP0:** 上の4つが、すべて「はい」。

### ブロック1:バックアップ(必須。約5分)
🔱 Prime に「ブロック1をお願い」と言うか、WSL のターミナルで、次を実行します。

```bash
# 1) 全体のバックアップ(設定、スキル、セッション、データ)
mkdir -p ~/backups/mobile-phase1
hermes backup -o ~/backups/mobile-phase1/full-$(date +%Y%m%d-%H%M).zip

# 2) 設定ファイルのコピー(すぐ戻せるように)
cp ~/.hermes/config.yaml ~/backups/mobile-phase1/config.yaml.bak
cp ~/.hermes/.env ~/backups/mobile-phase1/env.bak && chmod 600 ~/backups/mobile-phase1/env.bak

# 3) 設定の版管理の状態を確認(全部 OK ならよい)
~/.hermes/scripts/versioned_edit.sh status
```

🧑 Windows の PowerShell で、**いまの Tailscale Serve の設定を、控えます**。

```powershell
tailscale serve status
```
- 画面の表示を、メモ帳に、貼り付けておきます(例:`/ proxy http://localhost:18790`)。これが、元の状態です。

✅ **CP1:**
- `~/backups/mobile-phase1/` に、`full-....zip`、`config.yaml.bak`、`env.bak` がある(`ls -la ~/backups/mobile-phase1/` で確認)。
- `versioned_edit.sh status` が、すべて「OK」。
- Tailscale Serve の元の設定を、メモした。

### ブロック2:Webapp を有効化(約10分)
🔱 Prime か、WSL で:

```bash
hermes webapp --host 127.0.0.1 --port 9120 --no-open
```
- 設定(`webapp.enabled: true`)を保存し、画面をビルドします(数分かかることがあります)。**ゲートウェイの再起動は、「失敗」と表示されます**(Prime のセッションが止まるため)。ビルドと設定の保存は成功しています。
- **続けて、🧑 鈴木さんが PowerShell で再起動します:** `wsl -e bash -lc "hermes gateway restart --yes"`(数十秒、Prime が応答しません)。
- 再起動後、**設定の追記が、版管理で取り消されている場合**があります。`grep -A4 '^webapp:' ~/.hermes/config.yaml` で確認し、消えていたら、`webapp:` の5行(enabled、host、port)を、一時ファイル経由で、`versioned_edit.sh edit config` により、登録します。
- 「一度きりのサインイン用リンク」が表示されても、いまは、使いません。

✅ **CP2(すべて確認):**
```bash
hermes webapp --status            # 「Serving at http://127.0.0.1:9120」と出る
hermes gateway status             # active (running)
ss -ltn | grep 9120               # 127.0.0.1:9120 だけ(0.0.0.0 ではない)
hermes plugins list | grep mobile # hermes-mobile-app-connector が enabled
```
- **Discord で、Prime に話しかけて、返信が来る**こと。

**❌ 不合格なら:** 「6. 切り戻し」の【レベル1】を実行します。

### ブロック3:Tailscale で、自分だけに公開(約5分)
🧑 Windows の PowerShell で:

```powershell
tailscale serve --bg --https=8443 http://127.0.0.1:9120
tailscale serve status
```
- いまの `/`(社内ドキュメントビューア)は、**そのまま残り**、Webapp は、**8443 番**で、増えます。
- 表示された `https://<hostname>.<tailnet>.ts.net:8443` を、メモします。

✅ **CP3:**
- `tailscale serve status` に、**2行**ある(`:443` と `:8443`)。
- PC のブラウザで、`https://<hostname>.<tailnet>.ts.net/`(元のビューア)が、**いつもどおり開く**。
- PC のブラウザで、`https://<hostname>.<tailnet>.ts.net:8443/` を開くと、**Hermes のサインイン画面**が出る。
- スマホ(Tailscale 接続中)のブラウザでも、同じ 8443 の URL が開く。

**注意:** この時点で、`:8443` に `curl` でアクセスすると、**HTTP 400**(Invalid Host header)が返ります。これは、Webapp が、未登録のホスト名を拒否する、**正常な防御**です。ブロック4で公開 URL を登録すると、**302**(サインイン画面への転送)に変わります。

**❌ 不合格なら:** 【レベル1】を実行します。

### ブロック4:Nous ログインと登録(約10分)
🔱 Prime か WSL で(🧑 ブラウザでのログインは、鈴木さん):

```bash
hermes auth add nous --no-browser             # 表示された URL をブラウザ(スマホ可)で開き、コードを確認して承認
hermes webapp register --public-url https://<hostname>.<tailnet>.ts.net:8443
```
- 承認画面では、**「Hermes Cloud マシンを開いて、作成し、起動します」のチェックを外し**、「<アカウント> として接続」を押します(残高 $0 の警告は、無視して構いません。資金の追加や購入は、不要です)。
- 前後で、`config.yaml` の model 設定が変わっていないことを、差分で確認します。
- `register` の後、`config.yaml` に `webapp.public_url` が追加されます。**版管理スクリプト経由で登録**します(上の「実機で分かったこと」を参照)。
- 🧑 **鈴木さんが、PowerShell で再起動**します: `wsl -e bash -lc "hermes gateway restart --yes"`

✅ **CP4:**
- `hermes webapp --status` が、「Serving at ...」を表示し、`:8443` が **302** を返す(400 ではない)。
- `hermes auth list` に、`nous` が増えている(Anthropic などの既存の認証は、消えていない)。
- Discord で、Prime が、返信する。

### ブロック5:スマホで接続(約10分)
🧑 スマホで:
1. Tailscale が「接続中」であることを、再確認します。
2. ストアから、**Nous Research 製の「Hermes Agent」**(Hermes Mobile)を、インストールします。
3. 開いて、**Connect to a Self-Hosted Server** をタップします。
4. **Direct** の欄に、`https://<hostname>.<tailnet>.ts.net:8443` を入力し、**Connect**。
5. ブラウザが開くので、**Nous アカウントで、サインイン**し、使うエージェントを選びます。

✅ **CP5:**
- アプリで「こんにちは」と送ると、返信が来る。
- 「私の名前は?」と聞くと、「鈴木さん」と答える(Discord と、同じ記憶を共有している証拠)。

**【ブロック5の代替】(2026-12-20 の実機では、不要でした。ポート付きの URL で、接続できました)**
ポート付きの URL を、アプリが受け付けない場合:
1. 🧑 PowerShell:
   ```powershell
   tailscale serve --https=8443 off
   tailscale serve --https=443 off
   tailscale serve --bg --https=443 http://127.0.0.1:9120
   tailscale serve --bg --https=8443 http://127.0.0.1:18790
   ```
   (Webapp を 443 番に、社内ドキュメントビューアを 8443 番に、入れ替えます)
2. 🔱 `hermes webapp register --public-url https://<hostname>.<tailnet>.ts.net` を実行し、`hermes gateway restart --detach`。
3. アプリには、**ポートなし**の URL を入力します。
4. 🧑 **ビューアの URL が変わります**(`:8443` が付く)。ブックマークの更新が必要です。同じ URL を使う他の設定(体組成アプリなど)がないか、確認します。

### ブロック6:プッシュ通知(約10分)
🧑 スマホのアプリで:
1. **Settings → Notifications → Instances** で、自分のサーバーをタップします。
2. スマホの通知を、許可します。
3. **Set up notifications** をタップします。
4. **Notify Me About** で、次をオンにします。**Approvals & Questions**(承認と質問)、**Agent Replies**(返信)。
5. **Send Test** をタップします。

✅ **CP6:**
- 状態カードが「**Paired on this device**」。
- テスト通知が、スマホに**届く**。

### ブロック7:承認の試験と最終確認(約15分)
**(7-1)承認の試験**
1. 🧑 スマホのアプリから、Prime に、次のように送ります。「`~/optimus/` に、`mobile-test.txt` を作って。中身は、`test` と書いて」(書き込みなので、承認を求められるはずです)。
2. 🧑 通知か、アプリの画面から、**承認**します(音声でなく、ボタンで)。
3. 🔱 ファイルができたことを確認し、**テストファイルを削除**します(`rm ~/optimus/mobile-test.txt`)。

✅ **CP7-1:** 承認の通知が届き、承認すると、実行され、終わった後に、テストファイルが残っていない。

**(7-2)既存機能の、デグレ確認** 🔱 Prime が確認します(「ブロック7の確認をお願い」)。
- Discord で、Prime が、返信する。
- cron が、全件(2026-12-20 時点で 33件)、有効のまま(`hermes cron list`)。
- MCP が、4/4。
- 社内ドキュメントビューアが、開く(`/api/info/tree`)。
- 体組成アプリ(`/body`)が、開く。
- `versioned_edit.sh status` で、config が「不一致」と出た場合は、Prime に「**config を、新しい版として登録して**」と頼みます(設定が、`hermes webapp` により、変わったためです。想定内です)。

✅ **CP7-2:** 上のすべてが、合格。

**(7-3)記録** 🔱 Prime に「フェーズ1の結果を、ドキュメントに記録して」と頼みます。

🎉 **完了です。** 次は、フェーズ2(音声の検証)です。

## 4. よくある困りごと(つながらない時)
- スマホの **Tailscale が「接続中」**か、確認します。
- PC が起動していて、WSL の Hermes が動いているか(`hermes gateway status`)。
- `hermes webapp --status` が「Serving」か。
- URL の**綴りと、`https://` を確認**します(ブロック5の代替を使った場合は、ポートなしです)。
- 通知が来ない: `hermes plugins list | grep mobile` で、有効か確認します。
- それでも不明な時は、Discord で、Prime に、症状を伝えます。

## 5. 作業の中断
どのブロックの、チェックポイントの後でも、止められます。次回は、**最後に合格したブロックの、次**から再開します(ブロック1のバックアップは、再開のたびに、取り直すのが安全です)。

## 6. 切り戻し・ロールバック(万が一のとき)

軽いものから、順に試します。**Discord の経路は、どの段階でも、残ります。**

### 【レベル1】モバイルの追加だけを、取り消す(Webapp と Tailscale の設定)
🧑 PowerShell:
```powershell
tailscale serve --https=8443 off
tailscale serve status        # ブロック1でメモした「元の状態」だけになっていること
```
🔱 WSL(または Prime に「レベル1の切り戻しを」):
```bash
python3 - <<'E'
import re,os
p=os.path.expanduser('~/.hermes/config.yaml'); t=open(p).read()
t=re.sub(r'(?m)^(\s*webapp:\s*\n(?:\s+.*\n)*?\s+enabled:\s*)true','\\1false',t); open(p,'w').write(t)
E
hermes gateway restart --detach
hermes webapp --status        # 「The Webapp is off」と出れば OK
```
- 入れ替え(ブロック5の代替)を行っていた場合は、元に戻します。
  ```powershell
  tailscale serve reset
  tailscale serve --bg http://127.0.0.1:18790
  tailscale serve status   # ブロック1のメモと同じ(/ → 18790)になっていること
  ```

### 【レベル2】設定ファイルを、バックアップに戻す
🔱 WSL:
```bash
cp ~/backups/mobile-phase1/config.yaml.bak ~/.hermes/config.yaml
cp ~/backups/mobile-phase1/env.bak ~/.hermes/.env && chmod 600 ~/.hermes/.env
hermes gateway restart --detach
~/.hermes/scripts/versioned_edit.sh status   # config が「OK」(v13 と一致)になること
```

### 【レベル3】全体を、フルバックアップから復元する(最終手段)
🔱 Prime に「レベル3の切り戻しを」と頼むか、WSL で:
```bash
hermes import ~/backups/mobile-phase1/full-<日時>.zip --force
hermes gateway restart --detach
```
- 復元後に、Discord の返信、cron、MCP、ビューアを確認します(ブロック7-2と同じです)。

### 【スマホ側】
- アプリの、サーバー登録を削除します。Nous アカウントの「連携済みの端末」からも、削除できます。
- 通知のペアリングを、解除する場合は、アプリの Settings → Notifications で、サーバーを削除します。

## 7. 未検証の点(作業中に確認すること)
- **8443 番(ポート付き)の URL を、アプリが受け付けるか。**(受け付けない場合は、ブロック5の代替を使います)
- 承認の通知を、**スマホから**行った時に、Discord の承認(👍)と、どう共存するか。
- Webapp の有効化が、ゲートウェイの安定性に、影響しないか(CP2 と CP7-2 で確認します)。
- `hermes backup` が、`.env` の中身を含むかは、確認していません(含む場合、zip の取り扱いに、注意が必要です。`chmod 600` と、GitHub に上げないことを、守ります)。
