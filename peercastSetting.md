# Peercast配信設定

Twitch（[[Twitch配信設定]]）と同時にPeercastでも配信する場合。
今回はビットレートをTwitchは6000Kbps、Peercastは1660Kbpsで配信する。

## 必要なもの

- [PeerCastStation](http://www.pecastation.org/)
  - ポート開放が難しい場合は [PeercastGateway](https://pcgw.pgw.jp/) を使う。
  - その場合は RTMPサーバーが `rtmp://pcgw.pgw.jp/live` RTMPキーが `00000など` になる
  - [PeercastGatewayのヘルプ](https://pcgw.pgw.jp/doc) にOBS設定案内もあります
- [PeCaRecorder](http://pecatv.s25.xrea.com/) 視聴に必要
- [obs-multi-rtmp](https://github.com/sorayuki/obs-multi-rtmp) OBSで複数配信するプラグイン。これを導入しなくても録画タブを使って2箇所までの配信なら可能だが、録画機能が使えなくなるのでプラグインを入れたほうが良い。

## OBS設定

- 配信タブやプラグインを利用するときは下記のように入力
  - (RTMPサーバー) サーバー : `rtmp://localhost/live`
  - (RTMPキー) ストリームキー : `livestream`
- プラグインを使わず録画タブを使う場合は、種別：`カスタム出力(FFmpeg)` `URLに出力` で `rtmp://localhost/live/livestream` のようにサーバーとストリームキーをまとめて入力する

同時配信 > 編集（プラグイン利用）<br>
![](https://github.com/nemusg/nemusg.com/wiki/images/peercast/plugin.png)

設定 > 出力 > 配信<br>
ビットレートが5840なのは、音声のビットレートが160だから。<br>
![](https://github.com/nemusg/nemusg.com/wiki/images/peercast/obs.png)


### 参考サイト

- [OBSで配信・録画を同時にやる場合のポイント。ダメな設定例も見せます - 新・VIPで初心者がゲーム実況するには](https://vip-jikkyo.net/obs-record-while-streaming)
- [複数の配信サイトで同時配信する方法（2/2） - VIPで初心者がゲーム実況するには](https://w.atwiki.jp/live2ch/pages/505.html)
- [OBSに画質を求めるのは間違っているだろうか - 俺の外付けHDD](https://nyanshiba.com/blog/obs-studio)
  - `x264` をやめて `QuickSync H.264` に変更したら画質が非常に良くなってCPU負荷も下がった


## うまくできなかった時(2021年2月)

![](https://github.com/nemusg/nemusg.com/wiki/images/peercast/error.png)

- ブロックノイズ地獄の原因
  - 録画タブを使いキーフレームが2秒じゃなくて2フレームになってる（配信タブと録画タブでキーフレームの単位が違う罠がある）
  - 出力をリスケールするをオンにしている
  - これらの設定を配信の途中で変更する。なにか変更するときはOBSの終了だけでなく、配信のリレーも停止したほうが確実。

## コメント読み関連

したらば掲示板や[BBS.JPNKN.COM](https://bbs.jpnkn.com/)などの読み込み

- unacast [GitHub](https://github.com/pasta04/unacast) [DL](https://github.com/pasta04/unacast/releases/)
  - Twitchのコメントもまとめて表示できるので管理が楽
- SpeechcastMe [DL(Twitter)](https://twitter.com/s_mimic360/status/999888299199119367)
  - 字幕表示・読み上げをまとめて行ってくれるのでJaneとかより便利
  - 改造元の[SpeechcastのGitHub](https://github.com/ggslyman/SpeechCast)
