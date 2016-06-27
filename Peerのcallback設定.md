* コールバック処理を、OnCallback()に記述する
* Peer.on()で上記のコールバックを登録する
  - 第一引数にイベント種別を登録（ERROR,OPENなど）
* OPEN: peer idをログに出力、画面上のViewに表示
* ERROR: エラーメッセージをログに出力
* CALL: answerを返して、MediaConnectionのオブジェクトにcallbackを設定（中身は次項）

Swift
```swift

// コールバックを登録(OPEN)
    _peer?.on(SKWPeerEventEnum.PEER_EVENT_OPEN,callback:{ (obj: NSObject!) -> Void in
        self._id = obj as? String
        dispatch_async(dispatch_get_main_queue(), { //UI変更のため、mainthreadで実行
            self.idLabel.text = "your ID: \n\(self._id!)"
        })
    })

//コールバックを登録（CALL)
_peer?.on(SKWPeerEventEnum.PEER_EVENT_CALL, callback: { (obj:NSObject!) -> Void in
    self._mediaConnection = obj as? SKWMediaConnection
    self._mediaConnection?.answer(self._msLocal);
    self.setMediaCallbacks(self._mediaConnection!)
    self._bEstablished = true
    self.updateUI()//（実装済み）ボタン・textViewの表記の変更
})

//コールバックを登録（ERROR)
    _peer?.on(SKWPeerEventEnum.PEER_EVENT_ERROR,callback:{ (obj: NSObject!) -> Void in
        let error:SKWPeerError = obj as! SKWPeerError
        print("\(error)")
    })

```

java
```java
// コールバックを登録(OPEN)
_peer.on(Peer.PeerEventEnum.OPEN, new OnCallback() {
  @Override
  public void onCallback(Object object) {
    _id = (String) object;
    _handler.post(new Runnable() { //UI変更のため、mainthreadで実行
      @Override
      public void run() {
        // 自分のIDを表示
        TextView tv = (TextView) findViewById(R.id.tvOwnId);
        tv.setText(_id);
        tv.invalidate();//viewの再描写
      }
    });
  }
});

_peer.on(Peer.PeerEventEnum.CALL, new OnCallback(){
  @Override
  public void onCallback(Object object){
    _media = (MediaConnection) object;
    _media.answer(_msLocal);
    setMediaCallback(_media);
    _bEstablished = true;
    updateUI(); //（実装済み）ボタン・textViewの表記の変更
  }
});

// コールバックを登録(ERROR)
_peer.on(Peer.PeerEventEnum.ERROR, new OnCallback() {
  @Override
  public void onCallback(Object object) {
    PeerError error = (PeerError) object;
    Log.d(TAG, "[On/Error]" + error);
  }
});


```

Objective-C
```obj-c
// コールバックを登録(OPEN)
[_peer on:SKW_PEER_EVENT_OPEN callback:^(NSObject* obj)
  {
      _id = (NSString *)obj;
      dispatch_async(dispatch_get_main_queue(), ^{ //UI変更のため、mainthreadで実行
         UILabel* lbl = (UILabel*)[self.view viewWithTag:TAG_ID];
  　　　　　　　   [lbl setText:[NSString stringWithFormat:@"your ID: \n%@", _id]];
      });
}];

//コールバックを登録（CALL)
[_peer on:SKW_PEER_EVENT_CALL callback:^(NSObject* obj)
 {
     _mediaConnection = (SKWMediaConnection *)obj;
     [_mediaConnection answer:_msLocal];
     [self setMediaCallbacks:_mediaConnection];
     _bEstablished = YES;
     [self updateUI];//（実装済み）ボタン・textViewの表記の変更
 }];

//コールバックを登録（ERROR)
    [_peer on:SKW_PEER_EVENT_ERROR callback:^(NSObject* obj)
     {
         SKWPeerError* error = (SKWPeerError*)obj;
         NSLog(@"%@",error);
     }];


```
