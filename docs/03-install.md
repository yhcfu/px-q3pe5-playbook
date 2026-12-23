# 03 ｜ Windows で録画を先に通す

[作業順](../README.md) ・ [配布物](02-versions.md) ・ [症状から調べる](06-ops.md)

各節の合格条件を [台帳](../templates/site.md) に記録する。画面名は EDCB の派生版で変わる。同じ設定が見つからなければ、その版の同梱説明書と現在値を優先する。例の D ドライブやポート番号は実機に合わせる。

## 0　操作対象を確かめる

1. 友人宅の録画 PC であることを、所有者と画面上で照合する。Mac で資料を読んでいるだけなら、Windows 上で実行する工程を Mac に向けない。
2. 既存の録画、EPG 取得、次の予約、再起動待ちを確認する。録画中は設定変更、サービス停止、再起動、ドライバー交換を行わない。
3. Windows PowerShell で以下を読む。実名や端末名の入る出力は Git に貼らない。一部が失敗した場合はデバイス マネージャー、タスク マネージャー、ディスクの管理と照らす。

```powershell
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, BuildNumber, OSArchitecture
Get-CimInstance Win32_ComputerSystem | Select-Object Manufacturer, Model, SystemType, TotalPhysicalMemory
Get-CimInstance Win32_BaseBoard | Select-Object Manufacturer, Product
Get-CimInstance Win32_Processor | Select-Object Name
Get-CimInstance Win32_VideoController | Select-Object Name, DriverVersion
Get-Volume | Select-Object DriveLetter, FileSystem, HealthStatus, SizeRemaining, Size
Get-PhysicalDisk | Select-Object MediaType, HealthStatus, OperationalStatus, Size
Get-NetAdapter | Select-Object Name, Status, LinkSpeed
Get-TimeZone
w32tm /query /status
powercfg /getactivescheme
Get-CimInstance Win32_Service | Where-Object { $_.DisplayName -match 'EpgTimer|KonomiTV|Tailscale' } |
    Select-Object Name, DisplayName, State, StartMode, PathName
Get-NetTCPConnection -State Listen | Where-Object { $_.LocalPort -in 4510,7000,7010,7100,40772 } |
    Select-Object LocalAddress, LocalPort, OwningProcess
```

**次へ進む条件**　x64 のサポート中の Windows、正しい日本時刻、必要な空き、作業時間、本人による管理者操作を確認した。空きスロットは基板図と実物でも見る。既設なら [退避手順](06-ops.md) を先に済ませ、既存環境に新規インストールを重ねない。

## 1　配線と Windows の認識

1. 今のテレビで希望局を確認する。配線に目印を付ける。Windows を完全にシャットダウンし、電源ケーブルを抜く。筐体と基板の取扱説明書に従う。
2. [型番別の確認](01-visit.md) に従い、カードの印字が PX-Q3PE5 であることを確認する。ケースに合うブラケットを選び、PCIe x1 対応スロットに奥まで挿して固定する。
3. PX-Q3PE5 は PCIe から USB に変換する回路を基板に持つ。マザーボードの USB ヘッダーにはつながない。別型番や資料と異なる基板なら、作業を止めて実物の仕様を確認する。
4. [配線表](01-visit.md) に従い地上と衛星の入力をつなぐ。メーカーの `manual\PX-Q3PE5_MANUAL.pdf` のブラケット図では上が BS/CS、下が地デジ。ケースの向きによっては逆に見えるので刻印を優先する。ファンに線が触れないことを見て閉じる。通電してデバイス マネージャーで追加された機器とハードウェア ID を読む。

**次へ進む条件**　追加機器と対象 INF の対応を確認できた。見えなければドライバーより先に電源を切り、カードの挿し込み、スロット競合、内蔵ブリッジの認識を再確認する。

## 2　ドライバー経路を一つ選ぶ

| 経路 | 手順と判定 |
|---|---|
| 既設で安定 | 既存 BonDriver、ビット数、局一覧、同時録画数を記録する。短い録画が通れば交換を後回しにする |
| メーカー経路 | [PLEX 配布](https://plex-net.co.jp/driver-download/) の PX-Q3PE5 を展開。同梱の `manual\PX-Q3PE5_INSTALL_MANUAL.pdf` に従い、デバイス マネージャーの Q3PE5 からドライバーの更新、コンピューターを参照、`x64` フォルダーと進む。適合する公式ソフトで動作確認する。EDCB にはそのドライバーと組み合わせられる BonDriver が別途必要。未確認ならこの経路で EDCB 合格とはしない |
| 新規の EDCB 候補 | [WinUSB 261207 の説明](https://github.com/tsukumijima/DTV-Builds/blob/08f8209f4ce101acc4f1cbe24c17fa45508676e1/px4_drv_winusb_Build.txt) を読む。以下の信頼条件を満たしてから進む。メーカーのドライバー向け BonDriver と混ぜない |

**信頼の追加は PC 全体に影響する。** 現ドライバーの提供元、版、元の配布物、戻し方、既存の証明書を控える。所有者が配布者、署名、証明書の指紋、対象ストア、スクリプトの変更内容を確認し、信頼することに合意した場合だけ、配布説明の `cert-install.jse` と `Driver\PX-Q3PE5.inf` の順で対象に適用する。判断がつかなければメーカー経路を維持する。Secure Boot、メモリ整合性、署名検証、ウイルス対策を無効にして通さない。

261207 で照合する項目は次のとおり。別版には流用しない。

- [WinUSB 側の手順](https://github.com/tsukumijima/px4_drv/blob/v0.7.2/README.md) では公式ドライバーを先に外す。既設の場合は対象と復旧用ファイルを確認し、所有者と交換に合意するまで外さない。導入時は対象機器のドライバー更新で `Driver` を指定する。
- INF の対象は `USB\VID_0511&PID_074A`。DriverVer は `05/01/2021,21.05.01.00`。ZIP の日付と違っていても、それだけでは失敗とは判定しない。不一致の機器に強制適用しない。
- 同梱スクリプトは px4_drv CA を `Root` と `TrustedPublisher` に追加する。このドライバー以外にも信頼が及ぶ。`Driver` で `Get-FileHash .\px4_drv_winusb.cer -Algorithm SHA256` を実行する。配布 ZIP 内で確認した値は `80DCD1C9D67938EBEF2457229C24E71A82B3121A682E62BF2C98459AF64C365D`。一致だけでは発行者の安全性は分からない。

デバイス マネージャーで対象ごとに警告の有無と使用中のドライバーを確認する。再起動後も確認する。問題があれば [復旧手順](06-ops.md) へ。

## 3　EDCB だけで受信と TS 保存を確かめる

受信と保存の可否が確認できた放送を使う。BonDriver は EDCB がチューナーを開くための部品。EPG は電子番組表、TS は放送の映像・音声などを運ぶ MPEG-TS 形式。

1. 空の `C:\DTV\EDCB` に `EDCB_64bit` の中身を置く。`EpgDataCap_Bon.exe` と `EpgTimer.exe` が直下にあることを確認する。ランタイム不足なら [Microsoft Visual C++ v14 x64](https://learn.microsoft.com/ja-jp/cpp/windows/latest-supported-vc-redist) を確認する。
2. WinUSB 経路なら `BonDriver_PX4_64bit` の地上用 `BonDriver_PX4-T` と衛星用 `BonDriver_PX4-S` の DLL、ini、ChSet.txt を `C:\DTV\EDCB\BonDriver` に置く。共通の `DriverHost_PX4.exe`、`DriverHost_PX4.ini`、`it930x-firmware.bin` を同じ場所にそろえる。既存ファイルの上書きや別機種の混入を避ける。
3. 内蔵の固定ディスクに例として `D:\TV\Recorded` と `D:\TV\Captures` を作る。録画実行者に録画先の作成・書き込み、KonomiTV 実行者に録画先の読み取りとキャプチャ先の書き込みを許可する。FAT32 は大きなファイルに向かない。データのあるディスクを初期化しない。
4. TVTest や PLEX TV を閉じる。`EpgDataCap_Bon.exe` を開き T を選び、**チャンネルスキャン**を最後まで待つ。希望局を選び信号とカウンターを確認する。衛星を使う場合は S でも繰り返す。局一覧が保存され、アプリを開き直しても残ることを確認する。
5. **設定**で録画先を追加し、リストに残ったことを確認する。使用する局で即時録画を開始し、まず 5 分で停止する。保存先、ファイルサイズの増加、録画時間、Drop と Scramble の増分を記録する。許可された再生環境で映像・音声を確認する。終了後はアプリを閉じる。

**合格**　希望局があり、対象サービスの映像と音声が欠けずに再生できる。安定後のドロップ増加は要調査。ファイルが存在するだけでは進まない。局が見えても利用可能な映像が得られなければ、受信条件と対応状況に戻る。

## 4　EpgTimer で予約を動かす

同梱 `Readme_EpgTimer.txt`、`Readme_Mod.txt` と `Readme_EpgDataCap_Bon.txt` を開ける状態にする。

1. **EpgTimer → 設定 → 基本設定**で録画保存フォルダを登録する。パスを入力した後に **追加** を押す。既定プリセット、即時録画、予約ごとのフォルダーが一致するか見る。
2. **チューナー**で使用する T と S を選ぶ。最初は各 1 で受信を確認する。使わない系統は割り当てない。最終的にドライバーが実際に同時に開ける数まで段階的に増やす。カード全体で T は最大 4、S は BS・CS 合算で最大 4。DLL の表示数だけ重複計上しない。
3. **EPG取得設定**で希望局と使用チューナーを選び、予約の少ない時間に毎日取得する。直近の録画と競合しないよう抑制条件を確認する。**EPG取得**を手動でも実行し、今日と翌日の番組、開始時刻、対象局を照合する。
4. 予約がない時に EpgTimer を閉じる。通常起動の EpgTimerSrv が残ればトレイの **Srv終了** で閉じる。261128 の `Readme_Mod.txt` では旧 **Windowsサービス** タブは廃止済み。新規なら EDCB 直下の `EpgTimerSrv_Install.bat` を内容確認後に管理者として実行する。既設サービスは二重登録しない。
5. AC 電源時はひとまず自動スリープなし、画面オフ可にする。録画後動作も「何もしない」に合わせる。更新を止めず、再起動は予約の空き時間に行う。

同梱バッチは `1=LocalSystem` と `2=LocalService` を選べる。ローカル保存ならまず 2 を検討する。実行ファイルの読み取り・実行、設定と録画先の必要な書き込み権限を確認する。権限不足を理由に全員へフルコントロールを与えない。サービス名は `EpgTimer Service`。自動起動と実行状態を確認する。通常の EpgTimer 画面は標準権限で使う。チューナー数を変えたら、次の空き時間にサービスを再起動して反映を確認する。

### TS を残すプリセット

- 普段は **指定サービス** を候補にし、字幕を保存する。必要ならデータ放送も含める。書き出しは `Write_Default.dll`。番組追従、開始と終了のマージン、優先度、保存先を画面で確認する。最初は既定のマージンを記録し、冒頭・末尾の実測で調整する。
- 同一の放送ストリームにある複数サービスまで必要な時だけ **全サービス** を別に試す。容量と KonomiTV で選ばれる番組を確認する。指定サービスでは他サービスを含む全体の複製にはならない。
- 元の TS は変換せず保管する。視聴用のエンコードと保存する TS を分ける。字幕、副音声、番組情報は対応する放送とプレーヤーで別々に確かめる。保護や利用制限を回避する手順は扱わない。

### キーワードで次回から録る

1. **検索**で例として番組名を一つ指定する。対象局を限定し、タイトルだけか説明も含めるかを選ぶ。出演者名なら説明も含め、表記違いと除外語を試す。
2. 結果に希望番組が含まれ、同名の別番組が入らないことを本人と確認する。再放送を除外する前に記号や説明の実例を見る。毎回同じタイトルの番組では録画済み同名除外が新しい回も止め得る。
3. 検索条件から **自動予約登録** に追加し、先ほどの録画設定を選ぶ。番組表の再読み込み後、**予約一覧**で局、時刻、有効状態、重複、チューナー不足を照合する。既に始まった番組には即時録画を検討する。
4. 条件を取り消すときは条件を無効にし、すでに生成された予約は別に点検する。本人が手動で入れた予約を一括で消さない。

**合格**　予約開始前に画面を閉じた状態から録画が始まり、終了後に結果と TS の両方が残る。

## 5　KonomiTV へつなぐ

[公式の事前設定](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/Readme.md#edcb-の事前設定) と [インストーラーの接続判定](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/installer/Installer.py#L183-L225) に合わせる。次の二つのパイプは別の役割を持つ。

1. **EpgTimer → 設定 → 動作設定 → 全般 → EpgTimerSrv の設定画面を開く**。**視聴に使用する BonDriver** に希望の T と S を登録する。xtne6f 版の場合だけ **EpgTimerSrv の応答を tkntrec 版互換にする** を有効にし、サービスを再起動する。
2. **EpgDataCap_Bon → 設定 → ネットワーク設定 → TCP送信** で **SrvPipe → 追加**。`0.0.0.1:0-29 (SrvPipe)` が表示されたら保存して閉じる。これはライブの放送データを渡す設定。ルーターの転送先ではない。
3. 同一 PC の制御には `tcp://edcb-namedpipe/` を第一候補にする。新設で他に利用者がいなければ EpgTimerNW の TCP 待ち受けは不要。失敗時は [制御だけを切り分ける](06-ops.md)。
4. [宅外手順の準備](04-remote.md) に従い、所有者の Tailscale だけを先に入れる。KonomiTV の導入中に広い受信規則が作られるため、信頼できる隔離した環境で進める。まだ共有しない。
5. 照合した `KonomiTV-Installer.exe` を管理者として実行。新規導入では未作成の `C:\DTV\KonomiTV` を指定する。ユーザー配下、Program Files、日本語、空白を避ける。EDCB を選び、上の制御 URL を入力する。
6. GPU ドライバーを確認し、対応する Intel は QSVEncC、NVIDIA は NVEncC、AMD は VCEEncC を試す。判定や初期化に失敗したら FFmpeg と低画質で切り分ける。CPU 使用率と同時視聴の安定性を見る。
7. 録画参照先は EDCB の実際の出力先に合わせる。キャプチャ先は別にする。サービス用の Windows ユーザー名と **パスワード** を本人が入力する。Windows Hello の PIN は使えない。認証できなければ、パスワードを設定した専用のローカル標準ユーザーを検討する。
8. 完了画面の実ポートを控え、[受信規則を制限](04-remote.md) する。録画 PC 自身で例 `https://my.local.konomi.tv:7000/` を開く。初回アカウントは管理者になるため、所有者が最初に登録する。既設では既存管理者を確認する。

[config.yaml の公式見本](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/config.example.yaml) と実設定を照らす。`general.backend` は `EDCB`、`general.always_receive_tv_from_mirakurun` は `false`、`general.edcb_url` は上の URL。`video.recorded_folders` と `capture.upload_folders` を取り違えない。`server.port` は既定 7000。競合時は 7100 などに変わる。

**合格**　ローカルで番組表、ライブ、5 分の録画のシークと音声を確認する。KonomiTV から未来の番組を予約し、EpgTimer に同じ局・時刻が 1 件だけ出ることを確認する。次は [携帯回線での試験](04-remote.md) へ。
