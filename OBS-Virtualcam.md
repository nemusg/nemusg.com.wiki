[[AutoSplitHelper]]（以下Ash） の画面キャプチャ対象をOBSのプレビューウィンドウにしていると、配信フレームを見直したりプレビュー画面のサイズを誤って変更してしまったりした場合に設定しなおしになる可能性があるので、HDMIの映像を仮想カメラとして出力しておくと基本的にずれることがない。

[Ashのマニュアル](https://autosplithelper-firebase.web.app/docs/02install/)にも書いてあるが、OBS標準の仮想カメラだと配信全画面を出力してしまうので、[OBS Virtualcam](https://obsproject.com/forum/resources/obs-virtualcam.949/)を使用してHDMIの映像だけを仮想カメラとして出力するようにします。

1. OBS Virtualcamをインストールしたら、OBSを起動する
1. 既存の映像キャプチャデバイスのフィルタ＞エフェクトフィルタにVirtualCamを追加する（非表示でOK）
1. VirtualCamを選択して、Startをクリックする（OBS起動毎にやる必要あり）
1. Ash側でVirtual Captureの対象としてOBS-Cameraを選択する

![rapture_20220525005901](https://user-images.githubusercontent.com/13298452/170085894-98788839-f43d-4a90-bf37-7ab02f971eb6.png)

だいたい、[daradarach](https://www.twitch.tv/daradarach)に教わりました。