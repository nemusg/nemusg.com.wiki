# Windows10 の再インストール（2019年9月）

## 事前準備

### iTunesのバックアップ場所をC以外にする

- [iTunes 12 CドライブのiTunesフォルダを別ドライブへ移動! - My Network Knowledge](http://nw-knowledge.blogspot.com/2014/10/itunes12-datamigration-shiftkey.html)
- C:\Users\admin\Music\iTunes を D:\iTunes に全てコピーする
- Shiftを押しながらiTunesを起動し、「ライブラリを選択」 D:\iTunes\iTunes Library.itl を選択する

### Windows10のインストールメディアの作成

- [Windows 10 のダウンロード](https://www.microsoft.com/ja-jp/software-download/windows10)からダウンロードする
- （他の方法もあるが、）8GB以上の空き領域がある空のUSBメモリを使用する

### その他ソフトウェア

- 1password : 別デバイスでも同期ができることを確認する
- EmEditor Free : Program Files のコピーで一応動きそう [Setting/EmEditor)
- Firefox : Sync設定を確認しておく nemusugi@
- Google Chrome : 同期設定を確認しておく nemusugi@
- Google Photos Backup
- Google 日本語入力
- LINE
- Logicool ゲームソフトウェア
- Prepros
- SourceTree
- WinSCP
- WinMarge
- GRC

## 手順

### Microsoftアカウントに関連付けする

- [Windows 10 のライセンス認証を行う - Windows Help](https://support.microsoft.com/ja-jp/help/12440/windows-10-activate)
  - スタート > 設定 > 更新とセキュリティ > ライセンス認証 で「Windows は、Microsoft アカウントにリンクされたデジタル ライセンスによってライセンス認証されています」と表示されればOK
    - ローカルアカウントから切り替えようとしたら「[Microsoftアカウントに切り替える画面がすぐ消えてログインできない](https://answers.microsoft.com/ja-jp/windows/forum/all/microsoft%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3/3b58f679-019d-402b-b169-a8e703736043)」という問題に遭遇したが、自分の場合は別アカウントを作成することで解決した。
  - 念の為 [Microsoft アカウント](https://account.microsoft.com/?ref=MeControl)で今回関連付けしたPCの名前が出ていることを確認しておく。

### 新しい構成のPCにWindowsをインストール

- [Windows10ライセンスを別のPCに移す – システム管理メモ](http://www.lifewithunix.jp/notes/2019/04/07/try-to-move-a-win10-license-to-another-pc/)

### ライセンス認証できない問題

- Microsoftアカウントにさえ関連付けていれば問題ないと思っていたが、「Windows10を再度ライセンス認証する」>「アクティブ化」をクリックしても認証できない
 このデバイスで Windows を再度ライセンス認証することができません。後でもう一度やり直してください。
- カスタマーサポートに問い合わせたら解決
  - ファイル名を指示して実行 > slui 4 →何も起動しない→Windows7/8のアップグレード版ですか？はい
  - ファイル名を指示して実行 > slui 3 →「プロダクトキーの入力」画面になるのでWindows7のプロダクトキーを入力する→認証された！

### OSインストール済の旧SSDからも起動できない(BIOSの画面になる)

Windows10 では マザーボードなどを変えても OSは起動できるらしいが、全く起動せずBIOS画面になってしまう。

- BIOS で 「CSMの起動」を有効にすると解決

## インストール後

### ドライバ

- マザーボード PRIME H370-A
- ビデオカード NE51060015J9-1061D
  - GeForce Experience
- マウス
  - [Logitech Gaming Software ](https://support.logi.com/hc/ja/articles/360025298053-Logitech-Gaming-Software) より新しい [Logitech G HUB](https://download01.logi.com/web/ftp/pub/techsupport/gaming/lghub_installer.exe) のほうがよさそう
- ヘッドセット

### ソフトウェア

- Firefox
- MassiGra
- Discord
- Steam
- Dropbox
  - 保存先は D: に変更しておく
- Origin
- Lhaplus

### その他設定

- アンインストール
  - 3D ビューアー , Farm Heros Saga , Groove ミュージック , Microsoft OneDrive , Microsoft Solotaire Collection , Mixed Reality ポータル , Skype , Xbox Live , Xbox 本体コンパニオン
  - [【2019年最新】Windows10 不要アプリの削除で高速化・軽快化 | ノム犬式](https://nomuinu.net/win-app/)
- [Windows 10 タスクバーにクイック起動を表示する](https://www.tipsfound.com/windows10/06007)
  - タスクバーを右クリック > ツールバー > 新規ツールバー > shell:quick launch
  - 「Quick Launch」右クリック > 「ボタン名の表示」「タイトルの表示」のチェックを外す。
- 視覚効果などをオフにする
  - ファイル名を指定して実行 > sysdm.cpl > パフォーマンス「設定」
```
・アイコンの代わりに縮小版を表示する
・スクリーンフォントの影を滑らかにする
・デスクトップのアイコン名に影をつける
以外オフ
```

- バックアップ
  - [Windows10 - システムイメージの作成（バックアップ） - PC設定のカルマ](https://pc-karuma.net/windows-10-create-a-system-image-backup/)
  - コントロールパネル > バックアップと復元 (Windows7) > システムイメージの作成

### SSD容量対策

- Windowsバックアップの場所変更
  - スタート > 設定 > 更新とセキュリティ > バックアップ
- Firefox
  - ツール > オプション > ダウンロード「次のフォルダーに保存する」
  - about:config
    - browser.cache.disk.parent_directory を作成、値を「D:\Temp\Firefox」にする。既にある場合は値を変更する。

<!--
- GoogleChrome
  - 設定 > 詳細設定 > ダウンロード > 保存先「変更」
  - Chromeを終了し、キャッシュフォルダを削除する [Google Chrome のキャッシュの場所を移動する](https://www.tipsfound.com/chrome/01002)
（例）C:\Users\admin\AppData\Local\Google\Chrome\User Data\Default
  - コマンドプロンプトを管理者として実行する
 mklink /d "C:\Users\admin\AppData\Local\Google\Chrome\User Data\Default\Cache" "D:\Temp\Chrome"
が、「既に存在するファイルを作成することはできません。」エラーで設定できず...
-->

### ネットワークがすごく遅い？

- [test-ipv6.com](https://test-ipv6.com/index.html.ja_JP) でIPv6になっているか確認
- http://172.16.255.254/ 
- 結論、PUBGダウンロードしてるから遅いだけだった...
- 一応ネットワークプロファイルを変更しておく
  - 設定 > ネットワークとインターネット > イーサネット > ネットワーク : プライベートを選択
