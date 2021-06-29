# Mac交換後にやること（2020年12月）

## メール

クラシックレイアウト（Becky風）の設定方法
- 表示設定を下記にする
- フォント（メッセージリストのフォント、メッセージのフォント）はHelvetica Light 14 / 12 とかおすすめ

![](https://github.com/nemusg/nemusg.com/wiki/images/macos/mail.png)

通知やDock表示を特定フォルダのみにする
- 特定フォルダのみ指定したスマートメールボックスを作る
- メール > 環境設定 > 一般 > 未開封のDockへの表示

![](https://github.com/nemusg/nemusg.com/wiki/images/macos/mailbox.png)

## 別ページで解説

- [[MacOS_Alfred]]
- [[MacOS_ColorPicker]]

## Clipy

https://clipy-app.com/

- クリップボードの履歴が残るようになる

## Cyberduck

https://cyberduck.io/

## Logicool Options

https://www.logicool.co.jp/ja-jp/product/options

ロジクールマウスM590用

- Scroll Reverser

https://pilotmoon.com/scrollreverser/

- マウスホイールのスクロール方向を逆にできる。
- OSの設定だけだとトラックパッドも逆になってしまうので、マウスだけ逆にしたい人向け。


## iStatMenus 5

https://bjango.com/mac/istatmenus/versionhistory/

- スマートなCPU使用率表示
- 地味にカレンダー表示が優秀

## Firefox

### 任意の検索エンジンを登録できるようにする

[参考](https://www.gigafree.net/internet/firefox/Search-Engines-Helper.html)

- [Search Engines Helper](https://addons.mozilla.org/ja/firefox/addon/search-engines-helper/) をインストールする
- add new search engines を選択

（例）リアルタイム検索

Search URL
```
https://search.yahoo.co.jp/realtime/search?p=%s
```
Search name
```
リアルタイム検索
```
Icon URL
```
https://is4-ssl.mzstatic.com/image/thumb/Purple123/v4/ed/99/ff/ed99ffe4-5fc6-be3b-fa41-1ed305a8440c/AppIcon-0-0-1x_U007emarketing-0-0-0-6-0-0-sRGB-0-0-0-GLES2_U002c0-512MB-85-220-0-0.png/246x0w.png
```

### ページ全体のスクリーンショットを撮れるようにする

- F12で開発者ツールを表示 > 「…」> 設定
- ページ全体のスクリーンショット作成 にチェックを入れる


## Adobe Creative Cloud

https://creativecloud.adobe.com/ja

//## DiffChecker
//https://www.diffchecker.com/

## GoogleDriveFile Stream

https://support.google.com/drive/answer/7329379

- G Suite利用など、共有しているファイルが多すぎるとMacがフリーズする原因となることがあったので今は使っていない。個人利用なら問題なさそう。

## Skitch
https://evernote.com/intl/jp/products/skitch

## Sketch
https://www.sketch.com/

## Soutrcetree
https://www.sourcetreeapp.com/

## Microsoft Edge

https://www.microsoft.com/ja-jp/edge

- Macにも対応してしまった

## App Store関連

### The Unarchiver

https://apps.apple.com/jp/app/the-unarchiver/id425424353?mt=12

### QREncoder

https://apps.apple.com/jp/app/qrencoder/id452695239?mt=12

### Numbers
https://www.apple.com/jp/numbers/


# カーネルパニックによくなる問題

- [Macでよくおきる問題（とその解決策）〜後編](https://www.lifehacker.jp/2013/06/130609mactroubleshoot.html)
  - カーネルパニックの解決方法
    - ログイン項目を最小限にへらす システム環境設定 > ユーザとグループ > ログイン項目
    - symantec endpoint protection などのアンチウィルスソフトが原因の可能性もある模様

- [Mac版 ドライブ ファイル ストリーム で不具合が出た際の対処方法](https://ischool.co.jp/2019-05-20-drive-file-stream-bug-fix/)
- [陰陽なブログ » MacにGoogle Drive File Streamいれたらフリーズみたいに遅くなった件の対処](https://blog.eumyang.net/2018/03/mac-google-drive-file-stream-eset/)
- [Googleドライブファイルストリームがフリーズしまくって使い物にならない原因はアンチウイルスソフトだった | 綺麗に死ぬITエンジニア](https://s8a.jp/google-drive-file-stream-freezes)
- [Mac版Googleドライブ ファイルストリームが問題が発生して停止するときの解決方法 – cmblog](https://masatoshihanai.com/troubleshooting-for-google-drive-file-stream-on-mac/)
  - Googleドライブファイルストリームで大量の共有ドライブがあるとフリーズの原因になったりもするので最近は導入非推奨にしている
