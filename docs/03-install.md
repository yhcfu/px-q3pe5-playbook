# 03 ｜ Windows 11 に録画・視聴環境を新規導入する

[作業チェックリスト](../README.md) ・ [配布物とハッシュ](02-versions.md) ・ [試験表](05-check.md) ・ [症状別の対処](06-ops.md)

**進める順番**　カードの認識 → 5 分の即時録画 → 無人での予約録画 → KonomiTV で再生 → 宅外接続。途中で失敗したら、試験 ID と実測値を手元の `local/site.md` に残す。

## 1　Windows と保存先を準備する

1. Windows Update と GeForce ドライバーの更新を済ませ、再起動する。Windows の **設定 → システム → 電源** で電源接続時のスリープを「なし」にする。画面は消してよい。
2. Windows PowerShell で下記を実行する。Windows 11 x64 で、タイムゾーンが `Tokyo Standard Time` で日時が合い、録画用のローカルドライブが NTFS・Healthy で [必要な空き](01-visit.md) を確保できることを確認する。
3. エクスプローラーで `C:\DTV`、録画先、キャプチャ先を作る。以降の例は `D:\TV\Recorded` と `D:\TV\Captures`。D ドライブがなければ、空きのある実在のドライブに両方を読み替える。`C:\DTV\KonomiTV` はインストーラーが作成する。

```powershell
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, BuildNumber, OSArchitecture
Get-Date
Get-TimeZone | Select-Object Id
Get-Volume | Where-Object DriveLetter |
    Select-Object DriveLetter, FileSystem, HealthStatus, @{Name='FreeGiB';Expression={[math]::Round($_.SizeRemaining / 1GB, 1)}}
```

## 2　PX-Q3PE5 を固定し、受信機 2 件を確認する

1. テレビで試験する局を映す。PC をシャットダウンして電源ケーブルを抜く。静電気を逃がし、[MSI PRO B550M-P の最下段 PCI_E3](https://download-2.msi.com/archive/mnu_exe/mb/PROB550M-PWIFI6E_PROB550M-P_English.pdf#page=27) と背面の固定位置を確認する。グラボの吸気、下端の配線、電源カバーに干渉する場合は無理に挿さない。
2. カードを奥まで挿してねじで固定する。地上と BS/CS は本体の刻印に合わせる。**内部 USB ケーブルは不要。** ファンと配線の間隔を見て閉じ、電源を戻す。
3. 起動後に下記を実行する。ドライバー導入前は警告が出てもよい。デバイス マネージャーでは **プロパティ → 詳細 → ハードウェア ID** で照合できる。

```powershell
Get-PnpDevice -PresentOnly |
    Where-Object InstanceId -Like 'USB\VID_0511&PID_074A\*' |
    Select-Object Status, FriendlyName, InstanceId
```

カード内の [PCIe–USB 変換回路の先に受信機が 2 個](https://github.com/tsukumijima/px4_drv/blob/v0.7.2/README.md#デバイスの構成) ある。期待値は別々の InstanceId が 2 行。0 件か 1 件なら [A1 の対処](06-ops.md) へ。識別子は PC の外へ出さない。

## 3　WinUSB を両方の受信機に適用する

[WinUSB 261207 の説明](https://github.com/tsukumijima/DTV-Builds/blob/08f8209f4ce101acc4f1cbe24c17fa45508676e1/px4_drv_winusb_Build.txt) を本人と読む。**自己署名の px4_drv CA を PC 全体で信頼する操作**がある。この発行者を信頼するかは本人が決める。Secure Boot、メモリ整合性、署名検証は有効のまま進める。

1. 照合済みの `px4_drv_winusb-261207.zip` をすべて展開する。`Driver` フォルダーで次の値を照合する。一致しなければ実行しない。

```powershell
Get-FileHash .\px4_drv_winusb.cer -Algorithm SHA256
```

照合値　`80DCD1C9D67938EBEF2457229C24E71A82B3121A682E62BF2C98459AF64C365D`

2. 本人が同意したら、管理者 PowerShell で `Driver` に移動して `wscript.exe .\cert-install.jse` を実行する。成功の表示を確認してキーを押す。続けて次のコマンドを実行する。両ストアに同じ指紋があり、カタログ署名が `Valid` であることを確認する。失敗したら先に進まない。

```powershell
$thumb = '9C082053C56DDC32746D329E4AE8F3FE0E7FEAC7'
Get-Item "Cert:\LocalMachine\Root\$thumb","Cert:\LocalMachine\TrustedPublisher\$thumb" |
    Select-Object PSParentPath, Subject, Thumbprint
Get-AuthenticodeSignature .\px4_drv_winusb.cat | Select-Object Status, SignerCertificate
```

3. デバイス マネージャーで手順 2 の対象を選び、**ドライバーの更新 → コンピューターを参照してドライバーを検索** で `PX-Q3PE5.inf` がある `Driver` を指定する。もう一方も確認する。
4. 再起動して手順 2 のコマンドを再実行する。**A1 の合格条件** は 2 行とも `OK` で `PLEX PX-Q3PE5 ISDB-T/S Receiver Device (WinUSB)`。INF の版は `21.05.01.00`。配布 ZIP の日付とは別に記録する。

## 4　EDCB と BonDriver を配置する

`EDCB-261128.zip` を展開し、`EDCB_64bit` **の中身**を `C:\DTV\EDCB` にコピーする。直下に `EpgDataCap_Bon.exe`、`EpgTimer.exe`、`EpgTimerSrv.exe`、`Setting` が並ぶ。起動時にランタイム不足と出たら [Visual C++ v14 x64](https://learn.microsoft.com/ja-jp/cpp/windows/latest-supported-vc-redist) を確認する。

WinUSB の `BonDriver_PX4_64bit` から下の 9 ファイルを `C:\DTV\EDCB\BonDriver` にコピーする。BonDriver は EDCB がチューナーを使うための部品。DriverHost は選局時に自動で起動する。

```text
BonDriver_PX4-T.dll
BonDriver_PX4-T.ini
BonDriver_PX4-T.ChSet.txt
BonDriver_PX4-S.dll
BonDriver_PX4-S.ini
BonDriver_PX4-S.ChSet.txt
DriverHost_PX4.exe
DriverHost_PX4.ini
it930x-firmware.bin
```

内蔵リーダーは [利用条件](01-visit.md) と機器の対応を確認した場合だけ使う。261207 同梱の説明では x64 の `WinSCard.dll` の配置先は `EpgDataCap_Bon.exe` と同じフォルダー。Windows のシステムファイルは変更しない。

## 5　局を探し、5 分の TS を録る

通常権限で `EpgDataCap_Bon.exe` を開く。詳しい項目名は同じ場所の `Readme_EpgDataCap_Bon.txt` にある。

1. **設定 → 基本設定 → 録画保存フォルダ** に `D:\TV\Recorded` を入れ、**追加** を押す。リストの先頭を確認する。ここは EpgTimer と共通。「設定関係保存フォルダ」と「録画情報保存フォルダ」は変更しない。
2. **設定 → ネットワーク設定 → TCP送信 → SrvPipe → 追加**。送信先に `0.0.0.1:0-29 (SrvPipe)` が出たら保存する。これが [KonomiTV にライブ映像を渡す設定](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/Readme.md#edcb-の事前設定)。
3. BonDriver で地上用 `BonDriver_PX4-T.dll` を選び **チャンネルスキャン**。完了を待つ。衛星も使う場合は `BonDriver_PX4-S.dll` で繰り返す。アプリを開き直して希望局と保存先が残ることを確認する。結果は `Setting` の `ChSet4.txt` で終わるファイルと `ChSet5.txt` に入る。
4. テレビの電源を切って使う局を選び、受信が安定したら Drop と Scramble の値を控える。**即時録画** を押し、**停止時間** に 5 分後の時刻を入れて **Set** にチェックする。例は 14 時 20 分開始なら `14:25`。`00:05` は午前 0 時 5 分を指す。
5. 停止後、指定先の `.ts` を対応プレーヤーで開き、冒頭・中央・末尾の映像と音声を確かめる。録画中の Drop 増分が 0 なら [R1](05-check.md) の結果とファイルサイズを控える。使用する系統ごとに試す。テレビを切った状態でも録れたら A2、テレビを戻して同じ局が映れば A0 も記録し、アプリを終了する。

## 6　EpgTimer でチューナーと番組表を設定する

`EpgTimer.exe` を通常権限で開く。**EPG** は放送から取得する電子番組表。ここでは設定を保存し、初回の番組表取得は手順 8 で行う。

| 設定画面の場所 | 入力・確認する内容 |
|---|---|
| 基本設定 → 基本 | 手順 5 の録画先が 1 回だけ入っていること。録画用アプリは同じフォルダーの `EpgDataCap_Bon.exe` |
| 基本設定 → 基本 → BonDriver | スキャン済みの T、S を 1 つずつ選び、初回試験は各「チューナー数」1、「EPG取得に使用する数」1。使わない系統は 0 |
| 基本設定 → EPG取得 | 「EPG取得対象サービス」で希望局にチェック。「EPG取得時間」で毎日の時刻と曜日を指定して **追加**。一覧で有効な行を確認し、時刻を控える |
| 動作設定 → 録画動作 | 録画後は「何もしない」。「対象データのデフォルト」で「字幕を含める」を有効にする |

設定画面下部の **EpgTimerSrv の設定画面を開く → その他 → 視聴に使用する BonDriver** に使う T、S を追加して保存する。PC 内の制御には名前付きパイプを使うため、EpgTimerNW の TCP 4510 は開けない。

**T や S が出ない場合**は `Setting` のスキャン結果と BonDriver のファイル名を照合する。設定後に EpgTimer を終了し、通知領域に EpgTimerSrv が残っていれば右クリックから **Srv終了** を選ぶ。チューナー数は EpgTimerSrv の次回起動で反映される（同梱 `Readme_Mod.txt`）。

## 7　Windows のサインイン前から録画できるようにする

1. エクスプローラーの **プロパティ → セキュリティ → 編集** で、ローカルの `LOCAL SERVICE`（`S-1-5-19`）に EDCB の実行ファイルと BonDriver の「読み取りと実行」、`Setting` と録画先の「変更」を許可する。書き込みが必要な設定ファイルも対象にする。PC 全体や Everyone に権限を広げない。
2. `C:\DTV\EDCB\EpgTimerSrv_Install.bat` を右クリックし、**管理者として実行**。`2` を入力して Enter。LocalService の注意を読み、キーを押す。バッチがサービスを作成して起動する。末尾の一時停止でエラーの有無を確認する。
3. PowerShell で次のコマンドを実行する。

```powershell
Get-CimInstance Win32_Service -Filter "Name='EpgTimer Service'" |
    Select-Object Name, StartName, State, StartMode, PathName
```

**期待値**　`NT AUTHORITY\LocalService`、`Running`、`Auto`、`C:\DTV\EDCB\EpgTimerSrv.exe`。登録済みで停止している場合はバッチを再実行せず、[サービスの診断](06-ops.md) でエラーと権限を確認する。

## 8　番組表から 1 件予約し、同時録画を試す

1. 通常権限で EpgTimer を開き、**EPG取得** を実行する。完了後、番組表で希望局の今日と翌日の番組名を確認する。空なら [番組表の診断](06-ops.md) へ。
2. 開始まで余裕のある短い番組をダブルクリックし、**予約登録 → 予約** で「指定サービス」、番組追従あり、録画後「何もしない」を選ぶ。録画先は手順 5 の既定先、出力は `Write_Default.dll`。開始・終了マージンを控えて **追加**。
3. **予約一覧** に同じ局・日時が 1 件あり、**使用予定チューナー** に割り当てられたことを確認する。EpgTimer の画面だけを閉じる。放送後に開き直し、**録画済み一覧** の結果と TS の冒頭・末尾を確認する（R2）。
4. **同時録画用に増やす。** 手順 6 のチューナー数を、同時に録る本数と別局視聴に必要な分まで増やす。上限は [地上 4、BS・CS 合計 4](https://plex-net.co.jp/item/tv-tuner/px-q3pe5/)。EPG 取得用は各 1 のまま。録画・EPG 取得が終わったら `services.msc` で `EpgTimer Service` を再起動し、同時録画を試す。ライブとの併用は手順 10 の C1 で確かめる。

「指定サービス」は選んだ局の映像・音声を再エンコードせず TS に保存する。同一の電波に含まれる別サービスは除かれる。視聴時の画質設定は録画ファイルに影響しない。

## 9　KonomiTV を入れる

[宅外接続の手順 1](04-remote.md) で本人の Tailscale を準備する。作業中は信頼できる端末だけのネットワークを使う。KonomiTV の Windows サービスには、パスワードのあるローカルユーザーを使う。録画先は読み取り、キャプチャ先は書き込みが必要。

照合した `KonomiTV-Installer.exe` を管理者として実行する。番号は [v0.14.1 のインストーラー](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/installer/Installer.py) に対応する。

| 画面 | 入れる値 |
|---|---|
| 01 操作 | `1` で安定版を新規インストール。実際に入る版を確認する |
| 02 インストール先 | `C:\DTV\KonomiTV` |
| 03 バックエンド | `EDCB` |
| 04 TCP API の URL | 同じ PC なので `tcp://edcb-namedpipe/`。ここで接続試験が走る。失敗時は手順 7 のサービスを確認 |
| 05 エンコーダー | RTX 5060 で利用可能と表示された `NVEncC` を選ぶ |
| 06 録画済み番組 | R1 の TS があるフォルダーの絶対パスを入力して Enter。次の入力欄を空にしてもう一度 Enter |
| 07 キャプチャ | 作成済みの `D:\TV\Captures` を同じ方法で入力し、空の Enter で終了 |
| 08 サービス実行者 | 画面の候補が用意したユーザーと一致すれば Enter。違えばそのローカルユーザー名を入力 |
| 09 パスワード | **画面共有・記録を止めて本人が入力**。Windows Hello の PIN は使えない。記録やチャットに書かない |

## 10　録画 PC で再生してからスマホをつなぐ

1. 完了画面で `https://my.local.konomi.tv:7000/` の実ポートと Tailscale 用 URL を控える。標準は 7000。使用中のポートによって変わるため、`C:\DTV\KonomiTV\config.yaml` の `server.port` と照合する。
2. **[宅外接続の手順 2](04-remote.md) で Windows の受信規則を絞る。** `services.msc` で `KonomiTV Service` が実行中になったら、友人が録画 PC で上のローカル URL を開き、最初のアカウントを作る。最初の登録者が管理者になる。起動しない場合は [サービスとログを確認する](06-ops.md)。
3. KonomiTV でライブを開き、R1 の録画を途中から再生する。別の番組を予約し、EpgTimer 側の登録を確かめる。続いて同時録画中に別局を視聴する（[K1・K2・C1](05-check.md)）。
4. 下の手順でキーワード自動予約の画面を追加する。続いて [キーワード自動予約の確認](07-muse.md) と [スマホ接続の手順 3](04-remote.md) に進む。引き渡し前に [B2 の設定退避と B1 の無人再起動試験](05-check.md) を順に行う。

### キーワード自動予約の画面を追加する

**公式版で K1・K2・C1 が通り、録画・視聴がない時間に行う。** サーバーと EDCB はそのまま使う。録画 PC に Node.js や Git を入れる必要はない。

1. KonomiTV の表示が **0.14.1** で、[照合済みの ZIP](02-versions.md) が **v0.14.1-keyword.1** であることを確かめる。別の版なら差し替えを止め、公式画面のまま EpgTimer で自動予約を操作する。
2. ZIP をインストール先の外に展開する。`VERSION.txt` で版を確認し、`client\dist\index.html` があることを確かめる。
3. `services.msc` で **KonomiTV Service** だけを停止する。`C:\DTV\KonomiTV\client\dist` をインストール先の外に退避する。例は `C:\DTV\Backup\v0.14.1-official\dist`。退避先は毎回別にする。
4. 展開した `client\dist` をフォルダーごと `C:\DTV\KonomiTV\client` の直下にコピーする。`client\dist\index.html` と `client\dist\sw.js` を確認する。新旧ファイルを混ぜない。
5. **KonomiTV Service** を開始する。ブラウザを開き直し、更新通知を適用する。**番組検索 → 自動予約** と **録画予約 → キーワード自動予約** が表示されたら版、SHA-256、退避先を控える。表示されないときは [06 の切り戻し](06-ops.md) を使う。
