# 自宅用ルーター

## BUFFALO WSR-3200AX4S-BK（2022年8月）

- 8,837円
- ブリッジモードで同じ設定で前回よりWiFiの届く範囲がそれなりに改善。
- Twitterでバッファローサポート（公式）からコメントもらってお墨付き。

> ご返信ありがとうございます。WXRシリーズとしての純粋な上位機種は前回ご案内させて頂きました2機種となりますがWSR-3200AX4SはWXR‐1750DHP2よりスペックの高い製品となっておりますため、WSR-3200AX4Sでも問題なくご利用頂けるかと思います！

- [ソフトバンク光＆光BBユニットに市販ルーターを組み合わせ、IPv6ハイブリッド通信の爆速環境を構築する | Pastime工廠](https://blog.pastime.ne.jp/personal_computer/hardware/2800)
  - 記事にある「DMZ設定+ルーターモード」を試してみたが、自分の環境では速度は特に変わらず。何か上手く行ってないのかもしれないが。。そして光BBユニットの有線LANと別ネットワークになってしまうので、有線も含めて移行する必要がある。セキュリティリスクがあっても自分には分からないのと、そこまで回線速度に現状困ってはいなかったため採用しなかった。


## BUFFALO WXR-1750DHP2（2017年7月）

- 10,180円
- http://buffalo.jp/product/wireless-lan/ap/wxr-1750dhp2/
- 有線LANの速度は劇的に改善。無線は思ったほど変化なし。

## NEC AtermWG1400HP（2014年10月）

- 10,985円
- http://121ware.com/product/atermstation/product/warpstar/wg1400hp/
- 「11ac/5GHz帯」対応で無線速度がかなり早くなった。ただ鉄筋のマンションだったので部屋が変わると電波がかなり弱くなった。
- 有線LAN接続が切れてしまう熱暴走的な挙動にかなり悩まされた。
  - 2015年6月にサポートに問い合わせて暫定ファームフェア「[wg1400hp_1_0_21.zip](http://121ware.com/product/atermstation/lib/@test/warpstar/wg1400hp_1_0_21.zip)」を適用して多少落ち着いた
  - 現在は更に最新のファームウェアが公開されている [WG1400HP ソフトウェア](http://www.aterm.jp/support/verup/wg1400hp/fw.html)

```
このルーターを中継器として使う場合の手順
- 切替スイッチを「CNV」の位置に合わせて電源を入れる
- LANケーブルでPCとLANポート1を接続する
  - パソコンのローカルエリア接続のIPアドレスを一時的に固定する
    - IPv4 アドレス：192.168.1.100
    - サブネットマスク：255.255.255.0 
  - 接続できたら「192.168.1.245」にアクセスする
    - 管理者パスワードの初期設定を行う
    - 基本設定＞アクセスポイント検索
    - 該当のアクセスポイントを選択して暗号化キーを入力
  - 保存を押して設定完了（警告にあるようにうまくいかない場合は「192.168.1.245」に再接続して保存を押す）
```

[NEC製Wi-Fiルーターを中継機として使う! 【手動設定編】](http://nw-knowledge.blogspot.jp/2015/02/nec-converter.html)


## BUFFALO WHR-G301N（2013年4月）

- 2,480円
- http://buffalo.jp/products/catalog/network/whr-g301n/
- iPhone等で無線接続したかったので購入。


### 設定

- SSIDを変更する
  - かんたん設定＞11n倍速モード/無線の基本設定をする
  - 管理設定＞エアステーション名はSSIDではない
- ポートを開放する
  - ゲーム＆アプリ＞ポート変換の新規追加
- 無線を安定させるために設定したこと 意味があったかは不明
  - 無線設定＞基本(11n/g/b)＞無線チャンネルを7チャンネルに変更
  - 無線設定＞マルチキャスト制御＞Snooping 機能をオフ
  - セキュリティー＞i-フィルターをオフ
  - 管理設定＞ネットワークサービス解析をオフ
- それでもiPhone5のWi-Fi接続が安定しない
  - AESという暗号化方式との相性が悪いようなので、
かんたん設定＞無線の暗号化を設定する で WPA/WPA2 mixedmode-PSK から WPA2-PSK (TKIP) に設定する。 →体感ではあまり効果なし
  - かんたん設定＞11n倍速モード/無線の基本設定をする＞倍速モード - 帯域 を 40Mhz にする→動画の画質が安定した気がする

## BUFFALO BHR-4RV

- http://buffalo.jp/products/catalog/item/b/bhr-4rv/index.html
- 有線接続のみ。よく覚えてないがかなり安定していた。トカゲさんおすすめ。

## IO DATA NP-BBRL（不明）

- http://www.iodata.jp/product/lan/router/np-bbrl/
- 最初に買ったルーターだと思う

## 参考

- 速度を調べる
  - http://www.speedtest.net/
- 無線チャンネルの利用状況を調べる
  - [WifiMonitor](http://www.projectgroup.info/software/WifiMonitor.html) PC
  - [Wifi Analyzer](https://play.google.com/store/apps/details?id=com.farproc.wifi.analyzer&hl=ja) Androidアプリ
- ルーターの管理画面
  - NEC製(Aterm) http://192.168.10.1/
  - buffalo製(AirStation) http://192.168.11.1/
