# Search Engine Optimization

## 普段やっておくといいこと

- [GRC](http://seopro.jp/grc/)でキーワード順位を測定する
  - 編集＞調査項目の追加で、インデックス数・被リンク数の推移も記録できる
  - [【GRCに便利】Windows8.1のPC電源を自動起動＆シャットダウン | prodeza(プロデザ)](https://prodeza.net/seo/pc-on-off)
    - 「高速スタートアップを有効にする」をオフ
    - BIOS(ASUS) > Advanced Mode > 詳細 > APM > RTCによる電源ON を有効にする
    - RTCアラーム日時を設定する
    - タスクスケジューラから自動シャットダウンのタスクを作成
- [ウェブマスターツール](https://www.google.com/webmasters/tools/)で過去1年分のインデックス数は把握できる
  - Googleインデックス＞インデックスステータス

## SEOとは何なのか

- 上位表示されるにふさわしいサイトを、検索結果の適切な順位に表示させて流入数増加を期待する。
  - 上位表示にふさわしくないサイトが検索結果の上位に来るようにする施策ではない。
- SEOは時間は掛かるが、適切な頑張り方ができれば費用対効果はそこまで悪くない。
- 過度な効果を期待すると投げ出しがちになる。
  - 元のサイトの状態があまりにも悪ければ、少しの対策で劇的な効果出るというケースもある。（まったくインデックスされない等）

## SEOはどうやったら実施できるのか

- [Google でサイトを見つけやすくする - Search Console ヘルプ](https://support.google.com/webmasters/answer/9050677)
- メインキーワードを決める
- アクセス解析で数字（流入数）を取る、順位の調査を行う。（3ヵ月～2年分ぐらい）
- 効果測定に必要なので、なるべく流入数と順位を長期間残るようにしておく。（3年～5年分ぐらい）

## 検索からの流入数が分かるようにしておく
公開後の対策や施策の効果測定に必要
Google Search Console がGoogle経由のクリック数をかなり正確にレポートしてくれる
GoogleAnalyticsは他検索エンジンの流入数も分かるのでこちらも必要

## 最重要キーワードを決める
決めておいた方が順位測定（効果測定）がしやすい

- [Googleキーワードアドバイスツール](http://adwords.google.co.jp/o/Targeting/Explorer?__u=1000000000&__c=1000000000&ideaRequestType=KEYWORD_IDEAS)
- [Googleトレンド](http://www.google.co.jp/trends/)
メインキーワードを1～3個決めて、GRCで順位を測定する。（毎日）
http://seopro.jp/grc/

## META等
重要度なのは　titleとh1だけ
descriptionは　リザルトのテキストになるがしたくなければ要らない
keywordは基本要らない

## クロールされない、インデックスされない

sitemap.xmlはやってもいいけどトップから遷移できないような状態であれば

JavaScriptをオフにして全てのコンテンツが表示されればクロールされる。表示されなければクロールできない。というのが昔の常識だったが、
最近はAjaxのコンテンツもgooglebot対応しているらしい。
Googleのガイドラインは読んで置いた方がいい。

## 自分が管理しているサイトを検索結果から削除

### METAタグによるインデックス・キャッシュの拒否

```
 <meta name="robots" content="noindex, nofollow, noarchive">
```

- noindex：インデックスの拒否
- nofollow：ページ内のリンクからのクロールの拒否
- noarchive：キャッシュの拒否

### ウェブマスターツールによる削除申請

- [ページをキャッシュから削除する（Google）](http://support.google.com/webmasters/bin/answer.py?hl=ja&answer=1663660)

## 他人のサイトを検索結果から削除

削除する正当な理由がある場合は、申請することができます。

- [自分が所有していないサイトのコンテンツを削除する（Google）](https://support.google.com/websearch/troubleshooter/3111061?hl=ja&rd=1)
- [特定の情報やページを検索結果から削除したい（Yahoo!）](http://www.yahoo-help.jp/app/answers/detail/p/595/a_id/42699)


## 参考

- [世界一わかりやすいSEOの教科書｜マルーン｜note](https://note.mu/maroooooooooon/n/ned8ba77fc27d) ざっくりとした説明

## コンテンツをコピーされた

- [記事の7割をコピーしたページに対しGoogleに著作権侵害申立てしたらインデックス削除してくれた](http://www.jweb-seo.com/blog/wordpress/2013/01/28/4323)

## （重複リンク対策）同じ遷移先のリンクをなるべく1つにまとめる
DOCTYPE必須


```
/#RESET#/
div,p,img{margin:0;padding:0;}
/#ITEM#/
.item{position:relative;min-height:70px;padding:0 0 0 80px;}
.item .name img{position:absolute;top:0;left:0;width:70px;height:70px;}
```

```
<div class="item">
<p>ああああああ</p>
<p class="name"><a href="#"><img alt="ダミー" src="70x70.png">いいいい 評価:4点</a></p>
<p><span>9,999円</span>（税込）<a href="#">レビュー</a></p>
</div>
```

