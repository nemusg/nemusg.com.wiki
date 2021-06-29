# GoogleAnalytics

https://analytics.google.com/analytics/web/#/



## クリックを測定する

- [Googleアナリティクスで「ページ内でどのリンクがクリックされたか」を計測するための主要手法まとめ｜デジタルマーケティング専門コンサルティングのパワー・インタラクティブ](https://www.powerweb.co.jp/column/ga-linkclick.html)
  - 単純にクリックを測定するならイベントトラッキングが無難

### クリックのログが落ちない（2018年）

原因はGAタグが最新版なことでした。
新しいGAタグで動かす方法はないかは未検証。

NG(head内に記述)

```
<script async src="https://www.googletagmanager.com/gtag/js?id=UA-000000000-1"></script>
<script>
window.dataLayer = window.dataLayer || [];
function gtag(){dataLayer.push(arguments);}
gtag('js', new Date(`;
gtag('config', 'UA-000000000-1');
</script>
```

OK(body最後に記述)

```
<script>
(function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
(i[r].q=i[r].q||[]).push(arguments)},i[r].l=1#new Date();a=s.createElement(o),
m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
})(window,document,'script','//www.google-analytics.com/analytics.js','ga');
ga('create', 'UA-000000000-1', 'auto');
ga('send', 'pageview');
</script>
```

## Adsenseと連動（2017年）

Adsense関連で取得できる情報が増える

- [GoogleAdsense](https://www.google.com/adsense/)の管理画面＞アカウント設定＞Google アナリティクスとの統合の編集をクリック
- リンクをクリック。GoogleAnalyticsに遷移。
- プロパティとプロファイルを選択し、続行ボタンを押せば完了。
- データが表示されるまでに48時間必要。

## あとでみる

- [アクセス解析担当が必ずやってるGoogleAnalytics設定のまとめ【2018年版】 - Qiita](https://qiita.com/mr_word_wide/items/28cba0409675739e9917)
- [初心者の為のGoogleアナリティクスを図解で説明した完全マニュアル - 魂を揺さぶるヨ！](http://www.tamashii-yusaburuyo.work/entry/Google_Analytics%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)
