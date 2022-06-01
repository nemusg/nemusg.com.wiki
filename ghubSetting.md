# Logicool GHUB

[Logicool G HUB](https://gaming.logicool.co.jp/ja-jp/innovation/g-hub.html) が配信中（ゲーム中）に突然消えてしまって困った。

## G HUB消滅・解決までの流れ

- G HUBでキー設定などを変更するために何度かアクティブにする
- G HUBの自動更新が始まってしまう
- その後G HUBのアイコンが消えて、起動しないことに気づく
  - ここで数十分待てば解決した可能性もある [LogicoolのGhubが突然消えたときの対処法 | 経験知](https://keikenchi.com/what-to-do-when-ghub-disappears)
- ファイルがすべて消えてしまっているためか、アンインストールもエラーが出て成功しない
- 仕方ないのでkaiware君に C:\Program Files\LGHUB の中身を送ってもらう
- LGHUBの中身を復活させて（もちろんこの状態では起動しなかった）、アンインストールを実行したところ無事成功
- 新しくダウンロードしたG HUBを導入して一応解決。もちろん設定はすべて消えてしまった。
  - バックアップ手段などは不明。再発したときのために取っておきたいが。

### あらかじめ準備しておけること

- 【重要】自動更新をオフにする（設定 > 自動更新を有効化 のチェックを外す）
- C:\Program Files\LGHUB のファイルをすべてどこかにコピーしておく

### 参考

- [アップデートしたはずが起動しなくなった(消えた)G HUBを復活させる | うおといひろば](https://uotoi.com/game/910/)
- [LogicoolのG hubがバグばかりでプロが使う製品にとても思えない件 | 経験知](https://keikenchi.com/ghub-bug-is-terrible)
- [【Logicool G HUB】起動しない時やデスクトップショートカットが消えた時の対処方法 | jpstreamer | ダレワカ](https://jpstreamer.com/streamingtrend/logicool-g-hub-trouble-shooting)

## SSD増設などでゲームの場所が変わるとプロファイルが適用されなくなる

- GHUB > デスクトップデフォルト > 移動したゲームを選択 > 設定 で 「カスタムパスを追加」
から移動先のゲームの位置を指定する

## Apex用設定

中クリックGはうまく動かないときがあるので、最近はGHUBでは設定せず「中クリック：戦術アビリティ」、「下ホイール：グレネード（実質G）」にしている。

![](https://github.com/nemusg/nemusg.com/wiki/images/ghub/ghub-apex1.png)
![](https://github.com/nemusg/nemusg.com/wiki/images/ghub/ghub-apex2.png)


## しばらく触ってないとスリープになり一時的にDPIが狂う問題

- [マウスのスリープ復帰時のG HUBの挙動への対処](https://r7kamura.com/articles/2022-01-16-ghub-dpi-after-sleep)
  - G502 LIGHTSPEED でもオンボードメモリモードを一瞬オンにすることで改善しました。