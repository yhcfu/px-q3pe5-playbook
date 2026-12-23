# 03 ｜ Windows で録画と視聴を始める

[作業順](../README.md) ・ [配布物](02-versions.md) ・ [試験表](05-check.md) ・ [故障対応](06-ops.md)

## 0　作業前に録画先と次の予約を見る

録画 PC の PowerShell で実行する。**録画中は設定変更や再起動をしない。** 既設なら次の予約を確認し、変更前に [設定を退避する](06-ops.md)。

```powershell
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, BuildNumber, OSArchitecture
Get-Date
Get-Volume | Select-Object DriveLetter, FileSystem, HealthStatus, SizeRemaining
Get-CimInstance Win32_Service | Where-Object { $_.DisplayName -match 'EpgTimer|KonomiTV|Tailscale' } |
    Select-Object Name, State, StartMode, PathName
```

Windows 11 x64 で時計が日本時間と合い、録画先の空きが [予定量](01-visit.md) を上回ることを確認する。以下の `D:` は例。実際のドライブに読み替える。

## 1　カードを固定する

1. 希望局を既存 TV で映す。配線に目印を付ける。PC をシャットダウンして電源ケーブルを抜く。
2. [MSI PRO B550M-P](https://download-2.msi.com/archive/mnu_exe/mb/PROB550M-PWIFI6E_PROB550M-P_English.pdf#page=27) では最下段の **PCI_E3** を使う。グラボの吸気、下端の配線、電源カバーと干渉せず背面に固定できる位置を選ぶ。入らなければ PCI_E2 も見る。
3. PX-Q3PE5 を奥まで挿して固定する。内部 USB ケーブルは使わない。[配線表](01-visit.md) に従い、端子の刻印を見て地デジと BS/CS をつなぐ。
4. ファンに配線が触れないことを見て閉じ、起動する。**デバイス マネージャー → 対象機器 → プロパティ → 詳細 → ハードウェア ID** を開く。機器が出なければ [A1 の対処](06-ops.md) へ。

## 2　ドライバーを選ぶ

既設で 5 分の録画が成功する場合はそのまま使う。メーカーソフトで診断する場合は [PLEX の x64 版](https://plex-net.co.jp/driver-download/) と同梱の `PX-Q3PE5_INSTALL_MANUAL.pdf` に従う。メーカー版と WinUSB 版の BonDriver は混ぜない。

### WinUSB 261207 を使う場合

**証明書の追加は PC 全体に影響する。** 元のドライバー、既存の証明書、復旧用ファイルを控える。本人の合意がない場合は既存の構成を保つ。Secure Boot、メモリ整合性、署名検証、ウイルス対策は無効にしない。

1. `Driver\PX-Q3PE5.inf` の対象は `USB\VID_0511&PID_074A`。ID が異なる機器には適用しない。
2. `Driver` 内で `Get-FileHash .\px4_drv_winusb.cer -Algorithm SHA256` を実行する。照合値は `80DCD1C9D67938EBEF2457229C24E71A82B3121A682E62BF2C98459AF64C365D`。
3. [配布元の説明](https://github.com/tsukumijima/DTV-Builds/blob/08f8209f4ce101acc4f1cbe24c17fa45508676e1/px4_drv_winusb_Build.txt) と署名を本人と確認する。`cert-install.jse` は px4_drv CA を `Root` と `TrustedPublisher` に追加する。この発行者を信頼すると本人が決めた場合だけ進む。
4. メーカー版が入っている場合は [切り替え手順](https://github.com/tsukumijima/px4_drv/blob/v0.7.2/README.md) に従い、対象機器の旧ドライバーを外す。上のスクリプトを実行し、対象機器の **ドライバーの更新** で `Driver` を指定する。
5. 再起動後、警告が消えていることを確かめる。261207 の INF に記載された版は `21.05.01.00`。

## 3　EDCB で 5 分録る

[受信と保存が認められた放送](01-visit.md) を使う。BonDriver は EDCB からチューナーを使うためのファイル。

| 配置先 | 入れるもの |
|---|---|
| `C:\DTV\EDCB` | `EDCB_64bit` の中身。`EpgDataCap_Bon.exe` と `EpgTimer.exe` が直下に並ぶ |
| `C:\DTV\EDCB\BonDriver` | `BonDriver_PX4_64bit` の地上用 `BonDriver_PX4-T` と衛星用 `BonDriver_PX4-S` の DLL、ini、ChSet.txt |
| 同じ BonDriver フォルダー | `DriverHost_PX4.exe`、`DriverHost_PX4.ini`、`it930x-firmware.bin` |

新規なら空のフォルダーを使う。起動時にランタイム不足と出たら [Visual C++ v14 x64](https://learn.microsoft.com/ja-jp/cpp/windows/latest-supported-vc-redist) を確認する。

1. 録画先（例 `D:\TV\Recorded`）とキャプチャ先（例 `D:\TV\Captures`）を分ける。既存ディスクは初期化しない。
2. TVTest と PLEX TV を閉じる。`EpgDataCap_Bon.exe` で T を選び **チャンネルスキャン**。衛星も使う場合は S でも繰り返す。
3. **設定** で録画先を追加する。開き直して局一覧と保存先が残っていれば、希望局を 5 分間録画する。
4. [R1](05-check.md) のとおり TS の冒頭・途中・末尾を再生する。映像か音声が欠ける場合は [録画の診断](06-ops.md) へ。終わったら閉じる。

## 4　EpgTimer で予約する

1. **設定 → 基本設定** で録画先を入力して **追加**。**チューナー** では使う系統だけ各 1 から始める。同時録画を試しながら、地上 4、BS・CS 合計 4 を上限に増やす。
2. **EPG取得設定** で対象局とチューナーを選び、予約と重ならない時間に毎日取得する。**EPG取得** を実行し、今日と翌日の番組が並ぶことを確かめる。
3. 予約のない時間に画面を閉じる。通常起動の EpgTimerSrv が残ればトレイの **Srv終了** で閉じる。
4. 新規なら `EpgTimerSrv_Install.bat` の内容を確認し、管理者として実行する。261128 で旧 **Windowsサービス** タブは廃止済み。既設なら二重登録しない。
5. ローカル保存では `2=LocalService` を先に試す。実行ファイルに読み取り・実行、設定と録画先に書き込みを許可する。`EpgTimer Service` が自動起動かつ実行中になれば、通常権限で EpgTimer を開く。
6. AC 電源時は自動スリープなし、録画後は **何もしない** にする。画面は消してよい。チューナー数を変えたら、予約のない時間にサービスを再起動する。

### TS 保存と自動予約

- **指定サービス**、字幕あり、`Write_Default.dll` で始める。同じ放送内の別サービスまで必要な場合だけ **全サービス** を試す。録画元の TS は変換せずに残す。
- 番組追従、前後のマージン、保存先を控える。未来の番組を 1 件予約し、画面を閉じたまま [R2](05-check.md) を試す。
- **検索** で局と番組名を指定する。出演者名なら説明も検索する。候補に希望の回だけが出たら **自動予約登録**。番組表を更新し、[R3](05-check.md) で重複と取りこぼしを見る。
- 同名除外は新しい回も除く場合がある。条件を止めた後は、生成済みの予約を個別に確認する。

## 5　KonomiTV で視聴する

[EDCB の事前設定](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/Readme.md#edcb-の事前設定) では制御とライブ映像に別の接続を使う。

1. **EpgTimer → 設定 → 動作設定 → 全般 → EpgTimerSrv の設定画面を開く**。**視聴に使用する BonDriver** に使う T と S を登録する。xtne6f 版のみ **EpgTimerSrv の応答を tkntrec 版互換にする** を有効にしてサービスを再起動する。
2. **EpgDataCap_Bon → 設定 → ネットワーク設定 → TCP送信 → SrvPipe → 追加**。`0.0.0.1:0-29 (SrvPipe)` の表示を見て保存する。これがライブ映像の経路。
3. [宅外接続の手順 1](04-remote.md) で本人の Tailscale を準備する。導入中は広い受信規則が作られるため、信頼できる端末だけのネットワークで作業する。
4. `KonomiTV-Installer.exe` を管理者として実行する。新規なら未作成の `C:\DTV\KonomiTV` を指定する。

| 項目 | 入力値 |
|---|---|
| バックエンド・制御用 URL | EDCB、`tcp://edcb-namedpipe/`。同一 PC では外部の 4510 を開けない |
| エンコーダー | RTX 5060 では NVEncC。失敗したら FFmpeg と低画質で比較 |
| 録画・キャプチャ | 録画は R1 の保存先を読み取り可、キャプチャは別の保存先を書き込み可にする |
| サービス実行者 | 本人が Windows のユーザー名とパスワードを入力。Windows Hello の PIN は使えない |

完了画面の実ポートを控え、[受信規則を限定する](04-remote.md)。録画 PC で `https://my.local.konomi.tv:7000/` のポートを合わせて開く。初回登録者が管理者になるので本人が登録する。

[K1・K2](05-check.md) を試す。失敗時は [config.yaml](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/config.example.yaml) の `general.backend`、`general.edcb_url`、`video.recorded_folders`、`server.port` と入力値を照合する。
