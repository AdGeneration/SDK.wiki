## SDK連携にあたっての共通作業

アドネットワークのSDKと連携するための注意事項や共通して行って頂く必要がある作業がございます。各アドネットワークのSDKを導入する前に以下をご確認ください。

[アドネットワークのSDKと連携する際の注意事項及び共通手順](./アドネットワークのSDKと連携する際の注意事項及び共通手順)

## iOS

### 対応iOSバージョン

- 7.0〜

### 1. SDKの追加

以下のリンクからダウンロードしてください。  
[Ad Generation SDK](https://github.com/AdGeneration/sdk/archive/master.zip)  
[Amazon Mobile Ad Network SDK](https://s3-ap-northeast-1.amazonaws.com/ad-generation-adg/files/sdk/aman_sdk_ios_2.2.15.zip)

ADG.framework、ADGAmazonAd.framework、AmazonAd.frameworkをXcodeのプロジェクトナビゲータにドラッグ＆ドロップします。  
"Copy items if needed"にチェックがついていることを確認して、Finishを押します。

### 2. その他frameworkの追加

Xcodeのプロジェクトナビゲータからプロジェクトファイルを選択し、
"TARGETS" > アプリケーションスキーマ > "General"タブ > "Linked Frameworks and Libraries"
の+ボタンから、各SDKが使用するframeworkの追加をしてください。

- AdSupport.framework
- CoreLocation.framework
- SystemConfiguration.framework
- CoreTelephony.framework
- MediaPlayer.framework
- EventKit.framework
- EventKitUI.framework
- StoreKit.framework
- JavaScriptCore.framework
- SafariServices.framework

### 3.Info.plistの設定

- iOS10以降、ユーザーデータにアクセスする場合、その使用目的をInfo.plistに記載する必要があります。（[Apple公式ドキュメント](https://developer.apple.com/library/prerelease/content/documentation/General/Reference/InfoPlistKeyReference/Articles/CocoaKeys.html)）
- ユーザーデータにアクセスするため設定を行ってください。
- 使用目的本文は例となりますので、アプリで別の目的で使用する場合等は適宜変更してください。

|key|string|
|----|----|
|NSCalendarsUsageDescription<br /> (Privacy - Calendars Usage Description)|インタラクティブな広告制御のために使用します。|


### 無効なプロパティ

- adScale

### テスト用ID

- 横320 x 縦50
	- Amazon：36893
	- Amazon + Zucks：36884
	- Amazon + FAN：36895
	- Amazon + FAN + Zucks：36897
- 横300 x 縦250
	- Amazon：36893
	- Amazon + Zucks：36879
	- Amazon + FAN：40882
	- Amazon + FAN + Zucks：36898

テスト広告の表示に使用するAdGenrationの広告枠IDです。  
このIDをセットしたままアプリをリリースしないようご注意ください。


### テストモード

下記コードを挿入することでテストモードで動作させることが可能です。  
テストモードにすると、テスト広告を表示させることができます。アプリをリリースするときは必ず本コードは削除してください。

```
// loadRequestより前にsetEnableTestModeでYESを設定する
[adg setEnableTestMode:YES];
```

## Android

### 対応AndroidOSバージョン

- 4.0.0〜

### 1. SDKの追加

以下のリンクからダウンロードしてください。  
[Ad Generation SDK](https://github.com/AdGeneration/sdk/archive/master.zip)  
[Amazon Mobile Ad Network SDK](https://s3-ap-northeast-1.amazonaws.com/ad-generation-adg/files/sdk/aman_sdk_android_5.7.1.1.zip)

ADG-x.x.x.jar及びamazon-ads-x.x.x.x.jarをAndroid Studioのプロジェクトツールウィンドウ（Projectビュー）のlibsディレクトリにコピー&ペーストしてください。

### 2. permissionの追加

AndroidManifest.xmlに以下を追加してください。

```
<uses-permission android:name = "android.permission.INTERNET" />
<uses-permission android:name = "android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name = "android.permission.ACCESS_WIFI_STATE" />
```

### 3. Activityの追加

AndroidManifest.xmlに以下を追加してください。

```
<activity android:name = "com.amazon.device.ads.AdActivity" android:configChanges = "keyboardHidden|orientation|screenSize"/>
```

### 4. Proguard設定

Proguard適用後の広告表示についても必ずご確認ください。

```
-dontwarn com.amazon.device.ads.**
-keep class com.amazon.device.ads.** {*;}
```

### 無効なプロパティ

- adScale

### テスト用ID

- 横320 x 縦50
	- Amazon：36894
	- Amazon + FAN：36896
	- Amazon + Zucks：36883
	- Amazon + FAN + Zucks：36900
- 横300 x 縦250
	- Amazon：36894
	- Amazon + FAN：40881
	- Amazon + Zucks：36880
	- Amazon + FAN + Zucks：36899

テスト広告の表示に使用するAdGenrationの広告枠IDです。  
このIDをセットしたままアプリをリリースしないようご注意ください。

### テストモード

下記コードを挿入することでテストモードで動作させることが可能です。  
テストモードにすると、テスト広告を表示させることができます。アプリをリリースするときは必ず本コードは削除してください。

```
// startより前にsetEnableTestModeでtrueを設定する
adg.setEnableTestMode(true);
```

## Amazon Mobile Ads 詳細

### テストについて

Amazon Mobile Adsはターゲティングによる配信を行っています。広告が表示されないケースがございます。  
広告の表示確認にはテストモードをご利用ください。
