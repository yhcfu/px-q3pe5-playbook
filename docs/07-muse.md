# 07 ｜ Muse からキーワード録画を頼む案

**初日は手動。** Muse が検索語、除外語、局、期間を整理し、友人が [EpgTimer の検索結果](03-install.md) を見て登録する。以下は未実装。

> 来週の地デジで「架空ユニット」が出る番組を探して。再放送は除いて。

「来週」なら日本時間の開始日・終了日と候補の局、日時、既存予約を示す。本人が選んだ回だけ予約する。「これから毎回」と指定したときだけ自動予約を提案する。

## 2 人の依頼を扱う

1. 友人と支援者の Muse を別々に認証する。支援者は提案のみ。視聴用の接続情報は渡さない。
2. 録画 PC 側から依頼を取りに行く。所有者が許可した依頼だけを 1 件ずつ処理する。外部に管理ポートを開けない。
3. 検索語、局、期間が欠けていれば登録しない。最新の番組表と空き容量を読み、競合や放送時刻の変更があれば候補を出し直す。
4. 依頼 ID で再送を判別する。同じ局・開始日時・イベント ID の予約があれば使う。別人の依頼内容は見せず、片方の取消しで他人の予約を消さない。
5. 本人の録画プリセットだけを使う。依頼で保存先、実行バッチ、電源操作は変えられないようにする。

## KonomiTV β v0.14.1 の API

導入版の OpenAPI と実際の応答を照合してから書き込みを試す。

| 必要な操作 | 公式実装から確認した範囲 |
|---|---|
| 候補を探す | [番組検索](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/server/app/routers/ProgramsRouter.py#L249-L266) の `POST /api/programs/search` に検索条件を直接送る。期間限定は返った日時でも絞る |
| 継続条件を確認・追加する | [条件一覧と登録](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/server/app/routers/ReservationConditionsRouter.py#L508-L575) は `GET /api/recording/conditions` と同じパスへの POST。本文は `program_search_condition` と `record_settings`。201 の後に再取得する |
| 個別予約を確認・追加する | [予約一覧と登録](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/server/app/routers/ReservationsRouter.py#L966-L1040) は `GET /api/recording/reservations` と同じパスへの POST。追加後は一覧で実在・有効状態を確認する |
| 誤爆を防ぐ | [検索・録画の型](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/server/app/schemas.py#L493-L627) では検索語は初期値が空、局の範囲を省くと全局。同一タイトルの照合は既定で無効。シリーズ物で同一タイトルを一律に除くと取りこぼす |

登録成功時も新しい ID は返らない。条件のメモに照合用 ID を入れ、一覧の追加分を再取得する。一致が 1 件なら登録済み。タイムアウトや 0 件・複数件なら「結果不明」で止めて再送しない。

## 通知と停止

[EDCB の通知契機](https://github.com/tkntrec/EDCB/blob/my-build/Document/Readme_Mod.txt) を使い、予約、録画開始、成功・失敗を分ける。終了時は録画結果を読む。[MuseKnock](https://github.com/Code-Hex/MuseKnock) は結果通知の候補。依頼者ごとに通知先を分け、依頼 ID と状態だけ送る。

試験には架空の番組表を使う。2 人が同時に依頼しても予約は 1 件。権限取消し後の登録と通信断後の自動再送は 0 件。Muse を止めても EDCB の既存予約で録れることを確かめる。
