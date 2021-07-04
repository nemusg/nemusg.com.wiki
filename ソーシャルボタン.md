# ソーシャルボタン

## Facebookのlikeボタンのall.jsを2015年5月までに修正しないといけない件

```
all.js#xfbml=1
```

を

```
sdk.js#xfbml=1&version=v2.0
```

に置き換える。

- [いいね！ボタンは新しいコードに書き換えないと2015年5月以降動かなくなります](http://web-tan.forum.impressrd.jp/e/2014/11/11/18639)

## URLにパラメータ（?xxxx）が付くと別ページとして扱われてしまう

- 「Use the page URL」にしているから。
  - data-url属性（data-url="http://www..."）でURLを明示的にすれば解決

## 軽量化など

- [オリジナルの自作画像で各SNSのシェア系ボタンを実装する方法](http://smkn.xsrv.jp/blog/2012/02/way-of-link-to-google-plus-with-origin-image/)

## ソーシャルボタンの重さの比較（2012）

ソーシャルボタンは便利ですが見た目より重いので、置きすぎには注意したいです。

知らないうちにサービスが終了していたりするとエラーの原因になったり、設置するサイトによっては利用規約に問題があったりして面倒だったりします。

今回は表示速度をGoogleChromeのNetworkタブで比較しました。数字は環境によって異なると思うので参考程度に。（RequestとSizeは比較用のnone.htmlとの差。Timeはそのまま書いてます。）

|ソーシャルボタン|Request|Size|Time|設置例|
|無し（比較用）|0|0KB|0.2秒|[none](http://seo-engineer.info/docs/social_button_speed/none.html)|
|Twitterボタン|6|39KB |2.05秒|[twitter_tweet](http://seo-engineer.info/docs/social_button_speed/twitter_tweet.html)|
|Facebookいいね！ボタン|10|112KB|2.44秒|[facebook_like](http://seo-engineer.info/docs/social_button_speed/facebook_like.html)|
|Google+1ボタン|7|53KB|1.17秒|[google_plus](http://seo-engineer.info/docs/social_button_speed/google_plus.html)|
|はてなブックマークボタン|9|37KB|0.88秒|[hatena_bookmark](http://seo-engineer.info/docs/social_button_speed/hatena_bookmark.html)|
|Grow!ボタン|7|122KB|1.70秒|[grow](http://seo-engineer.info/docs/social_button_speed/grow.html)|
|4つまとめて|30|296KB|3.48秒|[socialbutton](http://seo-engineer.info/docs/social_button_speed/socialbutton.html)|
|4つまとめて（Jquery版）|28|361KB|3.53秒|[jquery_socialbutton](http://seo-engineer.info/docs/social_button_speed/jquery_socialbutton.html)|
|4つまとめて（ShareThis）|22|247KB|1.72秒|[sharethis](http://seo-engineer.info/docs/social_button_speed/sharethis.html)|
|LINEで送る|1|3KB|0.2秒|[line](http://seo-engineer.info/docs/social_button_speed/line.html)|

### Twitterボタン

- [Twitterボタンの設置](https://twitter.com/about/resources/buttons#tweet)
- [ボタン以外のウィジェット](https://twitter.com/about/resources/widgets)
- [twitter ツイートボタンを表示する（DoboWiki）](http://wiki.dobon.net/index.php?ShareButton%2FTweet)

個人的にやっとこれだけは便利だと思えてきました。スマートフォンでニュースサイトなどを見たときに設置されていると嬉しいです。ボタンの装飾にCSS3が使われているので、IEでは角丸になりません。

ツイート数を表示させなくてもいいのであれば、リンクだけでボタンの設置も可能です。

- [このページをつぶやく](http://twitter.com/intent/tweet?text=Message&url=http://seo-engineer.info/)

これだと表示速度は格段に速いです。

- [公式な方法に準拠して、WordPressにtwitterボタンをカスタマイズして挿入する方法 （体が硬いどっとこむ）](http://karadagakatai.com/2011/05/24/222)
- [[Twitter] 外部サイトから投稿する「statusパラメーター」の仕様変更（自由が丘で働くWeb屋のブログ）](http://blog.diginnovation.com/archives/1042/)

### Facebookいいね！ボタン

- [Like Button](http://developers.facebook.com/docs/reference/plugins/like/)
- [サイトに設置した「いいね!」の押され具合をデータで解析する方法](http://web-tan.forum.impressrd.jp/e/2011/02/01/9647)

「Show Faces」がtrueになっているとIE6などでは縦長に表示されたりします。 data-widthが無視される？幅に余裕が無い場所に表示させるときは注意。
Google+1ボタン

- [+1 をウェブサイトに表示](http://www.google.com/intl/ja/webmasters/+1/button/index.html)
- [Google +1 ボタンのサイト運営者向けポリシー](http://www.google.com/intl/ja/webmasters/+1/button/policy.html)

IE6・7では表示されない。

### はてなブックマークボタン

- [はてなブックマークボタンの作成・設置について](http://b.hatena.ne.jp/guide/bbutton)
- [はてなスターをブログに設置するには](http://developer.hatena.ne.jp/ja/documents/star/misc/hatenastarjs)

### Grow!ボタン（サービス終了）

2012年1月に使えるようになったサービス。設置にはアカウントの取得が必要。IE6・7ではScriptエラー。

### 4つまとめて

Twitterボタン、Facebookいいね！ボタン、Google+1ボタン、はてなブックマークボタンをまとめて表示しただけ。

### 4つまとめて（Jquery版）

- [Google+1/Twitter/facebookいいね!/facebook Share/mixiチェック/mixiイイネ!/GREEいいね/Evernote/はてブのボタンを超カンタンに作れる jQuery.socialbutton プラグインを作ったよ](http://itra.jp/jquery_socialbutton_plugin/)
速度的にはjquery-1.7.1.min.jsが91KBなのでそれが増えただけでした。設置はしやすいですが配布元が消えかかっているので対応サービスに変更があったときにどうなるか……。

### 4つまとめて（ShareThis）

- [ShareThis](http://sharethis.com/)
それぞれ呼び出すよりもこちらのほうが軽くて設置が楽です。ShareThisは今のところは広告なども出ないのでいいですね。サイトは英語ですがアカウント作成・設置はそんなに難しくないし、日本語のページに設置するのは特に問題無いようです。ただしdisplayText属性に日本語を使うと、IEでマウスオンしたときに少し変になるかもしれません。

ただ、数字的に軽くても表示には時間がかかっている印象があるので、CSSでpositionを使うか表示する箇所の高さをCSSで固定（例えばheight:18px）してあげたほうが、ページを表示する過程でコンテンツ部分がガタガタしないです。（これはどの設置方法でも同じですね。）

### LINEで送る

- [設置方法｜LINEで送るボタン](http://media.line.naver.jp/howto/ja/)

ただのimgタグなので軽い。
