# 01 ｜ 利用条件と録画容量

[PX-Q3PE5](https://plex-net.co.jp/item/tv-tuner/px-q3pe5/) にカードは付属しない。[B-CAS の約款](https://www.b-cas.co.jp/info/news/20210301.html) と [FAQ](https://www.b-cas.co.jp/support/faq/category03/faq014.html) を確認し、機器と契約で認められた受信手段を使う。別のテレビのカードは転用しない。

**受信・TS 保存・本人の宅外視聴・別世帯の支援者の視聴** は別々に利用可否を確認し、結果を手元に記録する。支援者が視聴できない場合は [診断結果だけを伝える](06-ops.md)。

平均 16 Mbps なら 1 時間で約 7.2 GB。毎日 4 時間を 30 日残すと約 864 GB 必要になる。設置後は 5 分の TS のサイズを 12 倍して 1 時間分を見積もる。同時録画も 1 本ずつ足す。

[配布物をそろえる](02-versions.md) ・ [作業チェックリストに戻る](../README.md)

## 録画と再生の経路

破線は許可した支援端末からの接続。ダウンロードや予約操作も同じポートを使う。

```mermaid
flowchart TB
    accTitle: 録画と再生の経路
    accDescr: 友人宅の EDCB が TS を保存し KonomiTV が視聴端末に配信する。許可された支援端末はいつでも接続できる。
    subgraph host["友人宅"]
        feed[/"壁端子"/]
        px["PX-Q3PE5"]
        ed["EDCB"]
        disk[/"録画先の TS"/]
        ko["KonomiTV"]
        feed -->|同軸で受信| px
        px -->|放送を渡す| ed
        ed -->|録画する| disk
        ed -->|生放送| ko
        disk -->|録画を読み込む| ko
    end
    ko -->|Tailscale で配信| owner("所有者の端末")
    ko -.->|常時接続可| guest("支援者の端末")
```
