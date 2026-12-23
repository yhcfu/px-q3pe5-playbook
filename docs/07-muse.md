# 07 ｜ キーワードで毎回録る

[作業チェックリスト](../README.md) ・ [導入手順](03-install.md) ・ [試験表](05-check.md) ・ [予約が 0 件・多すぎるとき](06-ops.md)

**EDCB は番組表を読み込むたびに、条件に合う放送前の番組を予約する。** 条件は 1 件でも、放送予定に応じて予約は 0 件にも複数件にもなる。条件を登録した後は、Muse や視聴端末を起動しておく必要はない。

## スマホで毎回録る

1. [03 の手順 10](03-install.md) で追加した画面を開く。**番組検索 → 自動予約** を押す。番組名なら **番組名のみ** を選び、出演者名なら外して説明文まで探す。
2. 放送局を選ぶ。必要なら除外語を入れ、**該当番組を確認** で局、日時、番組名を見る。候補が 0 件でも登録できる。
3. **EDCB の録画プリセット** を確認する。毎週同じタイトルの番組は **録画済みの同名番組 → 通常どおり予約** のままにする。録画履歴による除外を有効にすると次の回まで無効になりうる。
4. **登録** を 1 回押す。条件 ID が表示されたら保存は完了。**録画予約 → キーワード自動予約 → 更新** で次回分を見る。**予約済み・全編録画可** はチューナーが確保できている状態。録画の成否は放送後に確かめる。
5. 同じ条件を変えるときは一覧の **編集** を使う。停止や削除をしても作成済みの予約は残る。不要な回は予約一覧で個別に確認する。

**予約未確認** のときは番組表の取得後に **更新** を押す。**競合** が出たら EpgTimer の使用予定チューナーを見る。同じ番組を手動でも予約している場合、画面だけではどの条件で作った予約かは分からない。

## 初回だけ行う動作試験（R3）

1. 番組表に次回分があり、まだ予約していない番組と放送局 1 局を選ぶ。局と日時を控える。[手順 8](03-install.md) と同じ録画設定で上の操作を試す。公式画面を使う場合は EpgTimer の **検索 → 自動予約登録** で同じ試験を行う。
2. EpgTimer で **EPG取得** を実行する。**自動予約登録** に有効な条件が 1 件、**予約一覧** に対象の回ごとに有効な予約が 1 件あることを確認する。もう一度取得し、同じ回の予約が重複しないことを確かめる。
3. 初回の放送後は **録画済み一覧** と KonomiTV の再生で結果を確かめる。試験を終えるときはテスト条件を無効にし、生成済みの予約を個別に確認する。

キーワードなしの条件や、映像・音声コンポーネントを指定した特殊な条件は EpgTimer で管理する。KonomiTV の API で書き戻せない指定がある。

## 自動登録の確認に使う KonomiTV v0.14.1 の API

| 確認するもの | 呼び出しと判定 |
|---|---|
| [放送予定](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/server/app/routers/ProgramsRouter.py#L249-L326) | `POST /api/programs/search` に検索条件を直接渡す。結果は KonomiTV が視聴対象とする局に絞られる |
| [条件の追加](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/server/app/routers/ReservationConditionsRouter.py#L539-L575) | `POST /api/recording/conditions` に `program_search_condition` と `record_settings` を渡す。成功応答は `201`。条件 ID は返らない |
| [登録済みの条件](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/server/app/routers/ReservationConditionsRouter.py#L508-L538) | `GET /api/recording/conditions` で ID・メモ・検索条件・録画設定を照合する。EDCB から一覧を取得できないときにも空配列になる |
| [生成された予約](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/server/app/routers/ReservationsRouter.py#L965-L1022) | `GET /api/recording/reservations` で対象の局・放送日時・有効状態・重複を確認する。全編を録れるときは [`recording_availability`](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/server/app/schemas.py#L455-L463) が `Full` |

[検索対象の局](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/server/app/routers/ReservationConditionsRouter.py#L299-L313) は `service_ranges` にネットワーク ID・トランスポートストリーム ID・サービス ID の組で指定する。省略時は全局が対象になる。

**タイムアウト時は再送しない。** 同じブラウザで **再確認** を押す。この操作は一覧を読み直すだけ。EDCB から取得できないと予約一覧も空になる場合がある。EpgTimer で未登録と確認できた場合だけ **未登録を確認済み** を押す。別の端末から同時に登録しない。
