# 07 ｜ キーワードで毎回録る

[導入手順](03-install.md) ・ [試験表](05-check.md) ・ [予約が 0 件・多すぎるとき](06-ops.md)

**EDCB は番組表を読み込むたびに、条件に合う放送前の番組を予約する。** 条件は 1 件でも、放送予定に応じて予約は 0 件にも複数件にもなる。条件を登録した後は、Muse や視聴端末を起動しておく必要はない。

## 初回だけ行う動作試験（R3）

1. EpgTimer の **検索** で、番組表に次回分がある番組名と放送局 1 局を指定する。番組名ならタイトル限定、出演者名なら説明文も検索する。予約一覧にない回を試験に使う。
2. 検索結果の局と日時を控える。テスト用の条件を **自動予約登録** に 1 件追加する。録画設定は [手順 8](03-install.md) とそろえる。毎回同じタイトルの番組は同名の録画済み番組を一律に除外しない。
3. **EPG取得** の完了後、**自動予約登録** に有効な条件が 1 件、**予約一覧** に対象の回ごとに有効な予約が 1 件あることを確認する。もう一度取得し、同じ回の予約が重複しないことを確かめる。
4. 初回の放送後は **録画済み一覧** と KonomiTV の再生で結果を確かめる。試験を終えるときはテスト条件を無効にし、生成済みの予約を個別に確認する。

## 自動登録の確認に使う KonomiTV v0.14.1 の API

| 確認するもの | 呼び出しと判定 |
|---|---|
| [放送予定](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/server/app/routers/ProgramsRouter.py#L249-L326) | `POST /api/programs/search` に検索条件を直接渡す。結果は KonomiTV が視聴対象とする局に絞られる |
| [条件の追加](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/server/app/routers/ReservationConditionsRouter.py#L539-L575) | `POST /api/recording/conditions` に `program_search_condition` と `record_settings` を渡す。成功応答は `201`。条件 ID は返らない |
| [登録済みの条件](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/server/app/routers/ReservationConditionsRouter.py#L508-L538) | `GET /api/recording/conditions` で ID・メモ・検索条件・録画設定を照合する。EDCB から一覧を取得できないときにも空配列になる |
| [生成された予約](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/server/app/routers/ReservationsRouter.py#L965-L1022) | `GET /api/recording/reservations` で対象の局・放送日時・有効状態・重複を確認する。全編を録れるときは [`recording_availability`](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/server/app/schemas.py#L455-L463) が `Full` |

[検索対象の局](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/server/app/routers/ReservationConditionsRouter.py#L299-L313) は `service_ranges` にネットワーク ID・トランスポートストリーム ID・サービス ID の組で指定する。省略時は全局が対象になる。

**タイムアウト時は再送しない。** 先に条件と予約を読み直す。応答が空のときは EpgTimer 側の番組表とサービスの状態も確認する。
