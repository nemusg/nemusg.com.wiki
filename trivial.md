# チラシの裏・ページを作るほどでもないこと

## 2013/12/25 Firefoxのinput disabled で背景色がグレーになったりならなかったりする

- windowsのクラシックモードだとグレーになるが、標準テーマだとグレーにならない。
- 確実にグレーにしたければCSSが必要。:disabled


## 2013/04 Yahoo!JAPANのメールマガジンの一括解除・登録

[http://osusume.yahoo.co.jp/) にアクセスする

## 2011/11 画像のサイズをウィンドウサイズに合わせて可変させる

例 [ビッダーズ](http://bidders.jp/)

```
<img src="http://www.bidders.co.jp/image/20071016/bidders_logo.gif" width="100%">
<img src="http://www.bidders.co.jp/image/20071016/bidders_logo.gif" width="100%" alt="bidders">
```

## 2011/10 SkypeにEasybitsGOをインストールされるとUserAgentに変更が加えられてしまう

ちゃんと拒否すればインストールされない。
確認ダイアログの右上の×を押したらインストールされてしまった。

UserAgent確認用 http://www.ugtop.com/spill.shtml

```
Mozilla/4.0 (compatible; MSIE 8.0; Windows NT 5.1; Trident/4.0; EasyBits GO v1.0; .NET CLR 1.0.3705; .NET CLR 2.0.50727; .NET CLR 3.0.04506.30; .NET CLR 3.0.04506.648; .NET CLR 3.0.4506.2152; .NET CLR 3.5.30729; .NET CLR 1.1.4322; Media Center PC 4.0; .NET4.0C; .NET4.0E)
```

IEでアクセスした場合、「EasyBits GO v1.0;」が追記されている。

### 削除方法（WindowsXP）

プログラムの追加と削除から削除後、下記のファイルを削除。

```
C:\Documents and Settings\All Users\Application Data\Easybits GO\
C:\Documents and Settings\アカウント名\スタート メニュー\プログラム\ゲームで遊ぶ (EasyBits GO)
C:\WINDOWS\Prefetch\EASYBITSGO.EXE-364DAFD6.pf
```

Easybits GOを削除してもUserAgentに追記された文字列は消えない……。

## TwitterTweet表示（旧）

多分そろそろ廃止されるやつ

- Twitter公式でテキストのブログパーツ（ウィジェット）を公開していた頃の[blogger.js](http://twitter.com/javascripts/blogger.js)を少し改造したもの（公式RT部分）
- 公式RTが最新ツイートの場合、jsonファイルの中身が空になってしまうので対応は難しそう

HTML

```
<span id="twitter_update_list">ここに最新ツイートが表示されます</span>
<script type="text/javascript" src="blogger.js"></script>
<script type="text/javascript" src="http://twitter.com/statuses/user_timeline/★Twitterアカウント名★.json?callback=twitterCallback2&amp;count=1"></script>
```

JS

```
function twitterCallback2(twitters) {
	if (twitters.length !== 0){
		var statusHTML = [];
		for (var i=0; i<twitters.length; i++){
				var username = twitters[i].user.screen_name;
				var status = twitters[i].text.replace(/(https?\:\/\/[^"\s\<\>]#[^.,;'">\:\s\<\>\)\]\!])/g, function(url) {
						return '<a href="'+url+'">'+url+'</a>';
				}).replace(/\B@([_a-zA-Z0-9]+)/ig, function(reply) {
						return  reply.charAt(0)+'<a href="http://twitter.com/'+reply.substring(1)+'">'+reply.substring(1)+'</a>';
				});
				statusHTML.push(status);
		}
		document.getElementById('twitter_update_list').innerHTML = statusHTML.join(`);
		return;
	}
	document.getElementById('twitter_update_list').innerHTML = "公式RTなので表示できません";
 return;
}
```

## HTTP

- [ヘッダ HTTP入門（とほほのWWW入門）](http://www.tohoho-web.com/ex/http.htm#headers)
- Firefox でHTTPヘッダーを見る
  - Live HTTP Headersをインストールする
- Google Chrome でHTTPヘッダーを見る
アドレスバーから
 chrome://net-internals/
を開くだけ。「Events」から閲覧できます。

またはF12を押してデベロッパーツールを表示させて、「Network」を選択しても閲覧できます。
