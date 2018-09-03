# 位置情報の扱いについて

ユーザーが位置情報に関する権限をアプリに付与かつ、
Ad Generation SDKにて位置データ付与の設定をONにしている場合、位置情報を広告リクエストに付与します。  
（位置情報に関する権限をアプリ側に付与していない、またはSDK側での位置データ付与設定がOFFの場合、広告リクエストに付与されません）

iOS SDK、Android SDKの v2.13.0〜以降、位置データ付与の設定がデフォルトOFFに変更になりました。  
位置情報サービスを使用される場合には、マーケットの規約に従い、ユーザーへの通知及び同意をお願いいたします。  
（詳しくはこちらをご参照ください [位置情報を利用した広告配信について](https://ad-generation.jp/support/help/faqs/location)）  


> ※ご注意：SDKバージョンによるデフォルト設定の違い  
> 
> |iOS/Android SDK Version|位置データ付与のデフォルト設定|
> |----|----|
> |v2.7.0〜v2.11.7|ON|
> |v2.13.0〜|OFF|
> 
> （この機能は iOS 9以降 、Android 4.4以降 で動作します。）

また、この位置データの付与はSDKの設定により有効にすることも可能です。
以下の設定はアプリ起動後から広告リクエストまでの任意タイミングで実行してください。

### iOS

swift

```swift
ADGSettings.setGeolocationEnabled(true)
```

Objective-C

```objective-c
[ADGSettings setGeolocationEnabled:YES];
```

### Android

```java
ADGSettings.setGeolocationEnabled(true);
```

### Unity

```csharp
ADGUnitySDK.IsGeolocationEnabled = true;
```

**＊ この設定はUnityプラグイン v2.2.0にて対応しています。**

### Cocos2d-x

```cpp
//Android
ADGConnectionForAndroid::setGeolocationEnabled(true);
//iOS
ADGConnectionForIOS::setGeolocationEnabled(true);
```

**＊ この設定はCocos2d-xプラグイン v2.2.0にて対応しています。**
