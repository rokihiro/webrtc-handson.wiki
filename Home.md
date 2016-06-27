## WebRTC/SkyWayハンズオン for Android/iOS
このハンズオンでは、NTTコミュニケーションズが提供するWebRTCプラットフォーム「SkyWay」のAndroid/iOS向けSDKの基本機能を利用して、シンプルなビデオチャットアプリを作成することで、SkyWay SDKの使い方について理解を深めます。

作成するアプリは、現在サーバに接続されている相手の一覧から、チャットしたい相手を選んで1対1のビデオチャット、またはテキストチャットを行います。


![ビデオチャット](https://github.com/tsu-takahashi/webrtc-handson/wiki/img/video-chat.png)

### SkyWay開発ドキュメント（参考）
http://nttcom.github.io/skyway/docs/


##事前準備
```
$ git clone https://github.com/rokihiro/webrtc-handson.git
Cloning into 'webrtc-handson'...
remote: Counting objects: 369, done.
remote: Total 369 (delta 0), reused 0 (delta 0), pack-reused 369
Receiving objects: 100% (369/369), 35.93 MiB | 1.95 MiB/s, done.
Resolving deltas: 100% (140/140), done.
Checking connectivity... done.

$ cd webrtc-handson/
$ cd training/
$ ls
android   ios_objc  ios_swift
```
３つの中から利用する言語、OSを選択して開いてください
android:Android Studio
iOS:Xcode 

##作成アプリ概要
![ビデオチャット](https://github.com/tsu-takahashi/webrtc-handson/wiki/img/step2.png)
![ビデオチャット](https://github.com/tsu-takahashi/webrtc-handson/wiki/img/step3.png)