## PaperCut MF (Mac版) のアンインストール

PaperCut（別名 `PCClient` ）はレンタルオフィスで使われている共有プリンターを利用するためのクライアント。
もう使わないのでアンインストールしたいが、アプリを消しても消えたことにならず非常に厄介。

### 困ること

- 非対象なネットワークにいるとPCを起動するたびにエラーを出す
```
サーバへの接続に失敗しました: Unable to establish connection with the server: print.xxxxxx.com
```
- [アクティビティモニタ](https://support.apple.com/ja-jp/HT201464)でプロセスを見ると `UserClient` もしくは `PCClient` という名前が残っている
- メニューバーにアイコンが残る

## 対策1: スタートアップから削除

`システム環境設定` > `ユーザとグループ` > `ログイン項目` から `PCClient` 
を削除すれば、PC起動後に毎回エラーを出される状態は解決。
これで、プロセスに `PCClient` が常に残っている状況ではなくなる。

## 対策2: 更に綺麗に消すには

アンインストールについてのドキュメントがあったのでターミナルで下記を入力しました。
上手く行ったのかはよく分からず……

[How to Uninstall the PaperCut User Client | PaperCut](https://www.papercut.com/kb/Main/UninstallingPaperCutUserClient)

```
launchctl unload /Library/LaunchAgents/com.papercut.client.plist
sudo rm /Library/LaunchAgents/com.papercut.client.plist
sudo defaults delete com.apple.loginwindow LoginHook
```