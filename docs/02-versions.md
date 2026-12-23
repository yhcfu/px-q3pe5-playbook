# 02 ｜ 構成と配布物を選ぶ

[作業順](../README.md) ・ 次は [Windows での導入](03-install.md)

## なぜ Windows に直接入れるか

今回の優先順位は、友人が番組表から予約できること、ログオン前に録れること、壊れた箇所を切り分けられること。チューナーを管理するソフトは一つに絞る。

| 案 | 向く場面 | 今回の判断 |
|---|---|---|
| Windows ＋ EDCB ＋ KonomiTV | 既存 PC で視聴・予約・自動録画をまとめたい | 第一候補。内蔵ブリッジ、ドライバー、録画ディスク、GPU が同じ OS にある。EDCB と KonomiTV は名前付きパイプで通信できる |
| Linux ＋ [mirakc](https://github.com/mirakc/mirakc) ＋ [EPGStation](https://github.com/l3tnun/EPGStation) | Linux 専用機でコンテナを使い回したい | 有力な別案。KonomiTV をライブ用に足しても、同じ画面での予約管理は想定しない。録画管理をどちらに寄せるか決める |
| Linux ＋ [Mirakurun](https://github.com/Chinachu/Mirakurun) | 既に対応するチューナーサーバーを運用中 | mirakc と同じ役割を選べる。新設の Windows で重ねる理由は薄い |
| EDCB で番組情報・予約、mirakc で選局 | 別途チューナーサーバーがある | KonomiTV に併用設定がある。排他や同時数を調整する手間が増える。同じ物理チューナーを独立した 2 系統に二重登録しない |
| Windows 上の Docker Desktop / WSL2 | 別の常駐処理だけを隔離したい | 初日は使わない。USB の受け渡し、GPU、ファイル権限、無人起動をさらに試す必要がある。将来 Muse 用の処理を別環境に置くなら再検討 |

[KonomiTV v0.14.1 の対応範囲](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/Readme.md) では、Docker の導入経路は Linux 向け。録画予約と番組検索は EDCB 前提。Mirakurun 互換の mirakc から放送を受けられることと、KonomiTV から予約を管理できることは別の機能。再利用するのはこの手順、実版、設定の差分、受け入れ表。マシン固有の鍵やチャンネル設定は持ち回らない。

## 版の控え ｜ 2026-12-23 JST

取得時点の配布元を記す。実機に入れた版は [台帳](../templates/site.md) に別記する。日付入り ZIP、開発ブランチ、Latest リリースを区別した。

| 対象 | 確認できた版・配布物 | 選び方 |
|---|---|---|
| [Windows 11](https://learn.microsoft.com/en-us/windows/release-health/windows11-release-information) | 公開系列 26H2。26H1 は特定の新規端末向け | サポート中の x64 を使用。既存の 25H2 などを当日に無理に更新しない。KonomiTV の当該 README では作者による Windows 11 検証は限定的 |
| [PLEX](https://plex-net.co.jp/driver-download/) | PX-Q3PE5 Windows 11 64bit は 2022 年 1 月更新。PLEX TV は 2022 年 7 月更新 | 取得した x64 の INF は `20.10.08.1`。メーカー経路での切り分け用。WinUSB 版とは別系統 |
| [px4_drv for WinUSB の配布説明](https://github.com/tsukumijima/DTV-Builds/blob/08f8209f4ce101acc4f1cbe24c17fa45508676e1/px4_drv_winusb_Build.txt) | [上流 v0.7.2](https://github.com/tsukumijima/px4_drv/tree/v0.7.2) と `px4_drv_winusb-261207.zip` | KonomiTV 作者が勧める方式。PX5 は BonDriver_PX4。自己署名の信頼追加を伴うため [導入条件](03-install.md) を確認 |
| [EDCB の配布説明](https://github.com/tsukumijima/DTV-Builds/blob/08f8209f4ce101acc4f1cbe24c17fa45508676e1/EDCB_Build.txt) | `EDCB-261128.zip` の `EDCB_64bit` | [tkntrec 系](https://github.com/tkntrec/EDCB) のビルド。初回の推奨候補。KonomiTV の対応下限表記は 220122 |
| [xtne6f 版 EDCB](https://github.com/xtne6f/EDCB/releases/tag/work-plus-s-261219) | `work-plus-s-261219` | 別系列のリリース。既設なら活用し、応答互換設定を確認。上の ZIP に重ねない |
| [KonomiTV](https://github.com/tsukumijima/KonomiTV/releases/tag/v0.14.1) | β v0.14.1 の `KonomiTV-Installer.exe` | GitHub Latest でも作者の位置付けは β。開発ブランチの新機能を前提にしない |
| [Tailscale Windows stable](https://pkgs.tailscale.com/stable/#windows) | `tailscale-setup-full-1.106.6.exe` | オフラインでの導入用。サインインは回線が必要。[変更履歴](https://tailscale.com/changelog) と Windows 欄を照合 |
| [TVTest 配布一覧](https://github.com/tsukumijima/DTV-Builds) | `TVTest-0.10.0-261205.zip` | 任意。単独診断時のみ。録画と競合させない |
| [mirakc のタグ](https://github.com/mirakc/mirakc/tree/3.4.97) | 3.4.97 | GitHub API のタグで確認。開発版 4.0.0-dev.0 とは区別 |
| [Mirakurun の npm 配布](https://registry.npmjs.org/mirakurun/latest) | 4.3.0 | npm の latest とリポジトリの package.json を照合。古い GitHub Releases の番号に注意 |
| [EPGStation のタグ](https://github.com/l3tnun/EPGStation/tags) | v2.10.0、別途 v3.0.0-beta4 | Linux 案を選ぶ場合に再評価。v2 と v3 の設定を混ぜない |

### 12 月の変更で現地の手順に影響するもの

- **12 月 7 日**　[px4_drv v0.7.2](https://github.com/tsukumijima/px4_drv/blob/v0.7.2/README.md) は、PX-Q3PE5 を含む機種で地デジの 2 系統目が受信中に 1 系統目を初めて選局すると映像が乱れる問題と、DriverHost の終了と次の起動が重なる問題を修正。既存版が古い場合は同時録画と待機後の再選局を試す。配布 ZIP の日付、上流タグ、実際の INF の版は別々に記録する。
- **12 月 14 日以降**　[Windows の配布欄](https://pkgs.tailscale.com/stable/) と [更新履歴](https://tailscale.com/changelog) を突き合わせた。12 月 16 日の 1.106.7 表記だけで Windows の導入版を決めない。
- **12 月 19 日**　[xtne6f の配布版](https://github.com/xtne6f/EDCB/releases/tag/work-plus-s-261219) と [tkntrec のソース](https://github.com/tkntrec/EDCB/tree/663a88edf) に動きがある。DTV-Builds の tkntrec 版 ZIP は 11 月 28 日のまま。日付の新しさだけで系列を替えない。
- **12 月 23 日に再確認**　[KonomiTV の Latest](https://github.com/tsukumijima/KonomiTV/releases/latest) は 6 月の v0.14.1。12 月の [キーワード自動予約一覧](https://github.com/tsukumijima/KonomiTV/pull/326)、[録画冒頭の再生修正](https://github.com/tsukumijima/KonomiTV/pull/327)、[iPhone の画質選択](https://github.com/tsukumijima/KonomiTV/pull/328)、[録画先の空き表示](https://github.com/tsukumijima/KonomiTV/pull/330) は確認時点で未マージ。初日の条件管理は EpgTimer、容量確認は Windows、画質調整は手動で行う。

**内蔵リーダーについての差異**　KonomiTV v0.14.1 の説明には WinUSB で内蔵が使えないという記述がある。一方、[WinUSB 側の現行説明](https://github.com/tsukumijima/px4_drv/blob/v0.7.2/README.md) と後発の 261207 の配布説明は対応機器での利用を記載している。この PC で使えるか、契約上使えるかはそれぞれ未確認。対応を確認できるまで外付けを先買いしない。

## 当日も配布元と中身を照合する

1. 上表の配布ページで、Windows x64、版、公開日、更新内容、互換性を確認する。DTV-Builds は [確認したファイル一覧](https://github.com/tsukumijima/DTV-Builds/tree/08f8209f4ce101acc4f1cbe24c17fa45508676e1) と [現在の一覧](https://github.com/tsukumijima/DTV-Builds) を比較する。Releases だけを見ない。
2. 下の SHA-256 と照合する。別版なら対応する配布元から新しい値を確認する。同じ版で値が違う場合は実行せず、出所と再取得結果を調べる。
3. 署名者、信頼状態、セキュリティ警告、配布者の説明を確認する。自己署名や未署名の信頼判断をハッシュ一致だけで済ませない。更新理由のない版替えは録画試験と分ける。古い版に重大な問題があれば更新判断を先に行う。
4. 配布物はリポジトリの外に保管する。KonomiTV のセットアップは追加ダウンロードを伴う。現地の回線とストレージを確保する。

ダウンロード先で Windows PowerShell を使う。出力は端末内に留める。

```powershell
Get-ChildItem -File -Path *.zip,*.exe | Get-FileHash -Algorithm SHA256 | Format-List
Get-AuthenticodeSignature -FilePath .\KonomiTV-Installer.exe,.\tailscale-setup-full-1.106.6.exe |
    Select-Object Path, Status, SignerCertificate
Invoke-RestMethod https://api.github.com/repos/tsukumijima/KonomiTV/releases/latest |
    Select-Object tag_name, published_at, html_url
```

| ファイル | SHA-256 の根拠 |
|---|---|
| KonomiTV-Installer.exe v0.14.1 | [GitHub 配布資産の digest](https://api.github.com/repos/tsukumijima/KonomiTV/releases/tags/v0.14.1) |
| tailscale-setup-full-1.106.6.exe | [配布元の .sha256](https://pkgs.tailscale.com/stable/tailscale-setup-full-1.106.6.exe.sha256) |
| PLEX 公式 ZIP | [公式配布](https://plex-net.co.jp/driver-download/) から取得して計算。ファイル名は下記参照 |
| EDCB と px4_drv の ZIP | 上の固定版を取得して計算。Git blob と配布一覧も一致。独立した署名検証ではない |

```text
e5b309e1eb70cf0971b2c21af99428098b882ea4b472e988c024307bad7da636  KonomiTV-Installer.exe
ab034eff1f5b85f0d0ef884de7e9607178533e5d850207e77e2b4dbedfceb987  tailscale-setup-full-1.106.6.exe
782f0cac851e650250a9e05adc30d3037deb19eb4cc1459a39800b7e4a846792  202201_PX-Q3PE5_Driver.zip
00a6e5d5ee9e4f987eff3340af50fdbab51460d36a766f811215040fbfbff153  EDCB-261128.zip
39ec640774f28a1063eb7d5b6fa5aa6a9d2663a9bcba6a393e93bb66b800d847  px4_drv_winusb-261207.zip
```

## 便利な機能を足す順

| いつ | 候補 | 使う理由と確認点 |
|---|---|---|
| 初日 | EDCB 同梱 `Write\Write_Default.dll` | 標準の TS 書き出しを基準にする。録画結果と元ファイルを確認 |
| 初日 | EpgTimer 自動予約、KonomiTV のピン留め・字幕・ホーム画面追加 | いつもの局と録画にすぐ届く。携帯回線は低画質から試す |
| 初回録画後 | 同梱 `RecName\RecName_Macro.dll` | 日付・開始時刻・サービス・番組名で探したい場合。短い名前から試し、同時刻の別局や再放送で衝突しないか確認 |
| 必要時 | [EDCB Material WebUI](https://github.com/tsukumijima/EDCB_Material_WebUI) | 同梱だが別途設定が必要。自動予約の管理画面が欲しい場合のみ検討。新しい管理ポートを支援者に開けない |
| 後日 | EDCB の予約・録画後通知、MuseKnock | 予約登録と録画成功を分けて通知。外部送信の範囲を所有者と決めてから導入 |
| 見送り | BonDriverProxyEx、別の録画エンジン、録画後の自動変換・元 TS 削除 | 単一 PC では取り合いと復旧点が増える。変換が必要ならコピーを使い、字幕・音声・再生を比べる |

標準プラグインの上流は [Write_Default](https://github.com/xtne6f/EDCB/tree/work-plus-s/Write_Default) と [RecName_Macro](https://github.com/xtne6f/EDCB/tree/work-plus-s/RecName_Macro)。実際に使う版は上記 ZIP に含まれるものにそろえる。
