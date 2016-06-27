## APIキー、ドメインの設定
* 利用可能ドメインは 任意の文字列　を設定
* keyはAPIキー
<br>
<br>

[jsサンプルアプリ](https://skyway.io/examples/videochat/)と通話テストをする場合
* APIキー： 5bea388b-3f95-4e1e-acb5-a34efdd0c480
* ドメイン： skyway.io

Swift
```swift
//APIキー、ドメインを設定
let option: SKWPeerOption = SKWPeerOption.init();
option.key = ""
option.domain = ""
```

Android
```java
// APIキー、ドメインを設定
PeerOption options = new PeerOption();
options.key = ""; // 各自で取得したAPIキーを設定
options.domain = "";
```

Objective-C
```obj-c
//APIキー、ドメインを設定
SKWPeerOption* option = [[SKWPeerOption alloc] init];
option.key = @"";
option.domain = @"";
```

## Peerオブジェクトの生成
* Peerクラスは、SkyWayが提供するシグナリングのためのクラス
* Peerオブジェクトを生成し、シグナリングサーバに接続する

Swift
```
// Peerオブジェクトのインスタンスを生成
_peer = SKWPeer.init(options: option);
```

java
```java
// Peerオブジェクトのインスタンスを生成
_peer = new Peer(context, options);
```

Objective-C
```obj-c
// Peerオブジェクトのインスタンスを生成
_peer = [[SKWPeer alloc] initWithOptions:option];
```


PeerOption/SKWPeerOptionはjsでのnew Peer時のoptionに対応

####その他のPeerOption
* key クラウド上のPeerServerを利用するためのAPIキーです。
* domain　SkyWayでの開発者登録時に指定したWebサーバのドメイン文字列を指定します。
* host サーバのホスト名です。デフォルトはskyway.ioとなります。
* port サーバのポート番号です。デフォルトは443番となります。
* path 自身のPeerServerが動作している場所のpathです。デフォルトは、'/'です。
* secure SSLを利用する場合は、YESにします。skyway.ioはSSLを利用するため、デフォルトは、YESです。
* turn SkyWayが提供するTURNサーバを利用する場合は、YESにします。デフォルトは、YESです。利用には別途申請が必要です。
* config STUN/TURNサーバ設定オブジェクトSKWIceConfigのNSArray*を設定します。デフォルトでは、SkyWayのSTUNサーバ(stun:stun.skyway.io:3478)が設定されています。尚、SkyWayが提供するTURNサーバを利用する場合は、TURNサーバについての記載は不要です。
* debug ログレベル

詳細はドキュメントを見てください。
* [Android:PeerOption](https://nttcom.github.io/skyway/docs/#Android-peeroption)
* [iOS:SKWPeerOption](https://nttcom.github.io/skyway/docs/#iOS-skwpeeroption)