## 相手へビデオ通話をかける
### サーバに接続しているピアの一覧を取得する

Swift
```swift
func getPeerList(){
        _peer?.listAllPeers({ (peers:[AnyObject]!) -> Void in
            self._listPeerIds = []
            let peersArray:[String] = peers as! [String]
            for strValue:String in peersArray{
                
                if strValue == self._id{
                    continue
                }   
                self._listPeerIds.append(strValue)
            }
            if self._listPeerIds.count > 0{
                self.showPeerDialog()
            }

        })
    }
```


Java
```java
// 接続相手を選択する
private void getPeerList(){
  _peer.listAllPeers(new OnCallback() {
    @Override
    public void onCallback(Object object) {
      _listPeerIds.clear();
      JSONArray peers = (JSONArray) object;
      for (int i = 0; peers.length() > i; i++) {
        String strValue = "";
        try {
          strValue = peers.getString(i);
        } catch (Exception e) {
          e.printStackTrace();
        }

        if (0 != _id.compareToIgnoreCase(strValue)) {
          _listPeerIds.add(strValue);
        }
      }

      if ((null != _listPeerIds) && (0 < _listPeerIds.size())) {
        showPeerListDialog();
      }
    }
  });
}
```

Objective-C
```obj-c
//接続相手を選択する
- (void)getPeerList
{
    [_peer listAllPeers:^(NSArray* peers)
     {
         _listPeerIds = [[NSMutableArray alloc] init];

             for (NSString* strValue in peers)
             {
                 if (NSOrderedSame == [_id caseInsensitiveCompare:strValue])
                 {
                     continue;
                 }
                 
                 [_listPeerIds addObject:strValue];
             }
         if((nil != _listPeerIds) && (0< [_listPeerIds count]))
         {
             [self showPeerListDialog];
         }
         
     }];
}
```
