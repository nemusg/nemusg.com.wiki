# 自作PCメモ

## データ用のHDD（D:）を交換する

全く同じHDDをバックアップ用に使用していたが、電源投入回数が2818回と44回で差が出てきたためバックアップ用と常用を交換することにした。

- [Backup](http://www2.biglobe.ne.jp/sota/backup.html)などを使って2つのHDDを全く同じ状態にする
  - robocopy でもいい [データドライブの入れ替え – admin note](https://admnote.paix.jp/2018/03/%E3%83%87%E3%83%BC%E3%82%BF%E3%83%89%E3%83%A9%E3%82%A4%E3%83%96%E3%81%AE%E5%85%A5%E3%82%8C%E6%9B%BF%E3%81%88/)
- コントロールパネル > 管理ツール > コンピューターの管理 > 記憶域 > ディスクの管理
  - D: を右クリック > ドライブ文字とパスの変更 > 変更 > B:（適当）
  - 新HDD を右クリック > ドライブ文字とパスの変更 > 変更 > D:
  - B: を右クリック > ドライブ文字とパスの変更 > 変更 > N:（適当）
  - Windowsを再起動

## HDD回復パーティションの削除

システムドライブにしていたパーティションを綺麗にするときに使用

- [Windows10 - 回復パーティションの削除（DiskPart） - PC設定のカルマ](https://pc-karuma.net/windows-10-delete-recovery-partition-diskpart/)
