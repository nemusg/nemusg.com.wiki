# ブラウザ別UA（UserAgent）の変更方法


IE・Firefox・GoogleChromeのUA（UserAgent）の変更方法について。サイトによってはUA偽装によってスマホや携帯専用サイトがPCで見れるようになります。現在のブラウザのUAは[確認くん](http://www.ugtop.com/spill.shtml)などで調べることができます。（確認くんで言う「ブラウザーとOS」の項目）

## Firefox QuantumのUA変更

- 標準でUAを変更できるようになっています。
  - ツール＞ウェブ開発＞レスポンシブデザインモード を選択して端末を選択すると画面サイズも変更できるので便利です。
- アドオンを使う場合は[User-Agent Switcher](https://addons.mozilla.org/ja/firefox/addon/user-agent-switcher-revived/)などがあります。

## Firefox（バージョン56以下）のUA変更

[User Agent Switcher](https://addons.mozilla.org/ja/firefox/addon/user-agent-switcher/)インストール後、メニューバーの「ツール」＞「Default User Agent」でUAの変更や編集ができます。[UserAgentSwitcher用XML](http://seo-engineer.info/archives/useragent.html#uas_xml)をインポートすると選択できるUAが増えます。

## GoogleChromeのUA変更

### デベロッパーツールから変更（GoogleChrome 32から）

F12で表示できるデベロッパーツールの右下の「Show console.」の「Emulation」タブをクリックし、「Emulate」をクリックすることでUserAgentが変更できる。「Reset」で解除。

### 起動オプションの変更

Chromeのショートカットにパラメータ（起動オプション）を付けることで変更可能。

- [起動オプション - Google Chrome まとめWiki](http://chrome.half-moon.org/43.html#obcd30eb)

## IEのUA変更

### IE9以降

- F12で表示される開発者ツールから変更可能です。

### IE8以下

- [UserAgent書き換え君](http://www.vector.co.jp/soft/winnt/net/se469347.html)を使用する。（Windows7での動作未確認）
- レジストリを編集する。[InternetExplorerのUserAgent文字列を変更するには？](http://homepage2.nifty.com/winfaq/c/ietips.html#237)

## UA一覧

- [スマートフォンUSERAGENT一覧+モバイル版クローラ - カグア！](http://www.kagua.biz/android/ualist.html)
- [userAgent（ユーザーエージェント一覧）](http://www.openspc2.org/userAgent/)

### UserAgentSwitcher用XML

- [User Agent Switcher用XML - 我流天性 がらくた屋](http://blog.cgfm.jp/garyu/archives/2357)
  - 2011年更新、各ブラウザ＆mova系端末～iPhone4（iOS4）まで
- [UserAgentSwitcherにUserAgentを一括登録可能なXMLファイル - Web Persons](http://webpersons.jp/tips/2008/08/user-agent-switcher-import.html)
  - 2008年更新、IE5.5～IE7・モバイル端末など

### 各キャリアが公開しているユーザーエージェント情報

- [NTTドコモ ユーザエージェント](https://www.nttdocomo.co.jp/service/developer/make/content/browser/html/useragent/) 携帯のみ
- [KDDI au ユーザーエージェント](http://www.au.kddi.com/developer/android/kishu/ua/)
- [ソフトバンク ユーザーエージェント](http://creation.mb.softbank.jp/mc/tech/tech_web/web_useragent.html)
