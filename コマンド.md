

# Linuxのコマンドとか


## ファイルのコピー

### cp

seo-engineer.infoをコピーしてseo-engineer.info.140803を作成したい場合

```
cp -Rp seo-engineer.info seo-engineer.info.140803
```

### rsync

特定のフォルダなどを除外したcpをしたい場合rsyncのが楽らしい

```
$ rsync [オプション] コピー元 コピー先
```

（例）seo-engineer.infoをコピーしたいが、seo-engineer.info/cache/ だけ除外したい場合

```
rsync -a seo-engineer.info/ seo-engineer.info.140803/ --exclude "/cache/"
```

- [rsync でよく使うオプション](http://takuya-1st.hatenablog.jp/entry/20110217/1297941165)
- [はじめてrsyncを使う方が知っておきたい6つのルール](http://www.itmedia.co.jp/enterprise/articles/0804/21/news013.html)
