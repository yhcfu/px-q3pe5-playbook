# 02 ｜ Windows 用の配布物

[作業チェックリスト](../README.md) ・ [導入手順](03-install.md)

## 導入に使う版 ｜ 2026-12-23 確認

Windows 11 x64 に直接導入する。インストール後の実際の版は手元の `local/site.md` に記録する。[KonomiTV の番組検索と予約](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/Readme.md) は EDCB が前提。セットアップ中は追加ダウンロードがある。

| 配布元 | ファイル | 用途 |
|---|---|---|
| [WinUSB](https://github.com/tsukumijima/DTV-Builds/blob/08f8209f4ce101acc4f1cbe24c17fa45508676e1/px4_drv_winusb_Build.txt) | [`px4_drv_winusb-261207.zip`](https://github.com/tsukumijima/DTV-Builds/raw/08f8209f4ce101acc4f1cbe24c17fa45508676e1/px4_drv_winusb-261207.zip) | BonDriver_PX4 同梱。[証明書の注意](03-install.md) を先に読む |
| [EDCB](https://github.com/tsukumijima/DTV-Builds/blob/08f8209f4ce101acc4f1cbe24c17fa45508676e1/EDCB_Build.txt) | [`EDCB-261128.zip`](https://github.com/tsukumijima/DTV-Builds/raw/08f8209f4ce101acc4f1cbe24c17fa45508676e1/EDCB-261128.zip) | tkntrec 版の `EDCB_64bit` を使う |
| [KonomiTV β v0.14.1](https://github.com/tsukumijima/KonomiTV/releases/tag/v0.14.1) | `KonomiTV-Installer.exe` | 視聴と録画予約 |
| [キーワード自動予約 v0.14.1-keyword.1](https://github.com/yhcfu/konomitv-keyword-patch/releases/tag/v0.14.1-keyword.1) | `KonomiTV-v0.14.1-keyword.1.zip` | 公式 v0.14.1 専用の非公式 Web 画面 |
| [Tailscale Windows stable](https://pkgs.tailscale.com/stable/#windows) | `tailscale-setup-full-1.106.6.exe` | 宅外接続。サインインには回線が必要 |

[px4_drv v0.7.2](https://github.com/tsukumijima/px4_drv/blob/v0.7.2/README.md) は地デジ同時選局時の乱れを修正した。この構成では WinUSB と同梱の BonDriver を使う。PLEX の公式 ZIP は機器の説明書を参照するための控えで、BDA ドライバーの導入は不要。

**非公開の ZIP は訪問前に用意する。** 自分の PC でリリースを開き、上記の ZIP と末尾が `.zip.sha256` のファイルを取得する。Source code は不要。友人宅には ZIP を持参し、録画 PC に GitHub の認証情報を残さない。

## ファイルの照合

1. [DTV-Builds](https://github.com/tsukumijima/DTV-Builds) と各配布元でファイル名と版を照合する。保存先は Git の外にする。
2. ダウンロード先で次のコマンドを実行する。同じ版で SHA-256 が違えば実行を止める。別版にはその版の公開値を使う。
3. 署名の状態と発行者を確認する。ハッシュの一致だけで証明書を信頼しない。

```powershell
Get-ChildItem -File -Path *.zip,*.exe | Get-FileHash -Algorithm SHA256 | Format-List
Get-AuthenticodeSignature -FilePath .\KonomiTV-Installer.exe,.\tailscale-setup-full-1.106.6.exe |
    Select-Object Path, Status, SignerCertificate
```

| ファイル | SHA-256 の根拠 |
|---|---|
| KonomiTV-Installer.exe v0.14.1 | [GitHub 配布資産の digest](https://api.github.com/repos/tsukumijima/KonomiTV/releases/tags/v0.14.1) |
| tailscale-setup-full-1.106.6.exe | [配布元の .sha256](https://pkgs.tailscale.com/stable/tailscale-setup-full-1.106.6.exe.sha256) |
| PLEX 公式 ZIP | [公式配布](https://plex-net.co.jp/driver-download/) から取得して計算。ファイル名は下記参照 |
| EDCB と px4_drv の ZIP | 上の固定版を取得して計算。Git blob と配布一覧も一致。独立した署名検証ではない |
| キーワード自動予約の ZIP | 非公開リリースの照合値と下記の値。本家の署名はない |

```text
e5b309e1eb70cf0971b2c21af99428098b882ea4b472e988c024307bad7da636  KonomiTV-Installer.exe
4a4e1d3e5aed5c954e4d051a1a5bc22549e1758ae2e3b0d5b9ebe1ed1f24b6e1  KonomiTV-v0.14.1-keyword.1.zip
ab034eff1f5b85f0d0ef884de7e9607178533e5d850207e77e2b4dbedfceb987  tailscale-setup-full-1.106.6.exe
782f0cac851e650250a9e05adc30d3037deb19eb4cc1459a39800b7e4a846792  202201_PX-Q3PE5_Driver.zip
00a6e5d5ee9e4f987eff3340af50fdbab51460d36a766f811215040fbfbff153  EDCB-261128.zip
39ec640774f28a1063eb7d5b6fa5aa6a9d2663a9bcba6a393e93bb66b800d847  px4_drv_winusb-261207.zip
```
