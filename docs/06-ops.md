# 06 ｜ 録画や視聴が止まったら

[作業チェックリスト](../README.md) ・ [試験表](05-check.md) ・ [本人向けの使い方](08-owner.md)

**録画中は再起動しない。** EpgTimer の録画状況と次の予約を見て、発生時刻と直前の変更を控える。変更は 1 つずつ行い、右端の ID で再試験する。

## 症状から探す

| 症状 | 試す順番 | 戻って確認 |
|---|---|---|
| 受信機が 0 件・1 件、または警告あり | [PLEX FAQ](https://plex-net.co.jp/tuner-faq/) → 電源断 → PCIe の装着とスロット有効状態、内蔵ブリッジの認識 → ハードウェア ID と INF を両方で確認。1 件なら地上 4・衛星 4 の試験に進まない | A1 |
| BonDriver を開けない | 64bit 版と [手順 4 の 9 ファイル](03-install.md) → 他のアプリの占有 → 手元で調べる間だけ対象 ini の `DisplayErrorMessage=1`。原因を記録し、無人運用前に `0` に戻す | A2 |
| 全局が 0、地デジだけ 0 | 既存 TV の同じ線で確認 → 分配を外した直結 → 地上入力・T → 方式 → スキャン。別機種のチャンネル定義を混ぜない | A0、A2 |
| TV を切ると衛星だけ落ちる | 管理設備か個別アンテナか確認 → 電源供給元と通電端子 → 分波器の BS/CS 出力・S → 対象局の契約。共聴設備へ勝手に給電しない | A2 |
| 局はあるが映像が出ない | 同じ局の受信条件、正規の視聴可否、対応機器と映像・音声の状態を確認。利用できない入力はエンコーダー変更だけでは直らない | R1 |
| 別局を開いた瞬間だけ Drop | 単独と追加選局で増分を比較 → [px4_drv の v0.7.2 修正](https://github.com/tsukumijima/px4_drv/blob/v0.7.2/README.md) と実配布版を確認 → アイドル後も再試験 | C1 |
| 継続的な Drop | 直結と分配、単独と同時を比較 → USB 競合、受信の強弱、ディスク応答、電源、温度。信号の表示値は異なるドライバー間で単純比較しない | R1、C1 |
| 番組表が空・時刻が違う | Windows の日本時刻 → スキャン結果 → チューナー数変更後のサービス再起動 → EPG 取得対象・使用チューナー・取得の抑制条件 → 手動取得 → EpgTimer に先に表示されるか確認 | R2、K1 |
| 自動予約が 0 件・多すぎる | EPG 再読み込み → 手動検索と一致するか → 局、タイトル限定、除外語、日付、同名録画済み、無効化、優先順位。条件と生成済み予約を別々に確認 | R3 |
| 更新後に自動予約の画面がない | KonomiTV の版と ZIP の対象版 → 別のプライベートウィンドウで表示 → ブラウザの更新通知を適用 → 下の「画面を更新する」を確認 | K1、R3 |
| 登録結果が不明 | 別端末から登録せず、[再確認の手順](07-muse.md) で条件と予約を照合 | R3 |
| 画面を閉じると録れない | [手順 7](03-install.md) のサービス名と起動状態 → 実行主体と録画先・設定への権限 → ドライブ文字・空き → スリープと再起動履歴 | B1 |
| チューナー不足 | 同じ時間帯の予約とマージン、EPG、別の視聴アプリ、T/S の割当を見る。録画優先でライブが終了することがある | C1 |
| 番組表は出るがライブだけ失敗 | 視聴 BonDriver → SrvPipe 表示 → 空き → 通常再生できる入力 → GPU ドライバー。FFmpeg の低画質で比較 | K1 |
| TS はあるが一覧に出ない | 録画完了と実尺 60 秒以上 → `config.yaml` の `video.recorded_folders`、除外パス、実行ユーザー → `AnalysisFailed` → TS の番組情報。原本を消さない | R1、K1 |
| 特定の録画だけ先頭が再生できない | 原本を保存し、別の許可されたプレーヤーと途中シークで比較。[冒頭の再生に関する報告](https://github.com/tsukumijima/KonomiTV/pull/327) と照合。未採用の修正を本番へ直接入れない | K1 |
| 起動直後に 502 | EDCB 起動 → 数分遅れる KonomiTV の状態 → ログ → 実ポートの順で確認。更新失敗と遅延起動を区別 | K1、B1 |
| TLS・DNS エラー | HTTPS のホスト名、実ポート、時計、名前解決、Akebi の外向き接続を確認。DNS のプライベート IP 応答制限も確認し、全体の保護は解除しない | N1 |
| 携帯回線で途切れる | 録画 PC を有線化 → 上り確認 → 低遅延 OFF → 画質を下げる → 直結か中継かを確認。再生と録画で症状を分ける | N1 |
| 支援者だけ突然入れない | 別端末への機種変更、再認証、共有の失効、受け手に見える IPv4、Windows の送信元制限、更新後の規則を確認 | N3 |

## 録画 PC の診断

EDCB の **録画済み一覧** と該当 TS の `.err` を見る。Drop はパケットの欠落、Scramble はスクランブルされたパケットの数。全サービスの集計と視聴対象の値を分けて読む。

`State` が `Stopped` の場合は `services.msc` で対象のサービスを開き、ログオン名を確認する。開始できない場合は下記のイベントの時刻と ID を照合する。ログオン失敗ならサービス用のアカウント、アクセス拒否なら該当フォルダーの権限を確認する。ログは PC 内で読み、支援者にはエラーの種類、時刻、空き容量、Drop の増分を伝える。

```powershell
Get-Date
Get-CimInstance Win32_Service | Where-Object { $_.DisplayName -match 'EpgTimer|KonomiTV|Tailscale' } |
    Select-Object Name, State, StartMode, ExitCode
Get-PnpDevice -PresentOnly | Where-Object { $_.InstanceId -like 'USB\VID_0511&PID_074A*' } |
    Select-Object Status, Class, FriendlyName
Get-Volume | Select-Object DriveLetter, HealthStatus, SizeRemaining, Size
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Service Control Manager'; StartTime=(Get-Date).AddHours(-12)} -MaxEvents 30 |
    Select-Object TimeCreated, Id, LevelDisplayName
Get-Content -LiteralPath 'C:\DTV\KonomiTV\server\logs\KonomiTV-Server.log' -Tail 80
tailscale status
tailscale netcheck
```

### EDCB の制御だけを切り分ける

`tcp://edcb-namedpipe/` が失敗したら同じ Windows 上か、EpgTimerSrv が稼働中か、実行主体と権限を確認する。サービスの起動に失敗していれば先に直す。**SrvPipe はライブ用**で、制御用パイプの代わりにはならない。

[公式の接続設定](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/Readme.md#バックエンドの設定) と `config.yaml` の `general.backend`（`EDCB`）、`general.edcb_url`（`tcp://edcb-namedpipe/`）を照合する。外部からの TCP 4510 は開けない。

### Tailscale の経路だけを切り分ける

許可された端末から `tailscale ping 100.74.78.2` と `tailscale status` を確認する。例の IP は実機に置き換える。`direct` は直接接続、`relay` や DERP は中継。中継でも再生できる場合がある。ping が通っても HTTPS が許可されたとは限らない。Windows なら `Resolve-DnsName 100-74-78-2.local.konomi.tv` と `Test-NetConnection 100.74.78.2 -Port 7000` を分けて試す。[CLI](https://tailscale.com/docs/reference/tailscale-cli)・[接続の種類](https://tailscale.com/docs/reference/connection-types)

## 初回の引き渡しと更新前に設定を退避する

1. 現在の版、予約と自動予約の件数、次の予約、保存先、受信規則、Tailscale の許可範囲を控える。退避中は新規予約を休む。
2. 録画・番組表取得・再生が終わり、本人と決めた停止時間になったら KonomiTV、EpgTimer 画面、EpgTimer Service の順に止める。
3. 本人の別媒体に EDCB 一式（ini、BonDriver、実際の設定フォルダーを含む）、KonomiTV の `config.yaml` と `server\data` 全体、使用版の配布物をコピーする。録画ファイルのバックアップは別に取る。
4. 別フォルダーに読み戻し、ファイル数とハッシュを元と比較する。例は `Get-FileHash -Algorithm SHA256 -LiteralPath 'C:\DTV\KonomiTV\config.yaml'`。退避先と日付を記す。
5. 初回は退避後すぐに EpgTimer Service、KonomiTV Service の順に開始する。本体更新時は下の手順に進む。更新後は予約と条件の件数を照合し、R2・R3・K1・K2・N1〜N3・B1 を試す。

## 画面を更新する

**同じ本体の画面だけを更新するとき**　インストール済み本体と [配布物](02-versions.md) の対象版を照合する。録画・視聴がない時間に [03 の手順 10](03-install.md) で `client\dist` だけを入れ替える。現在の画面と公式画面は別々に退避する。EpgTimer Service の停止は不要。K1・K2・R3 とスマホの表示を確認する。

**KonomiTV 本体も更新するとき**

1. 訪問前に [本家のリリース](https://github.com/tsukumijima/KonomiTV/releases) と [パッチの更新手順](https://github.com/yhcfu/konomitv-keyword-patch) を確認する。新しい版でパッチの適用・ビルド・画面試験を行い、対象版が一致する ZIP を用意する。
2. 上の退避手順 1〜4 を済ませ、配布 ZIP と公式画面の控えをインストール先の外に保存する。今の本体に対応する公式の `client\dist` を戻す。EpgTimer Service を開始し、予約を確認する。
3. 公式インストーラーの **アップデート** で `C:\DTV\KonomiTV` を指定する。v0.14.1 では操作番号 2。更新すると [公式画面に置き換わる](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/installer/Updater.py#L212-L310)。本体の版とサービスの起動を確認し、まず公式画面で K1・K2 を試す。
4. 更新後の本体に対応する画面を入れる。新しい公式画面も退避する。対応版がない場合は公式画面を使い、自動予約は EpgTimer で管理する。**別の本体向けの ZIP は使わない。**
5. 上記の更新後試験を行い、本体の版、画面の版、SHA-256 と退避先を手元の `local/site.md` に記す。

## 失敗したら戻す

- **画面だけ**　KonomiTV Service を停止し、不調な `client\dist` を退避する。今の本体と同じ版の公式 `dist` を戻してサービスを開始し、K1・K2 を試す。EDCB に登録した条件と予約は残る。

- **共有**　[支援端末の許可を解除](04-remote.md) し、録画は続ける。
- **アプリ**　更新後に追加された予約を控える。正常版と同時点の設定・データを一緒に戻し、追加予約を本人と照合する。
- **ドライバー**　対象機器と BonDriver を以前の組み合わせに戻す。証明書は今回追加したものに限り、指紋、他の利用の有無、本人の同意を確認して配布元の手順で外す。
- **作業時間切れ**　元の TV 配線に戻し、録れない可能性がある予約を本人に伝える。手元の `local/site.md` に再開する試験 ID と次の操作を残す。

## 週に 1 回

録画失敗と重複、翌日の番組表、録画先の空きを見る。残り日数は「空き GB から予備分を引いた値 ÷ 直近の 1 日平均録画 GB」。本人と決めた日数を下回ったら保存する録画を一緒に選ぶ。
