# 位置情報の扱いについて

ユーザーが位置情報に関する権限をアプリに付与した場合、Ad Generation SDKは自動的にこの位置情報を広告リクエストに付与します。

- 位置情報の付与はiOS SDK、Android SDKの **v2.7.0以降** で対応しています。
- この機能は **iOS 9以降** 、**Android 4.4以降** で動作します。

また、この位置データの付与はSDKの設定により無効にすることもできます。  
以下の設定はアプリ起動後から広告リクエストまでの任意タイミングで実行してください。

### iOS

> 現在、端末の位置情報サービスをオフの状態で広告リクエストを行うと、以下の位置情報に関するダイアログが表示される場合があります。  
> このダイアログを表示させないようにするには、以下の位置情報の広告リクエスト付与を無効にしてください。
> この問題は次期リリースにて修正予定です。  
>
> ダイアログ内容:  
> 「"<アプリ名>"で位置情報を利用できるようにするには、位置情報サービスをオンにしてください」  
>
> 発生条件
> - 端末の位置情報サービスをオフにしている場合のアプリインストール後の初回広告リクエスト
> - 位置情報を扱うアプリにおいては、広告リクエストより前に位置情報取得要求を行っている場合、広告リクエスト時にはこのダイアログは表示されません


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
