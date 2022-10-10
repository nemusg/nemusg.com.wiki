# 2019年版自作PC

- [PC/自作PC/2013) から、CPU/マザーボード/メモリ/ビデオカード(ほぼ全部)を交換した

|パーツ|詳細|値段|
| --- | --- | --- |
|PCケース|[Thermaltake Versa H26 Black](https://amzn.to/2RnOfVo)|4,400|
|OS|[Windows 10](https://store.shopping.yahoo.co.jp/sgit/win10pro-new.html)|流用|
|CPU|[Intel Core i5 9600K](https://www.amazon.co.jp/dp/B07HHLX1R8)|28,263|
|CPUクーラー|[白虎弐 SCBYK-2000I](https://amzn.to/2PdC7rH)|2,923|
|マザーボード|[ASUS Intel H370](https://www.amazon.co.jp/dp/B07BSGMJJ4/ref=as_li_ss_il?tag=b005rd2-22)|10,591|
|メモリ|[シリコンパワー DDR4-2666(PC4-21300) 8GB×2枚](https://www.amazon.co.jp/dp/B07F2MJCRY/ref=as_li_ss_il?tag=b005rd2-22)|8,990|
|SSD|[シリコンパワー SSD 512GB SP512GBSS3A55S25](https://amzn.to/2GX21wb)|8,280|
|ビデオカード|[NE6206S018P2-1160A (GeForce RTX2060 SUPER DUAL 8GB) ](https://www.dospara.co.jp/5shopping/detail_parts.php?bg=1&br=31&sbr=213&ic=460861&ft=RTX2060+SUPER&lf=0)|43,890|
|電源|[SPGT2-600P](http://www.amazon.co.jp/dp/B004J2VGE4/ref=as_li_ss_il?tag=b005rd2-22)|6,718|
|合計||`107,337`|

## （2021/11）ビデオカード追加

- エンコード用GPUとして追加
  - ~~[MSI N730K-2GD3H/LPV1 グラフィックスボード GT730 VD7653](https://amzn.to/3J9yvyh)~~
    - GT730と共存するためにNVIDIAドライバー472.12でキープしている問題があるので、できればGTX1050以上がほしい。
    - 参考：[ゲーム実況配信におすすめな現実的なPCスペックを検証 | ちもろぐ](https://chimolog.co/bto-streaming-specs/)
  - [MSI GeForce GTX 1050 Ti 4GT LP](https://www.amazon.co.jp/dp/B01MXYDHJH/)
    - これでNVIDIAドライバーを最新にすることができるようになった。

OBS27.2.xかつNVIDIAドライバーが古い場合エンコードが激重になる（可能性がある）問題があったうえに、Twitchが「Legacy Twitch API v5」を廃止したため、OBSバージョンを27.2.x 以降にする必要がある（[参考](https://style1925.hateblo.jp/entry/obs-twitch-legacy-api-v5-shutdown)）も発生したため実質的にGT730などのグラフィックボードは配信エンコードには使い物にならなくなった。

## （2020/3/19）ビデオカードの変更

変更前
[NE51060015J9-1061D (GeForce GTX1060 6GB DUAL)](https://www.dospara.co.jp/5shopping/detail_parts.php?bg=&br=&sbr=&ic=0000440023&lf=1) 32,980円(2018年4月)

変更後
[NE6206S018P2-1160A (GeForce RTX2060 SUPER DUAL 8GB) ](https://www.dospara.co.jp/5shopping/detail_parts.php?bg=1&br=31&sbr=213&ic=460861&ft=RTX2060+SUPER&lf=0) 43,890円(2020年3月)


## CPU他の候補

- i7 3770 : TDP 77W
- [i7 3770 vs i7 9700K](https://cpu.userbenchmark.com/Compare/Intel-Core-i7-3770-vs-Intel-Core-i7-9700K/1979vs4030) +66％ TDP 95W [価格com](https://kakaku.com/item/K0001095746/) ¥42,712 [Amazon](https://www.amazon.co.jp/dp/B07HHN6KBZ) \45,342
- [i7 3770 vs i7 9700F](https://cpu.userbenchmark.com/Compare/Intel-Core-i7-3770-vs-Intel-Core-i7-9700F/1979vsm816132) +58％ TDP 65W [価格com](https://kakaku.com/item/K0001164119/) ¥36,698 [Amazon](https://www.amazon.co.jp/dp/B07S8DWXT3) \38,772
- [i7 3770 vs i7 8700](https://cpu.userbenchmark.com/Compare/Intel-Core-i7-3770-vs-Intel-Core-i7-8700/1979vs3940) +47％ TDP 65W [価格com](https://kakaku.com/item/K0001002086/) ¥35,579 [Amazon](https://www.amazon.co.jp/dp/B07598HLB4) \40,980
- [i7 3770 vs i5 9600K](https://cpu.userbenchmark.com/Compare/Intel-Core-i7-3770-vs-Intel-Core-i5-9600K/1979vs4031) +54％ TDP 95W [価格com](https://kakaku.com/item/K0001095745/) ¥27,381 [Amazon](https://www.amazon.co.jp/dp/B07HHLX1R8) \28,263
- [i7 3770 vs i5 9400F](https://cpu.userbenchmark.com/Compare/Intel-Core-i7-3770-vs-Intel-Core-i5-9400F/1979vs4051) +36％ TDP 65W [価格com](https://kakaku.com/item/K0001126893/) ¥17,788 [Amazon](https://www.amazon.co.jp/dp/B07MRCGQQ4) \17,959
- [i7 3770 vs i5 9400](https://cpu.userbenchmark.com/Compare/Intel-Core-i7-3770-vs-Intel-Core-i5-9400/1979vsm735306) +37％ TDP 65W [価格com](https://kakaku.com/item/K0001158576/) ¥21,858 [Amazon](https://www.amazon.co.jp/dp/B07MGZ9FJZ) \23,001



## 参考サイト

- [DetonatioN Gaming お薦めゲーミングPC](https://www.g-tune.jp/pro_gamer/detonation/)
  - i7-9700K
  - i7-9700F
  - i5-9400

- CPUの末尾の記号の意味について
  - [（参考）IntelのCPUの末尾にあるK, S, T, Uなどのアルファベットについてまとめ](https://pssection9.com/archives/intel-cpu-alphabet-suffix-meaning.html)
  - Kの意味：倍率ロックフリー・オーバークロックが可能
  - Fの意味：iGPU(内蔵グラフィックス)が無効なのでグラボ必須
- CPU性能について
  - [【最新版】超わかりやすい「CPU」の性能比較表【477個収録】 | ちもろぐ](https://chimolog.co/bto-cpu-list/)
  - [「Intel Core i5 9600K」をレビュー。 : 自作とゲームと趣味の日々](http://blog.livedoor.jp/wisteriear/archives/1072826826.html)
  - [3770マシンから8700マシンへ – Pythonやってみる！](https://www.dogrow.net/python/yodan6/)
- メモリーのクロックの意味
  - [メモリークロックが速いとPCの性能はどれほど変化するか？ | ちもろぐ](https://chimolog.co/bto-ram-clock-speed/#i)
  - メモリークロックが高いほうが性能がいいらしいが、DetonatioNお勧めPCはすべてPC4-19200(2400 MHz)だった
