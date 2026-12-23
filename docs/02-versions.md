# 02 ｜ Windows 用の配布物

[作業順](../README.md) ・ [導入手順](03-install.md)

## 使用候補 ｜ 2026-12-23 に確認

Windows 11 x64 に直接導入する。[KonomiTV の番組検索と予約](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/Readme.md) は EDCB が前提。セットアップ中は追加ダウンロードがある。

| 配布元 | ファイル | 用途 |
|---|---|---|
| [WinUSB](https://github.com/tsukumijima/DTV-Builds/blob/08f8209f4ce101acc4f1cbe24c17fa45508676e1/px4_drv_winusb_Build.txt) | `px4_drv_winusb-261207.zip` | BonDriver_PX4 同梱。[証明書の注意](03-install.md) を先に読む |
| [EDCB](https://github.com/tsukumijima/DTV-Builds/blob/08f8209f4ce101acc4f1cbe24c17fa45508676e1/EDCB_Build.txt) | `EDCB-261128.zip` | tkntrec 版の `EDCB_64bit` を使う |
| [KonomiTV β v0.14.1](https://github.com/tsukumijima/KonomiTV/releases/tag/v0.14.1) | `KonomiTV-Installer.exe` | 視聴と録画予約 |
| [Tailscale Windows stable](https://pkgs.tailscale.com/stable/#windows) | `tailscale-setup-full-1.106.6.exe` | 宅外接続。サインインには回線が必要 |

[px4_drv v0.7.2](https://github.com/tsukumijima/px4_drv/blob/v0.7.2/README.md) は地デジ同時選局時の乱れを修正した。内蔵リーダーの対応説明は KonomiTV と配布元で異なる。実機と契約で使える組み合わせを [購入前に確認](01-visit.md) する。

## ファイルの照合

1. [DTV-Builds](https://github.com/tsukumijima/DTV-Builds) と各配布元でファイル名と版を照合する。保存先は Git の外にする。
2. ダウンロード先で次のコマンドを実行する。同じ版で SHA-256 が違えば実行を止める。別版にはその版の公開値を使う。
3. 署名の状態と発行者を確認する。ハッシュの一致だけで証明書を信頼しない。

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

## 追加機能

| いつ | 候補 | 使う理由と確認点 |
|---|---|---|
| 初日 | EDCB 同梱 `Write\Write_Default.dll` | 標準の TS 書き出しを基準にする。録画結果と元ファイルを確認 |
| 初日 | EpgTimer 自動予約、KonomiTV のピン留め・字幕・ホーム画面追加 | いつもの局と録画にすぐ届く。携帯回線は低画質から試す |
| 初回録画後 | 同梱 `RecName\RecName_Macro.dll` | 日付・開始時刻・サービス・番組名で探したい場合。短い名前から試し、同時刻の別局や再放送で衝突しないか確認 |
| 必要時 | [EDCB Material WebUI](https://github.com/tsukumijima/EDCB_Material_WebUI) | 同梱だが別途設定が必要。自動予約の管理画面が欲しい場合のみ検討。新しい管理ポートを支援者に開けない |
| 後日 | EDCB の予約・録画後通知、MuseKnock | 予約登録と録画成功を分けて通知。外部送信の範囲を所有者と決めてから導入 |

## 別の構成を使う場合

| 対象 | 版・配布物 | 選ぶ場面 |
|---|---|---|
| [Windows 11](https://learn.microsoft.com/en-us/windows/release-health/windows11-release-information) | 26H2 | 既存のサポート中の x64 版は当日そのまま使う |
| [PLEX](https://plex-net.co.jp/driver-download/) | x64 INF `20.10.08.1` | メーカーソフトでの診断用 |
| [xtne6f 版 EDCB](https://github.com/xtne6f/EDCB/releases/tag/work-plus-s-261219) | `work-plus-s-261219` | 別系列のリリース。既設なら活用し、応答互換設定を確認。上の ZIP に重ねない |
| [TVTest 配布一覧](https://github.com/tsukumijima/DTV-Builds) | `TVTest-0.10.0-261205.zip` | 任意。単独診断時のみ。録画と競合させない |
| [mirakc のタグ](https://github.com/mirakc/mirakc/tree/3.4.97) | 3.4.97 | GitHub API のタグで確認。開発版 4.0.0-dev.0 とは区別 |
| [Mirakurun の npm 配布](https://registry.npmjs.org/mirakurun/latest) | 4.3.0 | npm の latest とリポジトリの package.json を照合。古い GitHub Releases の番号に注意 |
| [EPGStation のタグ](https://github.com/l3tnun/EPGStation/tags) | v2.10.0、別途 v3.0.0-beta4 | Linux 案を選ぶ場合に再評価。v2 と v3 の設定を混ぜない |

## Mirakurun と WSL2 を選ぶ条件

| 優先すること | 構成 | 運用上の違い |
|---|---|---|
| この PC で無人録画と番組表予約 | Windows に EDCB と KonomiTV を直接導入 | Windows サービスで起動。再起動後は [B1](05-check.md) で試す |
| 選局時間を短くしたい | EDCB で予約し、[ライブだけ Mirakurun または mirakc を使う](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/config.example.yaml#L6-L14) | 独立した受信サーバーがあれば候補。同じチューナーを二重に割り当てない |
| 視聴画面だけをコンテナで更新したい | Windows に EDCB を残し、WSL2 で KonomiTV を動かす案 | USB の転送は不要。[EDCB との TCP 接続](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/Readme.md#バックエンドの設定)、録画フォルダーのマウント、NVENC、サインイン前の視聴を別途試す |
| Compose で専用機を作り直せるようにする | [Linux 上の Mirakurun](https://github.com/Chinachu/Mirakurun/blob/master/doc/Platforms.md) または mirakc と EPGStation | 予約は EPGStation で管理。KonomiTV のバックエンドを Mirakurun にすると、KonomiTV からは予約できない |

**WSL2 に録画も任せる場合**　PX-Q3PE5 は基板内で USB に変換する。[WSL への USB 接続](https://learn.microsoft.com/ja-jp/windows/wsl/connect-usb) と [Linux ドライバー](https://github.com/nns779/px4_drv/blob/develop/README.md) の動作はこの PC で未検証。[usbipd-win](https://github.com/dorssel/usbipd-win/blob/master/README.md) は共有設定を保持するが、再起動後の接続はやり直す必要がある。

[Docker Desktop の自動起動](https://docs.docker.com/desktop/settings-and-maintenance/settings/) はサインイン時。WSL 内の Docker Engine を使う場合も、Windows 起動時に WSL を立ち上げ、機器を再接続し、サインイン前に録画できるか試す。Compose で再利用したい処理は、まず録画に影響しない Muse 連携を候補にする。
