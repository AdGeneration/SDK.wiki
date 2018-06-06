# 位置情報の扱いについて

ユーザーが位置情報に関する権限をアプリに付与した場合、Ad Generation SDKは自動的にこの位置情報を広告リクエストに付与します。

- 位置情報の付与はiOS SDK、Android SDKの **v2.7.0以降** で対応しています。
- この機能は **iOS 9以降** 、**Android 4.4以降** で動作します。

**位置情報サービスを使用される場合には、マーケットの規約に従い、ユーザーへの通知及び同意をお願いいたします。**

また、この位置データの付与はSDKの設定により無効にすることもできます。  
以下の設定はアプリ起動後から広告リクエストまでの任意タイミングで実行してください。

### iOS

swift

```swift
ADGSettings.setGeolocationEnabled(false)
```

Objective-C

```objective-c
[ADGSettings setGeolocationEnabled: NO];
```

### Android

```java
ADGSettings.setGeolocationEnabled(false);
```

### Unity

```csharp
ADGUnitySDK.IsGeolocationEnabled = false;
```

**＊ この設定はUnityプラグイン v2.2.0にて対応しています。**

### Cocos2d-x

```cpp
//Android
ADGConnectionForAndroid::setGeolocationEnabled(false);
//iOS
ADGConnectionForIOS::setGeolocationEnabled(false);
```

**＊ この設定はCocos2d-xプラグイン v2.2.0にて対応しています。**
