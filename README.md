# PX-Q3PE5 ｜ テレビ視聴と録画

**当日は [03　Windows と EDCB](docs/03-install.md) を開く。** Windows 11 の 1 台で EDCB が選局と TS 録画を担当する。KonomiTV にキーワード自動予約の画面を追加し、スマホから視聴・予約する。宅外では Tailscale を使う。

| 作業 | 手順 | 完了の目印 |
|---|---|---|
| 訪問前 | [利用条件と容量](docs/01-visit.md) ・ [配布物](docs/02-versions.md) | 録る局と保存先が決まり、配布物のハッシュが一致 |
| 設置 | [Windows と EDCB](docs/03-install.md) | 受信機 2 件を認識し、5 分の TS と予約番組を再生できる |
| 毎回録画 | [キーワード自動予約](docs/07-muse.md) | 次回分が有効な予約として 1 件だけ入る |
| 宅外 | [スマホと支援端末](docs/04-remote.md) | 登録端末で開け、未登録端末では開けない |
| 引き渡し | [試験表](docs/05-check.md) ・ [本人用メモ](templates/owner.md) | 再起動後、Windows にサインインせずに録れる |

[更新・切り戻しと症状別の対処](docs/06-ops.md) ・ [現地台帳と構成図](templates/site.md) ・ [キーワード自動予約の配布版](https://github.com/yhcfu/konomitv-keyword-patch/releases/tag/v0.14.1-keyword.1)

## Codex に渡す文

> 友人宅の Windows 11 に新規導入します。03 の手順 1 から進め、試験ごとに実測値と次の操作を local/site.md に記録してください。結果が違えば 06 で原因を切り分け、同じ試験をやり直してください。証明書の信頼と外部共有は影響を本人に説明し、本人が許可した範囲で進めてください。パスワードは本人が入力します。

## 持ち出し方

GitHub の各章が手順書の原本。持ち出し用の `Playbook.html` は同じ内容を 1 ページにまとめたもの。[02 の配布物](docs/02-versions.md) は別に用意する。インストールにはネット接続が必要。

台帳と本人用メモは `templates/` から `local/` にコピーして記入する。中断後は台帳の「次にやること」から再開する。端末情報、実設定、招待、録画、ログは Git に入れない。友人の PC には自分の GitHub 認証情報を残さない。
