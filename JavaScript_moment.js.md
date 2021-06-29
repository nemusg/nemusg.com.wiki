# moment.js

- 日時計算のライブラリ。
- 日時のフォーマットが楽に設定できる。多言語にも対応してる。
- https://momentjs.com/


## localeファイルについて

- 2.10.5以降は言語ごとに別ファイルになっているので必要なものだけ読み込ませることができる。
- それ以前は全言語1ファイルにまとめている。不要箇所を削っちゃっても動くけど。
- https://cdnjs.com/libraries/moment.js/2.10.5

## 今月1日から何日経過しているか

```
 const firstday = moment().set('date',1);
 const days = moment().diff(firstday,'day');
```

`fromNow()`も使えそうだが、`20 days ago`とかじゃなくて`29`と返ってきて欲しかったので`diff()`を使った。

- https://momentjs.com/docs/#/displaying/fromnow/
- https://momentjs.com/docs/#/displaying/difference/

## 参考

- [日付処理が楽になる！Moment.jsの使い方@Qiita](https://qiita.com/kyota/items/806da61fb8fffa34b695)
- [Moment.js入門 #13 日時の差を計算してみよう@ドットインストール](https://dotinstall.com/lessons/basic_momentjs/46313)
