# 04 ｜ 本人の宅外視聴と、支援端末の常時接続

[作業順](../README.md) ・ 次は [受け入れ試験](05-check.md)

友人が録画 PC と Tailscale の管理者になる。最初に所有者だけを通す。支援者の端末にも Tailscale を入れ、本人とは別の個人アカウントを使う。友人が録画 PC 1 台を共有し、許可した端末からいつでも接続できる状態を維持する。友人のネットワーク全体への加入も、毎回の招待も不要。映像を常時送信するわけではない。

**Tailscale のポート制限では KonomiTV を視聴専用にはできない。** [予約変更](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/server/app/routers/ReservationsRouter.py#L1023-L1040) と [自動予約条件の登録](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/server/app/routers/ReservationConditionsRouter.py#L539-L575) も同じ HTTPS 入口を使う。管理者アカウントを渡さなくても、番組情報・録画一覧の閲覧や予約変更まで可能な前提で判断する。

## 準備 ｜ KonomiTV 導入前

1. 友人の既存の Tailscale ネットワークを確認する。既に他の人や機器がいる場合は先に適用されるポリシーと共有を確認する。対象 PC を誰でも使える状態にしない。
2. 友人のアカウントで録画 PC と本人のスマホに Tailscale を入れる。本人が多要素認証とアカウント復旧方法を確認する。Windows のトレイから **Preferences → Run unattended** を有効にする。[無人起動](https://tailscale.com/docs/how-to/run-unattended)
3. PC で `tailscale ip -4` を実行し、管理画面の対象 PC と一致することを確認する。`tailscale status` で端末を確認し、[鍵の期限](https://tailscale.com/docs/features/access-control/key-expiry) と次回確認日を控える。認証期限を一律に無期限にしない。
4. ルーターのポート転送、Funnel、サブネットルーター、出口ノードはこの用途に不要。既存の転送・UPnP マッピング・IPv6 側の公開も確認する。端末とルーターのファイアウォールを維持する。

## Windows の受信規則を絞る

[インストーラーの該当箇所](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/installer/Installer.py#L975-L1000) は `KonomiTV Service` という受信規則を作る。対象は Akebi の実行ファイルで、Private と Public の両方に TCP を許可する。更新や再インストール後にも確認する。

録画 PC の管理者 PowerShell で現在値を読む。実際の待ち受けと規則を突き合わせる。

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

1. `wf.msc` の **受信の規則** を開く。変更前の有効状態、プロファイル、プログラム、ポート、スコープを控える。Akebi の実パスと `config.yaml` の `server.port` を照合する。
2. 信頼できる作業ネットワーク内で、対象の許可規則を **TCP の実ポート 1 個** に限定する。**スコープ** でローカル IP を録画 PC の Tailscale IPv4、リモート IP をまず本人の視聴端末の Tailscale IPv4 に指定する。Tailscale 側が Public に分類される場合も IP の限定を維持する。
3. 重複する全許可規則や別名の同じプログラム・ポートへの広い許可も確認する。狭い規則を追加するだけでは以前の広い許可が残る。明示的な全拒否も個別許可と競合する。[Microsoft の規則の優先順位](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/rules)
4. 宅内でも原則 Tailscale の URL を使う。LAN 直結も必要なら、信頼する端末と対象 LAN アドレスだけを別規則で許可する。ゲスト Wi-Fi や IPv6 側を含めて拒否試験をやり直す。バックエンドの待ち受けを転送しない。

## 本人のスマホで試す

- 録画 PC 自身は `https://my.local.konomi.tv:7000/`。スマホでこの名前を入れるとスマホ自身を指す。
- 宅外はインストーラーの **Tailscale** 行を使う。標準証明書で PC が例の `100.74.78.2`、実ポート 7000 なら `https://100-74-78-2.local.konomi.tv:7000/`。IPv4 の点をハイフンに変える。実ポートを合わせる。[公式の URL の説明](https://github.com/tsukumijima/KonomiTV/blob/v0.14.1/Readme.md#httpsaa-bb-cc-ddlocalkonomitv7000-の-url-について)
- 証明書の警告を無視しない。既定の HTTPS は名前解決と Akebi の仕組みに依存する。IP 直打ち、HTTP、MagicDNS の短い名前で置き換えない。カスタム証明書の既設環境はその証明書名を使う。
- iPhone / iPad は iOS / iPadOS 17.1 以降の Safari、PC・Android は Chrome を第一候補にする。まずホーム画面に追加する前のブラウザーで試す。
- Wi-Fi を切って携帯回線にし、Tailscale 接続中にライブと録画を再生する。低遅延をオフにして低画質から始める。上りと端末の通信量を見ながら画質を上げる。切断時に新しいタブで開けないことも確認する。

## 支援者に見せる範囲を決める

**映像なしの診断**　本人が [診断表](06-ops.md) でサービスの状態、空き容量、エラーの時刻、Drop 増分、本人側の再生可否だけを伝える。必要なら本人立ち会いの画面共有で診断画面だけを見る。番組や録画一覧は閉じる。映像を伴う接続の許可がない場合はここまで。

**支援者も再生して切り分ける場合**　対象放送の条件と所有者の許可に加え、同一ポート上の操作範囲も両者で確認する。視聴専用が必須なら直接共有しない。常時アクセスを許可する端末、接続目的、権限の見直し日、解除担当を台帳に記す。KonomiTV の接続だけでは Windows の修理操作はできない。

### 友人側のポリシー例

以下は [マシン共有](https://tailscale.com/docs/features/sharing) と [grants 構文](https://tailscale.com/docs/reference/syntax/grants) に基づく抜粋。例のメール、IP、ポートを実際のものに置き換える。**既存ポリシー全体を上書きしない。** 支援者の行とそのテストも保存し、継続して適用する。初期の全許可、既存の ACL、グループ、`autogroup:shared` からの広い許可が残ると絞れない。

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

`tests` 内の `deny` は検査の期待結果。通信を拒否する規則にはならない。IP は **友人側** の対象 PC を使う。既存ポリシーを控え、他の利用者の必要な通信も [ポリシーテスト](https://tailscale.com/docs/reference/syntax/policy-file) で確認する。

1. まず所有者だけの規則を確認し、支援者に届く広い許可を解消する。既存利用との両立が分からなければ共有を保留する。Windows の規則も所有者だけに保つ。
2. 友人が **Machines → 録画 PC → Share** で 1 回だけ使える招待を発行する。リンク方式は全プランで利用できる β 機能。送る側と受ける側はそれぞれのネットワークで Owner、Admin、IT admin のいずれかが必要。出口ノード利用は付けない。支援者は自分の個人アカウントで受諾する。招待先と実際に受諾したユーザー名を照合する。招待 URL は Git に残さない。
3. 確認したログイン名で上記の支援行とテストを反映し、許可と拒否を確認する。受け手のポリシーも適用される。支援端末の送信元を確認して、Windows 側の許可もその端末だけ追加する。アドレス競合時は受け手に見える PC の IPv4 が異なり得る。受け手の `tailscale status` を基に接続 URL を組む。
4. 別回線から HTTPS と許可された再生範囲だけを試す。Windows クライアントなら `Test-NetConnection 100.74.78.2 -Port 7000` の `TcpTestSucceeded` を確認する。管理ポートは上記テストと実際の受信規則で拒否を確認する。待ち受けのないポートへの失敗だけでは制限の証拠にならない。
5. 支援端末の Tailscale をいったん切断・再接続する。録画 PC も安全な時間に再起動する。再招待や Windows へのログオンなしで接続でき、未登録端末は入れないことを確認する。通常は共有を残す。

### 継続運用と解除

- マシン共有の単位は受諾ユーザー。ログイン名だけでは同じユーザーの別端末も対象になる。Windows 側の送信元制限を含め、許可リスト外の端末で拒否を実測する。送信元を区別できなければ、端末限定の合格にはしない。
- 双方の鍵の有効期限、支援端末のロックと更新、PC の電源、回線、サービス起動を点検する。機種変更では旧端末の許可を外してから新しいアドレスで試す。再認証や回線障害の間は接続できない。
- 導入時は支援端末の Windows 側の許可だけ一度外し、新規接続が止まることを確かめる。元の限定許可を戻して再接続を確認する。招待の取り消しは通常のテストに使わない。
- **紛失・不審な利用・共有終了時** は友人が **Machines → Share → … → Revoke invite** を実行する。支援者の grant と該当テスト、Windows の支援端末許可を外す。既存の通信も終了したか確認する。新しいタブで支援者は再接続不可、所有者は再生可能なら終了。台帳に失効時刻を残す。支援者も紛失端末を自身の管理画面で失効させる。共有を取り消した後の復旧には新しい招待が必要。
