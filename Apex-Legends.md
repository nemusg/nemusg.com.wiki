# Apex Legends

## 覚えておきたいこと

- ジャンプマスターの飛び方
  - [ジャンプマスターをやってみよう - Apex Legends Wiki](https://apexlegends.swiki.jp/index.php?%E3%82%B8%E3%83%A3%E3%83%B3%E3%83%97%E3%83%9E%E3%82%B9%E3%82%BF%E3%83%BC%E3%82%92%E3%82%84%E3%81%A3%E3%81%A6%E3%81%BF%E3%82%88%E3%81%86)
  - 「550メートル前後の距離に速度147でまっすぐ降りる」でOK
  - より遠くに飛びたい場合は「速度130～140でウェーブ降り」
- 降りる場所
  - 物資のある場所に降りないと武器が取れない
  - https://value-kaden.com/apex-season3-kouka/
- 動画
  - [ジャンプマスターの最速＆最長降りを解説紹介！](https://www.youtube.com/watch?v=faMOdeh4y-A)

## 初心者向け

- ADSは初期設定が「クリック」だが「ホールド」のほうがいい
  - 打つのをやめて逃げる/隠れる動作が早くなるため
- FPS表示して60なり144が安定して出ているかを確認する
  - GeForce Experienceを使う：[GeForce Experience 3.0でフレームレート表示](https://denor.jp/geforce-experience-3-0%E3%81%A7%E3%83%95%E3%83%AC%E3%83%BC%E3%83%A0%E3%83%AC%E3%83%BC%E3%83%88%E8%A1%A8%E7%A4%BA)
  - Origin In-Gameを使う：[ApexLegends 等 Origin のゲームに FPS を表示する](https://loumo.jp/archives/20971)

## 軽量化

- discord > テーマ > ハードウェアアクセラレーション をオフ
  - https://twitter.com/hiyorin0988/status/1175362543897808897

- Origin In-Game 無効化
  - Origin > 左下ユーザー名 > アプリケーション設定 > ORIGIN IN-GAME
  - 「Origin In-Gameを有効にする」をオフにする

- NVIDIAコントロールパネル設定
  - [【パフォーマンス重視】NVIDIAコントロールパネルのおすすめ設定](https://game-ru.com/nvidia-controlpanel/)

## スキルレベルの確認

正確性はあまりない？

- https://dreamteam.gg/apex


## 起動オプション

```
-fullscreen -preload -noff +gfx_nvnUseLowLatency 1 -dev
```

- -novid 起動時のムービーなし（効果なし）
- -fullscreen フルスクリーンで起動
- -preload パフォーマンス向上？
- -nojoy ゲームパッドの入力オフ
- -noff ゲームパッドの振動オフ
- +miles_language english 音声だけ英語化
  - +miles_language japanese 日本語に戻す
- +gfx_nvnUseLowLatency 1 [NVIDIA Reflex](https://pc.watch.impress.co.jp/docs/news/1282578.html)
- -dev 起動時のムービーなし（2021年1月現在 効果あり）
- -numworkerthreads 4 2021年1月に頻発したフリーズ問題の解消法
- +fps_max 144 2021年1月に頻発したフリーズ問題の解消法（これ単品だとフリーズは起きてしまったので自分は書いてない）

### ゲームパッドを使う場合 -nojoy は書けない

- この設定を忘れていて、ロジクールのゲームパッドF710・F310がロビーでは少し動かせるがゲームを始めると全く動かせない問題にハマって大変だった。。
- -nojoy を書いていなければF710/F310どちらもApexでちゃんと動作します。本気でプレイするなら無線のF710はやや反応が悪いので向かない気もするけど。
- 明確に動作が軽くなったりはしないので何も書かないほうが良い。

参考

- https://nukkato.com/apex-launch-option/
- https://note.com/note_syow/n/n58c68ba5ce7f
- https://twitter.com/geronimo3o/status/1094977036165107712
- https://twitter.com/geronimo3o/status/1098858780903829504

## その他

### Game Security Violation (#00000018h) エラー

- サブアカウントをサブPCでログインしたまま強制終了、メインPCでサブアカウントでログインしようとしたら発生（したのが原因かもしれないし関係ないかもしれない）
- サブPC・メインPC共に再起動とOrigin再ログインで解消

### リングダメージ

1.5秒ごとに受けるダメージ
2021/16/からラウンド6が最終ラウンドになった

|ラウンド|2021/1/6|2020/11/13|シーズン7|シーズン6|
| --- | --- | --- | --- | --- |
|1|2％|2％|2％|2％|
|2|3％|3％|3％|5％|
|3|10％|10％|5％|10％|
|4|20％|20％|10％|20％|
|5|20％|20％|10％|20％|
|6|25％|25％|15％|25％|
|7||25％|15％|25％|
|8||25％|15％|25％|

- 10％：注射器・医療キット使用可能
- 20％：注射器使用可能

- 注射器：5秒で25％回復
- 医療キット：8秒
- フェニックスキット：10秒

- 蘇生されたときの体力は20％

#### 参考

- [【APEX】バトルパスのバグのお詫びとして本日から獲得経験値が2倍に！リングのダメージ変更も行われたぞ！ | エーペックスレジェンズ攻略速報まとめ＠エペ速](https://apexlegends-news.com/season7-battlepass-double-xp/)
- [【APEX】シーズン7のパッチノート内容まとめ「L-スターの大幅強化」「進化シールド、リングのダメージ数調整」など・他 | エーペックスレジェンズ攻略速報まとめ＠エペ速](https://apexlegends-news.com/season7-patch-note/)
- [【Apex legends】リングのパルスダメージの詳細「ラウンド4からは痛すぎる。」【Season7以降】](https://value-kaden.com/apex-legends-ring-damages/)
- [回復 - Apex Legends Wiki](https://apexlegends.swiki.jp/index.php?%E5%9B%9E%E5%BE%A9)
- [【速報】5ラウンド以降の『リング』が仕様変更｜Apex Legendsまとめ速報 - えぺタイムズ](https://apexlegends-leaksnews.com/ringsiyou/)
