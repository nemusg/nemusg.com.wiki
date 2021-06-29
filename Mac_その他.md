# MacのTips

## Finderを使わずにファイルをコピーする

```
一部のデータを読み込めないか書き込めないため、操作を完了できません。
（エラーコード-36）
```

ファイルサーバーに対してFinderを使った大きなファイル（または大量のファイル）のコピーは失敗することが多い。
ターミナルからコマンドを使ったほうがエラーが起きることが少ない。

```
ファイルサーバーからローカルにコピー
 cp -vrn /Volumes/home/nemusg/2018_出向前 /Users/nemusg/Desktop/
ローカルからファイルサーバーにコピー
 cp -vrn /Users/nemusg/Desktop/2018_出向前 /Volumes/home/nemusg/
```

vrn は(v)進捗を表示する・(r)サブディレクトリ含む・(n)上書きなしなので必要に応じてnを取る

参考：[Macで簡単に大量のデータをコピーする方法](http://d2inc.jp/how-to-copy-a-simple-large-quantities-of-data-in-a-mac/)


## ​ファイルを圧縮する

http://nanapi.jp/76756/

```
 zip -e 圧縮後のファイル 圧縮するファイル
 zip -e 20141212_FILES.zip 20141212_FILES.pptx
```

## Mac OS X でマウスの速度を速くする

```
 defaults write "Apple Global Domain" com.apple.mouse.scaling 2.4
```

- http://bowz.info/783
- 要再起動またはログアウト
- 1.7がデフォルト

​
## 仮想デスクトップの順番が勝手に並び変わるのをやめたい

- Mission Control
- 「最新の使用状況に基づいて操作スペースを自動的に並べ替える」のチェックを外す

http://yuhnote.com/2012/01/05/lion-spaces/

## マウスポインタが飛ぶ問題（2015年）

結構悩まされていたが、Mac交換したりして再現しなくなってしまった。
一番効果的だったのは接続しているケーブルを全部抜くこと。外部ディスプレイ出力していると飛びやすい気がする。

- [macでマウスポインターが勝手に動いたり動きがおかしい時に確認する事 - 文系プログラマによるTIPSブログ](http://treeapps.hatenablog.com/entry/2014/05/19/011647)
- [MacのMagic TrackPadを使っていて、マウスポインタが飛んでしまう対応 - Still life](http://yuitang.hatenablog.com/entry/2014/08/11/203339)
- [MacをWiFiアクセスポイントとして使う方法 ｜Mac - 週刊アスキー](http://weekly.ascii.jp/elem/000/000/136/136392/)

- FlexScanの問題だったかもしれない
  - [アップル社の一部Macのmini DisplayPort接続時に、マウスポインタが飛ぶ現象について](http://www.eizo.co.jp/support/compati/monitor/update/dpfw/)
​
