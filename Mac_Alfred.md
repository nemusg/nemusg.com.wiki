# Alfred2 (v2.5.1)

使わないと怒られるまであるので、導入。

## 準備

- [Alfred App](http://www.alfredapp.com/) からインストール
- Preferences > General の alfred Hotkey は alt + space が押しにくい場合 command ダブルタップなどに変更するといいかも。
- Preferences > General の Whre are you は `Japan` にしておかないとWeb Searchが英語になるので設定しておく
- Preferences > Advanced の App Matching を `Full fuzzy match from word boundary` にすると曖昧検索が有効になる
- 有料のPowerpackを導入しているとFile Navigation、File Actionなどが使えるようになるが無料版だけでもかなり多機能

### Default Results

- キーワードを入れずに検索した場合の設定
- Folders,TextFiles,Images にチェックを入れるとファイルやフォルダが検索しやすい

### Web Search

- 使わなさそうなものは無効にする
  - google , translate などは強力なのであると便利
- Add Custom Search から独自の検索クエリを追加できる
  - たとえばロハコ検索を追加する場合
```
Search URL : https://lohaco.jp/ksearch/?searchWord={query}
Title : ロハコ
Keyword : lohaco
```

## 使い方（できること）

`alt + space` でAlfredウィンドウ表示

- ↑キーで過去のキーワードを表示
- アプリを起動（例）firefox , colors.app , filemerge
- ファイル・フォルダ検索してFinderで表示（例）`find` hoge
- 電卓とその結果をクリップボードにコピー（例）1+1
- 辞書（例）`define` たまねぎ
- 英単語検索（例）`spell` goo
- その他システム系（例）`lock`でロック、`shutdown`でシャットダウン、`quitall`で全アプリ終了など

<!-- ctrl + space でSpotlight検索-->

## 参考

- [Alfred の無料版でつかえる機能の使い方と設定](http://tukaikta.blog135.fc2.com/blog-entry-162.html)
