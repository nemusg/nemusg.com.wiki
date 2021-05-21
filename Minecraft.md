## Java版と統合版どちらがいいか

細かい仕様が違うので、トラップの作り方などが結構異なる。動画を探すときはやや統合版の情報が多い印象だが、どちらもユーザーが多いので無いことはない。
（例）トライデントが入手しやすいのは統合版。

- Java版
  - MOD導入ができる。軽量化や機能追加ができる
  - 個人が構築しているサーバーに遊びにいきやすい
  - RTAとかは大抵Java版な気がする
- 統合版
  - PCとコンソール版で一緒に遊べる可能性がある
  - 座標が常に出ているので子供でも迷子になりにくい
  - 将来子供がほかの友達とマイクラで遊びたいとなったら当然統合版な予感がする

## マルチプレイするには

- Realms 無料期間あり。非常に楽
- [Aternos](https://aternos.org/:ja/)という無料サーバーもあるが、非常に重くブロックがうまく壊せない事が多い
- 公開サーバーへの参加
  - [Hypixel](https://w.atwiki.jp/hypixeljp/)
- Hamachiを使ったマルチプレイは、VPNによって参加者が全員に自身のネットワークに参加することになるのでリスクがありそう


## 日本語入力がオンになって動けなくなる問題

結局今は、キーボードからキーを外している


![](https://github.com/nemusg/nemusg.com/wiki/images/minecraft/key.jpg)

- [【Windows10】半角/全角キーや漢字キーを無効にしてゲームを快適にプレイする - Thinking Skeever](https://thinkingskeever.hatenablog.com/entry/2017/01/17/190000)
- [Minecraft【Java版】日本語入力MOD | とことんマイクラ](https://tokoton0ch.com/2019/12/05/post-911/) 近いのだが、チャットオンオフをしたときに日本語入力が連動するもので、子供が間違えて日本語入力をオンにしてしまう問題には対応していない。

## ダイヤモンドRTA

Minecraft Alpha v1.2.1_01 (2010/11/7)

|参考タイム|経過|行動|備考|
| --- | --- | --- | --- |
|0:10|スパウン後|足元に目印つける・木を3つ以上切る||
|1:00|木材入手|ツールBOXを作成・設置||
|0:00|ツールボックス設置|棒4・木おの1・木つるはし1作成||
|0:00|木おの入手|更に木を10～15ぐらい取る|木の棒64作成|
|0:00|木の棒入手|チェストを作成・設置して潜る|ツールBOX回収|
|0:00|石入手|石剣1・石つるはし4・石シャベル3作成||
|0:00|石炭入手|たいまつ作成||
|0:00|鉄3個入手|ツールBOXでかまど作成・鉄練成・鉄つるはし作成|かまどは帰る目印にする|
|0:00|ダイヤ入手|目印から上に上がる||

あるといいかも

- 焼き豚肉（4回復）
- バケツ（鉄3つ）




## マイクラサーバー構築（Windows10）

- Javaのインストール
  - [Wiki](https://minecraft-ja.gamepedia.com/%E3%83%81%E3%83%A5%E3%83%BC%E3%83%88%E3%83%AA%E3%82%A2%E3%83%AB/%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E3%81%AE%E3%82%BB%E3%83%83%E3%83%88%E3%82%A2%E3%83%83%E3%83%97#Java)を見る限りだと、OpenJDKのほうが良さそう。
  - [OpenJDK](http://jdk.java.net/) JDK 15 > Windows / x64
    - 解凍して下記に置く 
 `C:\java\jdk-15.0.2`
- 環境変数を設定する
  - 検索窓「環境変数」と入力しコントロールパネルを開く > 環境変数
    - 「ユーザー環境変数」のPathを編集 > 新規 > `%JAVA_HOME%\bin`
    - 「システム環境変数」の新規 > 変数名 JAVA_HOME , 変数値 `C:\java\jdk-15.0.2`
  - ここまでが成功していればコマンドプロンプトで `java -version` と入力してバージョンが表示される

- [server.jar](https://www.minecraft.net/ja-jp/download/server)のダウンロード、下記に保存
 `C:\minecraft_server\vanilla1.16.5\server.jar`
  - `servar.dat` を作成し、同階層に置く
 ```
 @echo off
 java -Xmx1024M -Xms1024M -jar server.jar nogui
 pause
 ```
  - `server.dat` を起動するとエラーになるが、いくつかのファイルが生成される
    - `eula.txt` を開いて `false`を`true`にする

```
[21:36:59] [Server thread/INFO]: Time elapsed: 55540 ms
[21:36:59] [Server thread/INFO]: Done (74.272s)! For help, type "help"
[21:37:02] [Server thread/WARN]: Can't keep up! Is the server overloaded? Running 2056ms or 41 ticks behind
help
```

が出るのはメモリが少ないからだと思う多分。

- サーバーを止めるときは `stop` [minecraft_server停止方法](https://minecraft.server-memo.net/minecraft-stop/)
- 再開するときは `server.dat`を起動する







## 参考

- [【マイクラ】スポーンチャンクの特性と活用法を知ろう！](https://kazzblog.com/2017/04/22/post-1374/)
- [システムMOD - Minecraft Japan Wiki【1/2更新】 - atwiki（アットウィキ）](https://w.atwiki.jp/minecraft/pages/934.html)
- [【2020年最新】ハマチも使わない！新時代のマルチサーバー立て方（MOD鯖対応） - YouTube](https://www.youtube.com/watch?v=sVprPkBIVDw)

