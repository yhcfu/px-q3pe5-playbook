# 06 ｜ 録画を止めずに原因を絞る

[作業順](../README.md) ・ [試験表](05-check.md) ・ [所有者の手元メモ](../templates/owner.md)

**最初に、録画中か、次の予約は何時かを確認する。** 視聴側だけの障害で録画を止めない。再起動の前に発生時刻、端末、局の別名、ライブか録画か、直前の変更、最後に動いた時刻を残す。直したい層を一つ選び、変更後は同じ条件で再現を試す。

## まず 3 か所で比べる

| 録画 PC | 所有者のスマホ | 支援端末 | 最初に調べる場所 |
|---|---|---|---|
| EDCB 単体でも失敗 | 問わない | 問わない | 配線、給電、ドライバー、正規の受信条件、EPG、録画先 |
| EDCB 成功、KonomiTV 失敗 | 失敗 | 失敗 | 制御用パイプ、SrvPipe、GPU、サービスログ |
| KonomiTV 成功 | 失敗 | 失敗 | HTTPS 名、PC の Tailscale、受信規則、上り |
| 成功 | 成功 | 失敗 | 共有の受諾者、双方のポリシー、送信元と宛先 IP、鍵期限 |
| 成功 | 失敗 | 成功 | 本人の VPN・ブラウザー・通信量制限・端末更新 |

## 録画 PC で読む

Windows PowerShell で実行。管理者権限なしで読めない項目は本人が確認する。ログは PC 内で読む。外に渡す場合はエラーの種類と時刻だけに絞る。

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

例のパスは実際の設置先に置き換える。イベントがない場合は指定時間に該当記録がないという意味。EDCB は **録画済み一覧**、該当 TS に対応する `.err` と `.program.txt` があれば併せて見る。Drop は欠落の手掛かり、Scramble はスクランブルされたパケットの数。対象サービス以外も含む集計は区別する。

## 症状別の手順

| 症状 | 試す順番 | 戻って確認 |
|---|---|---|
| デバイスが見えない、警告あり | [PLEX FAQ](https://plex-net.co.jp/tuner-faq/) → 電源断 → PCIe の装着とスロット有効状態、内蔵ブリッジの認識 → ハードウェア ID と INF → 以前の版。無関係な USB を消さない | A1 |
| 全局が 0、地デジだけ 0 | 既存 TV の同じ線で確認 → 分配を外した直結 → 地上入力・T → 方式 → スキャン。別機種のチャンネル定義を混ぜない | A0、A2 |
| TV を切ると衛星だけ落ちる | 管理設備か個別アンテナか確認 → 電源供給元と通電端子 → 分波器の BS/CS 出力・S → 対象局の契約。共聴設備へ勝手に給電しない | A2 |
| 局はあるが映像が出ない | 同じ局の受信条件、正規の視聴可否、対応機器と映像・音声の状態を確認。利用できない入力はエンコーダー変更だけでは直らない | R1 |
| 別局を開いた瞬間だけ Drop | 単独と追加選局で増分を比較 → [px4_drv の v0.7.2 修正](https://github.com/tsukumijima/px4_drv/blob/v0.7.2/README.md) と実配布版を確認 → アイドル後も再試験 | C1 |
| 継続的な Drop | 直結と分配、単独と同時を比較 → USB 競合、受信の強弱、ディスク応答、電源、温度。信号の表示値は異なるドライバー間で単純比較しない | R1、C1 |
| 番組表が空・時刻が違う | Windows の日本時刻 → スキャン結果 → EPG 取得対象・使用チューナー・取得の抑制条件 → 手動取得 → EpgTimer に先に表示されるか確認 | R2、K1 |
| 自動予約が 0 件・多すぎる | EPG 再読み込み → 手動検索と一致するか → 局、タイトル限定、除外語、日付、同名録画済み、無効化、優先順位。条件と生成済み予約を別々に確認 | R3 |
| 画面を閉じると録れない | EpgTimer Service の登録・自動開始 → 実行主体と録画先・設定への権限 → ドライブ文字・空き → スリープと再起動履歴 | B1 |
| チューナー不足 | 同じ時間帯の予約とマージン、EPG、別の視聴アプリ、T/S の割当を見る。録画優先でライブが終了することがある | C1 |
| 番組表は出るがライブだけ失敗 | 視聴 BonDriver → SrvPipe 表示 → 空き → 通常再生できる入力 → GPU ドライバー。FFmpeg の低画質で比較 | K1 |
| TS はあるが一覧に出ない | 録画完了と実尺 60 秒以上 → 録画参照先、除外パス、実行ユーザー → `AnalysisFailed` → TS の番組情報。原本を消さない | R1、K1 |
| 特定の録画だけ先頭が再生できない | 原本を保存し、別の許可されたプレーヤーと途中シークで比較。[冒頭の再生に関する報告](https://github.com/tsukumijima/KonomiTV/pull/327) と照合。未採用の修正を本番へ直接入れない | K1 |
| 起動直後に 502 | EDCB 起動 → 数分遅れる KonomiTV の状態 → ログ → 実ポートの順で確認。更新失敗と遅延起動を区別 | K1、B1 |
| TLS・DNS エラー | HTTPS のホスト名、実ポート、時計、名前解決、Akebi の外向き接続を確認。DNS のプライベート IP 応答制限も確認し、全体の保護は解除しない | N1 |
| 携帯回線で途切れる | 録画 PC を有線化 → 上り確認 → 低遅延 OFF → 画質を下げる → 直結か中継かを確認。再生と録画で症状を分ける | N1 |
| 支援者だけ突然入れない | 別端末への機種変更、再認証、共有の失効、受け手に見える IPv4、Windows の送信元制限、更新後の規則を確認 | N3 |

### EDCB の制御だけを切り分ける

`tcp://edcb-namedpipe/` が失敗したら同じ Windows 上か、EpgTimerSrv が稼働中か、実行主体と権限を確認する。サービスの起動に失敗していれば先に直す。**SrvPipe はライブ用**で、制御用パイプの代わりにはならない。

既存利用者がいない同居環境で TCP 制御を比較する場合は、外部から 4510 が通らないことを先に確認する。EpgTimerSrv の **ネットワーク接続を許可する（EpgTimerNW 用）** を有効にし、IPv4 用に同設定の IPv6 をオフ、アクセス制御は `+127.0.0.1/32` のみにする。実際のポートが 4510 なら `tcp://127.0.0.1:4510/` で接続を確認する。OS 全体の IPv6 を切らない。採用しなければ元に戻して再試験する。[公式の接続方法](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/Readme.md#バックエンドの設定)

### Tailscale の経路だけを切り分ける

許可された端末から `tailscale ping 100.74.78.2` と `tailscale status` を確認する。例の IP は実機に置き換える。`direct` は直接接続、`relay` や DERP は中継。中継でも再生できる場合がある。ping が通っても HTTPS が許可されたとは限らない。Windows なら `Resolve-DnsName 100-74-78-2.local.konomi.tv` と `Test-NetConnection 100.74.78.2 -Port 7000` を分けて試す。[CLI](https://tailscale.com/docs/reference/tailscale-cli)・[接続の種類](https://tailscale.com/docs/reference/connection-types)

## 更新前に退避する

1. 最終正常版、現在の予約・自動予約の件数、次の予約、録画先、Windows の受信規則、Tailscale の許可範囲を控える。新しい予約を入れない時間を決める。
2. 録画・番組表取得・再生がないことを確認する。所有者と停止時間を合わせる。KonomiTV、EpgTimer 画面、EpgTimer Service の順で止める。起動中のデータベースを単体でコピーしない。
3. 所有者が管理する別媒体に、EDCB の本体・ini・BonDriver・実際の設定フォルダー全体、KonomiTV の `config.yaml` と `server\data` 全体、使用版の配布物を退避する。録画 TS の保全は別に扱う。個人情報、アカウントやログを含むので Git に置かない。
4. 別の場所へ読み戻してファイル数とハッシュを比較する。例は `Get-FileHash -Algorithm SHA256 -LiteralPath 'C:\DTV\KonomiTV\config.yaml'`。コピー側でも同じ操作をする。バックアップの保存先と実施日だけ台帳に残す。
5. 変更は一度に一つ。EDCB、KonomiTV の順に戻し、サービスの実行パスと権限、受信規則、予約一覧、R2・K1・N1・N2・N3・B1 を確認する。[KonomiTV 更新時の注意](https://github.com/tsukumijima/KonomiTV/releases/tag/v0.14.1) も対象版ごとに読む。

## 戻すときの順番

- 共有に問題があれば [支援端末を失効](04-remote.md) させる。宅内の録画は動かしたままにする。広い許可へ戻して復旧扱いにしない。
- アプリに問題があれば更新後の新しい予約と設定も保全する。停止可能な時間に対象だけ止め、正常版と同時点の設定・データを組で復旧する。差分の予約を本人と照合する。データ形式が変わった場合は古い実行ファイルを新しいデータに直結しない。
- ドライバー交換後の問題なら、対象デバイスに限って以前の版に戻す。BonDriver の対応も戻す。今回追加した証明書を外す場合は、他の利用がないことと指紋を確認し、本人と合意してから配布元の解除手順に従う。既存証明書は消さない。
- 予定時刻までに戻らなければ試行を止める。元の TV 配線を復旧し、次に録れない可能性がある予約を本人に伝える。最後の正常状態と再開する試験 ID を残す。

## 平常時

- 毎週、予約の重複と失敗、EPG の先の日付、録画ディスクの健康状態と残日数を確認する。残日数は「空きから確保したい余裕を引いた値 ÷ 直近の 1 日平均使用量」。実績がなければ未算出とする。
- 更新や端末交換の前後に、タイマー、ドライバー、ファイアウォール、支援端末、鍵の期限を点検する。新しい端末を通すときは古い許可を残さない。
- 空きが足りない場合は所有者が残す録画を選ぶ。診断中に TS、予約、設定を一括削除しない。
