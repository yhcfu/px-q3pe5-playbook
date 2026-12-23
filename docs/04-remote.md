# 04 ｜ 本人のスマホと支援端末をつなぐ

[作業チェックリスト](../README.md) ・ [導入に戻る](03-install.md) ・ [接続試験](05-check.md) ・ [つながらない場合](06-ops.md)

友人が管理する録画 PC だけを Tailscale で継続共有する。支援端末は自分のアカウントを使う。

**KonomiTV のポートを許可すると、視聴以外の操作も届く。** v0.14.1 には同じポートに [録画 TS のダウンロード](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/server/app/routers/VideosRouter.py#L695-L721)、[予約の取り消し](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/server/app/routers/ReservationsRouter.py#L1369-L1387)、[自動予約の登録](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/server/app/routers/ReservationConditionsRouter.py#L539-L575) がある。本人がこの範囲を認めない場合や、別世帯での利用条件を満たせない場合は共有せず、[診断結果だけを伝える](06-ops.md)。

## 1　KonomiTV の導入前に本人を接続する

1. 本人のアカウントで録画 PC とスマホに Tailscale を入れる。Windows のトレイで [Preferences → Run unattended](https://tailscale.com/docs/how-to/run-unattended) を有効にする。
2. PC の `tailscale ip -4` と管理画面の IPv4 を照合する。`tailscale status` で端末を特定し、[鍵の期限](https://tailscale.com/docs/features/access-control/key-expiry) を控える。
3. 本人の PC とスマホの Tailscale IPv4 をそれぞれ控える。ルーターのポート転送、UPnP、IPv6 経由の公開がないことを確認する。この用途でポート転送や Funnel は使わない。
4. [導入手順 9](03-install.md) に戻る。支援者への共有は本人の接続試験が通ってから行う。

## 2　Windows で接続元を限定する

[インストーラー](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/installer/Installer.py#L975-L1000) が作る `KonomiTV Service` 規則は Private と Public の両方で TCP を許可する。録画 PC の管理者 PowerShell で現在値を控える。再インストール後も見直す。

```powershell
$rules = Get-NetFirewallRule -DisplayName 'KonomiTV Service' -PolicyStore ActiveStore
$rules | Select-Object DisplayName, Enabled, Direction, Action, Profile
$rules | Get-NetFirewallApplicationFilter | Select-Object Program
$rules | Get-NetFirewallAddressFilter | Select-Object LocalAddress, RemoteAddress
$rules | Get-NetFirewallPortFilter | Select-Object Protocol, LocalPort
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction
Get-NetTCPConnection -State Listen | Sort-Object LocalPort |
    Select-Object LocalAddress, LocalPort, OwningProcess
```

`wf.msc` の **受信の規則** から Akebi の実行ファイルに対応する規則を開く。

| 欄 | 設定 |
|---|---|
| プロトコルとポート | TCP、`config.yaml` の `server.port` だけ |
| スコープのローカル IP | 録画 PC の Tailscale IPv4 |
| スコープのリモート IP | 本人のスマホの Tailscale IPv4。支援端末は手順 4 で追加 |

変更後は同じコマンドで TCP ポートと両方の IP を読み戻し、[導入手順 10](03-install.md) で本人のアカウントを作る。

別の規則で同じポートやアプリが全許可になっていると制限できない。[明示的な拒否も優先される](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/rules)。宅内でも Tailscale で開き、未登録端末からの接続は [N2](05-check.md) で試す。

## 3　スマホで開く

1. インストーラーの **Tailscale** 行の URL を使う。例は PC が `100.74.78.2`、ポートが 7000 なら [この形式](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/Readme.md#httpsaa-bb-cc-ddlocalkonomitv7000-の-url-について) で `https://100-74-78-2.local.konomi.tv:7000/`。`my.local.konomi.tv` は録画 PC 自身用。
2. Wi-Fi を切る。iOS・iPadOS 17.1 以降は Safari、Android は Chrome で開く。証明書の警告が出たら止めて、URL と時計を見直す。
3. 低遅延をオフにし、低画質で [N1・N2](05-check.md) を試す。[ホーム画面に追加](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/Readme.md) し、アイコンから開き直す。iPhone は Safari の共有メニュー、Android は Chrome の **アプリをインストール** を使う。

## 4　支援端末を常時接続できるようにする

Tailscale の許可は足し合わせで効く。招待の前に **Access controls** で録画 PC 向けの ACL と grants を確認する。`*`、グループ、`autogroup:shared` から管理ポートまで開く規則があれば先に範囲を絞る。ほかの機器の通信を損なう場合は共有を保留する。

1. 友人がタグのない録画 PC を **Machines → 録画 PC → Share** から 1 回限りの招待で共有する。出口ノードは許可しない。[共有の要件](https://tailscale.com/docs/features/sharing) に従い、双方の Owner、Admin、IT admin のいずれかが操作する。
2. 支援者は自分のアカウントで受諾する。友人が受諾者名を確認する。招待 URL は保存しない。
3. 既存のポリシーを控える。下の例のメール、友人側の PC の IP、ポートを置き換えて [grants](https://tailscale.com/docs/reference/syntax/grants) とテストを組み込む。全体を上書きしない。ポートが 7000 以外なら 7000 を実ポート、7010 を実ポートに 10 を足した値に置き換える。

```json
{
  "grants": [
    {"src": ["owner@example.com"], "dst": ["100.74.78.2"], "ip": ["tcp:7000"]},
    {"src": ["helper@example.com"], "dst": ["100.74.78.2"], "ip": ["tcp:7000"]}
  ],
  "tests": [
    {
      "src": "helper@example.com",
      "proto": "tcp",
      "accept": ["100.74.78.2:7000"],
      "deny": ["100.74.78.2:445", "100.74.78.2:3389", "100.74.78.2:4510", "100.74.78.2:7010"]
    }
  ]
}
```

`deny` は [テスト](https://tailscale.com/docs/reference/syntax/policy-file) の期待値。拒否規則としては働かない。テストが通ってから Windows 側で許可する。

### 支援端末を登録する

1. マシン共有はユーザー単位。Windows の受信規則に支援端末の Tailscale IPv4 だけを追加する。端末ごとの送信元を区別できない場合は許可しない。
2. 支援者側の `tailscale status` で見える録画 PC の IP を使い、手順 3 と同じ形式で開く。アドレス競合時は友人側と異なる場合がある。受け手のポリシーも適用される。
3. 支援端末で再生中に、録画 PC の PowerShell で下記を実行する。`RemoteAddress` が許可した端末のアドレスと一致することを確認する。例の 7000 は実ポートに合わせる。

```powershell
Get-NetTCPConnection -LocalPort 7000 -State Established |
    Select-Object LocalAddress, RemoteAddress
```

4. [N3・B1](05-check.md) で再招待なしの接続と未登録端末の拒否を試す。意図しない端末で開けたら下の手順で取り消す。合格後は共有を残す。KonomiTV から Windows 自体を遠隔操作することはできない。

## 紛失・共有終了時

友人が **Machines → 録画 PC → Share → … → Revoke invite** を選ぶ。支援者の grant とテスト、Windows 側の支援端末の許可を外す。紛失時は支援者も該当端末を失効させる。

既存の接続が切れ、支援者は再接続できず、本人の再生が続けば完了。共有の再開には新しい招待が必要。
