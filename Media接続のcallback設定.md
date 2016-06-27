## MediaConnectionのコールバック設定
* 映像を受信した場合(STREAM)、映像をUIに表示
* コネクションが切断された場合、映像を削除

Swift
```swift
func setMediaCallbacks(media:SKWMediaConnection){
    
    //コールバックを登録（Stream）
    media .on(SKWMediaConnectionEventEnum.MEDIACONNECTION_EVENT_STREAM, callback: { (obj:NSObject!) -> Void in
        self._msRemote = obj as? SKWMediaStream
        
        dispatch_async(dispatch_get_main_queue(), { () -> Void in
            let remoteVideoView:SKWVideo = self.view.viewWithTag(ViewTag.TAG_REMOTE_VIDEO.hashValue) as! SKWVideo
            remoteVideoView.hidden = false
            remoteVideoView.addSrc(self._msRemote, track: 0)
        })
    })
    
    //コールバックを登録（Close）
    media .on(SKWMediaConnectionEventEnum.MEDIACONNECTION_EVENT_CLOSE, callback: { (obj:NSObject!) -> Void in
        self._msRemote = obj as? SKWMediaStream
        
        dispatch_async(dispatch_get_main_queue(), { () -> Void in
            let remoteVideoView:SKWVideo = self.view.viewWithTag(ViewTag.TAG_REMOTE_VIDEO.hashValue) as! SKWVideo
            remoteVideoView.removeSrc(self._msRemote, track: 0)
            self._msRemote = nil
            self._mediaConnection = nil
            self._bEstablished = false
            remoteVideoView.hidden = true
        })
        self.updateUI()
    })
}
```

Java
```java
private void setMediaCallback(MediaConnection media){
  // コールバックを登録(STREAM)
  media.on(MediaConnection.MediaEventEnum.STREAM, new OnCallback() {
    @Override
    public void onCallback(Object object) {
      _msRemote = (MediaStream) object;
      Canvas canvas = (Canvas) findViewById(R.id.svPrimary);
      canvas.addSrc(_msRemote, 0);
    }
  });

  // コールバックを登録(CLOSE)
  media.on(MediaConnection.MediaEventEnum.CLOSE, new OnCallback() {
    @Override
    public void onCallback(Object object) {
      Canvas canvas = (Canvas) findViewById(R.id.svPrimary);
      canvas.removeSrc(_msRemote, 0);
      _msRemote = null;
      _media = null;
      _bEstablished = false;
      updateUI();
    }
  });
}
```

Objective-C
```obj-c
- (void)setMediaCallbacks:(SKWMediaConnection *)media
{
    // コールバックを登録（Stream）
    [media on:SKW_MEDIACONNECTION_EVENT_STREAM callback:^(NSObject* obj)
     {
         _msRemote = (SKWMediaStream *)obj;
         
         dispatch_async(dispatch_get_main_queue(), ^
                        {
                            SKWVideo* vwRemote = (SKWVideo *)[self.view viewWithTag:TAG_REMOTE_VIDEO];
                            [vwRemote setHidden:NO];
                            [vwRemote addSrc:_msRemote track:0];
                        });
     }];
    
    // コールバックを登録（Close）
    [media on:SKW_MEDIACONNECTION_EVENT_CLOSE callback:^(NSObject* obj)
     {
        
         dispatch_async(dispatch_get_main_queue(), ^{
             
              //Viewから削除
             SKWVideo* vwRemote = (SKWVideo *)[self.view viewWithTag:TAG_REMOTE_VIDEO];
             [vwRemote removeSrc:_msRemote track:0];
             _msRemote = nil;
             _mediaConnection = nil;
             _bEstablished = NO;
             [vwRemote setHidden:YES];
         });
         
         [self updateUI];
         
     }];
    
}
```

