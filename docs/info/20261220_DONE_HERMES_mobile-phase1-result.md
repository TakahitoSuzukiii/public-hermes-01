作成日: 2026-12-20 / STATUS: DONE / TOPIC: HERMES

# Hermes モバイル版の導入(フェーズ1)の実施結果

- **記録日:** 2026-12-20
- **種別:** SETUP(導入の実施記録)
- **状態:** DONE(承認の通知だけ、未検証)
- **概要:** スマホの公式アプリ(Hermes Mobile)から、自宅(WSL)の Hermes に、Tailscale 経由でつなぎました。返信の通知も届きます。既存の Discord、cron、社内サイトは、現行のまま動いています。
- **手順書:** `066_DONE_GUIDE_mobile-phase1-runbook.md`
- **計画:** `065_INFO_PLAN_agent-platform-renewal-research.md`
- **参照(公式):** https://hermesagent.com/docs/user-guide/mobile

## 1. 最終構成

```mermaid
flowchart LR
    S["スマホ<br/>Hermes Mobile"] -->|"Tailscale(自分専用)"| T["Tailscale Serve :8443"]
    T --> W["Webapp<br/>127.0.0.1:9120"]
    W --> H["Hermes 本体(WSL)"]
    D["Discord(予備)"] --> H
    V["社内ビューア"] -->|"Tailscale Serve :443(従来どおり)"| H
```

- Webapp は、この PC の中(127.0.0.1)だけで待ち受けます。
- Funnel(世界への公開)と、ルーターのポート開放は、使っていません。
- 設定の追加: `webapp.enabled`、`host`、`port`、`public_url`(`config.yaml`)。
- 認証の追加: Nous(接続用。既存の Anthropic と Copilot は、そのままです)。モデルの既定は、変わっていません。

## 2. 実施の流れと結果

| ブロック | 内容 | 結果 |
|---|---|---|
| 0 | 準備(スマホの Tailscale、Nous アカウント) | 合格 |
| 1 | バックアップ(全体 zip、設定、`.env`、Serve の元の設定の控え) | 合格 |
| 2 | Webapp の有効化 | 合格(再起動は、手動) |
| 3 | Tailscale Serve に `:8443` を追加 | 合格(この時点で HTTP 400) |
| 4 | Nous の認証、公開 URL の登録、再起動 | 合格(400 が 302 に変化) |
| 5 | スマホで接続、チャットの試験 | 合格 |
| 6 | プッシュ通知(ペアリング、テスト通知) | 合格 |
| 7-2 | 既存機能の確認 | 合格 |
| 7-1 | 承認の通知の試験 | **未検証** |

## 3. 実機で分かったこと(手順書への反映済み)
1. **ポート付きの URL(`:8443`)は、アプリで使えました。** 公式の文書は「ポートなし」ですが、アプリの画面は、ポート付きの例を示しています。
2. **ゲートウェイの再起動は、Hermes 自身のコマンドからは実行できません。** 自分自身を止めるため、安全装置が拒否します。PowerShell から、`wsl -e bash -lc "hermes gateway restart --yes"` を実行しました。
3. **`:8443` に最初にアクセスすると、HTTP 400(Invalid Host header)になります。** Webapp が、未登録のホスト名を拒否する、正常な防御です(DNS リバインディング対策)。`hermes webapp register --public-url <URL>` で、公開 URL を登録すると、302(サインイン画面への転送)に変わります。
4. **設定の版管理スクリプトが、`config.yaml` の直接編集を、自動でロールバックしました。** `webapp:` の項目が、一度消えました(稼働中の Webapp には影響なし)。対処: 変更後の内容を、一時ファイル経由で、`versioned_edit.sh edit config` に登録します。`public_url` を追加した時も、1回目はロールバックされ、2回目で登録されました。
5. **Nous の承認画面には、「Hermes Cloud マシンの作成・起動」の権限のチェックがあります。** 自分のサーバーにつなぐだけなら不要なので、外して接続しました。残高 $0 の警告は、接続を妨げません。
6. **自分のサーバーにつなぐだけなら、Nous の有料プランは不要です**(公式 FAQ)。アプリのプラン選択画面(Plus の無料体験を含む)は、Hermes Cloud 用の案内なので、何も購入しません。
7. **通知の設定:** Agent Replies と Approvals & Questions を On、Automations & Deliveries と Gateway Status を Off、Desktop Messages を「Only when I'm away」にしました。Automations は、cron が多い(33件)ため、通知が増えすぎないようにしています。

## 4. 既存機能への影響(確認結果)
- 一時的な影響: ゲートウェイの再起動が 2 回あり、そのたびに、数十秒、Prime が応答しませんでした(cron の実行時刻を避けて実施)。
- 恒久的な変化: `config.yaml` に `webapp` の 4 項目を追加。Nous の認証を追加。Tailscale Serve に `:8443` を追加。
- 変化なし(確認済み): cron 33 件がすべて有効、MCP 4 件、社内ビューア(200)、体組成アプリ(200)、Discord の応答、設定の版管理(v15 で一致)。

## 5. 未検証と、残っている事項
- **承認の通知は、未検証です。** この環境では、鈴木さんが直接頼んだ操作は、スマート承認で、承認なしに実行されました(ファイルの作成、`chmod -R 777` で確認。ログ上も、承認カードは Discord の 1 件のみ)。承認が出るのは、cron や自走中のタスクなど、鈴木さんの指示がない場面と考えられますが、実際の動作は、未確認です。実運用で初めて承認が出た時に、確認します。
- 音声入力は、アプリにマイクのボタンがあります。フェーズ2(音声の検証)で、実際に試します。
- バックアップの zip には、認証情報(`.env`)が含まれます。権限は本人のみで、GitHub には上げません。保管期間は、別途、決めます。

## 6. 切り戻し(使わずに済みました)
- レベル1: `tailscale serve --https=8443 off`、`webapp.enabled` を false にして、ゲートウェイを再起動。
- レベル2: バックアップの `config.yaml`、`.env` を戻す。
- レベル3: `hermes import <zip> --force`。
- Nous 側: 接続の登録は、https://portal.nousresearch.com/local-dashboards から、取り消せます。`hermes auth remove nous` でも外せます。
- スマホ側: アプリの Settings → Notifications で、サーバーを削除します。

## 7. 次
- フェーズ2: 音声入力と、通知からの承認の検証。
- フェーズ3: Hermes の kanban で、並行実行を試験し、Orca の要否を判断。

## Author and Ownership / 著作権と所属について

This project was created as a personal initiative and is not connected to any organization or group.
It is published as an individual creative work.

本プロジェクトは個人の活動として作成したものであり、特定の組織や団体の業務とは関係ありません。
個人の創作物として公開しています。
