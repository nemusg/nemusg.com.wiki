# 負荷テスト

高負荷をかけることでサーバーのパフォーマンスをテストする。
共有サーバーなど、既にリリースされているサーバーには実施できない。
障害が起こる＆攻撃と誤解されるリスクもある上に、通常のアクセスと混在してテストにならないため。

## ab(Apache Bench)

```
ab -n 1000 -c 20 http://example/
```

`-n` はリクエストの総数
`-c` は同時リクエスト数
なのでこれは20並列で合計1000リクエストするという意味になる

チェック後は下記を確認する

- Failed requests：0以外だと負荷に耐えられていないということになる
- Requests per second：1行で何リクエスト処理できるか。10〜100よりも低いと結構問題かも？
- Time per request(mean, across all concurrent requests)：1リクエストあたりの処理時間
- [Apache Benchでサクッと性能テスト - Qiita](https://qiita.com/flexfirm/items/ac5a2f53cfa933a37192)
- [Webサーバー向けのベンチマークツールを使ってみよう（前編）](https://knowledge.sakura.ad.jp/7175/)

### ab: invalid URL

- URLの末尾にスラッシュがないとエラーになる？
