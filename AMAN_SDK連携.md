# SDK実装の流れ

1. AdGeneraitonのSDKを実装します  
　↓  
2. SDK連携にあたっての共通作業を行います  
　↓  
3. SDK連携対象アドネットワークのSDKを追加します

# 1.AdGenerationSDK実装

AdGenerationの広告が表示される最新環境であることを前提とします。

下記の該当するマニュアルにてAdGeneration SDKを実装します。

- バナー・ネイティブ広告
  - [iOS SDK導入マニュアル（バナー・ネイティブ広告）](https://github.com/AdGeneration/sdk/wiki/iOSSDK%E5%B0%8E%E5%85%A5%E3%82%AC%E3%82%A4%E3%83%89)
  - [Android SDK導入マニュアル（バナー・ネイティブ広告）](https://github.com/AdGeneration/sdk/wiki/AndroidSDK%E5%B0%8E%E5%85%A5%E3%82%AC%E3%82%A4%E3%83%89)
- インタースティシャル広告
  - [iOS SDK導入マニュアル（インターステシャル広告）](https://github.com/AdGeneration/sdk/wiki/%E3%82%A4%E3%83%B3%E3%82%BF%E3%83%BC%E3%82%B9%E3%83%86%E3%82%A3%E3%82%B7%E3%83%A3%E3%83%AB_iOSSDK%E5%B0%8E%E5%85%A5%E3%82%AC%E3%82%A4%E3%83%89)
  - [Android SDK導入マニュアル（インターステシャル広告）](https://github.com/AdGeneration/sdk/wiki/%E3%82%A4%E3%83%B3%E3%82%BF%E3%83%BC%E3%82%B9%E3%83%86%E3%82%A3%E3%82%B7%E3%83%A3%E3%83%AB_AndroidSDK%E5%B0%8E%E5%85%A5%E3%82%AC%E3%82%A4%E3%83%89)

  ※Plugin（Unity、Cocos2d-x、Titanium）での対応はお問い合わせください。
​

# 2.SDK連携にあたっての共通作業

## 注意事項

- 対応のOSバージョンはアドネットワーク毎に異なります。
- 連携先によっては在庫切れが多いものもございます。
- 在庫切れ対策としてエラーの際の再リクエストが行われることをご確認ください。
  - iOSの場合はADGManagerViewControllerFailedToReceiveAd
  - Androidの場合はonFailedToReceiveAd
- 連携先SDKを抜いた状態で動作させるとエラーを起こすことが可能です。
- テスト用IDをセットしたままリリースしないようにしてください。
- 動画SDKの場合、ローテーション時間は動画の再生完了を基準とします。

## iOS実装（共通）

- 広告のロードに失敗した場合は再リクエストや非表示等の処理を必ず実装してください。


```
//iOS(Objective-C)エラー時再リクエストコード例
- (void)ADGManagerViewControllerFailedToReceiveAd:(ADGManagerViewController *)adgManagerViewController
                                             code:(kADGErrorCode)code {
    switch (code) {
        case kADGErrorCodeExceedLimit:
        case kADGErrorCodeNeedConnection:
            break;
        default:
            // バナーのとき（インタースティシャルのときはADGInterstitialクラスインスタンスのpreloadを呼ぶ）
            [adgManagerViewController loadRequest];
            break;
    }
}
```

- 「広告タップ時のアプリ内ブラウザ起動」「動画のインビュー判定」のため、最前面にあるUIRootViewControllerをセットしてください。

```
_adg.rootViewController = self;
```

- 合わせて広告破棄のタイミングでnilをセットしてください。

```
- (void) dealloc {
    _adg.rootViewController = nil;
```

- XcodeのOther Linker Flagsに-ObjCを指定します。
- 接続先SDKをプロジェクトに追加します。
   - 対象外バージョンで動作するアプリの場合、追加の際はoptionalを指定してください。
- 接続先SDKで必要なframeworkをプロジェクトに追加します。
   - AdSupport.frameworkはoptionalを指定してください。

## Android実装（共通）

- 広告のロードに失敗した場合は再リクエストや非表示等の処理を必ず実装してください。

```
//Android(Java)エラー時再リクエストコード例
class AdListener extends ADGListener {
    @Override
    public void onFailedToReceiveAd(ADGErrorCode code) {
        // 不通とエラー過多のとき以外はリトライ
        switch (code) {
        case EXCEED_LIMIT:
        case NEED_CONNECTION:
            break;
        default:
            // バナーのとき（インタースティシャルのときはADGInterstitialクラスインスタンスのpreloadを呼ぶ）
            if (adg != null) {
                adg.start();
            }
            break;
        }
    }
}
```

- 接続に必要なファイルをプロジェクトに追加します。
- 接続に必要なpermissionをAndroidManifestに記述します。
- 接続に必要なActivityをAndroidManifestに記述します。
- Proguardを使う場合は設定をproguard-project.txtに記述します。

# 3.連携対象アドネットワークSDK追加

以下からダウンロードしてください。  
[Amazon SDK ダウンロード](https://s3-ap-northeast-1.amazonaws.com/ad-generation-adg/files/sdk/aman_current_sdk.zip)

## Amazon Mobile Ads 詳細

### テストについて

Amazon Mobile Adsはターゲティングによる配信を行っています。広告が表示されないケースがございます。  
広告の表示確認にはテストモードをご利用ください。

## iOS

### 対応iOSバージョン

- 7.0〜

### 必要なframework

- AdSupport.framework
- CoreLocation.framework
- SystemConfiguration.framework
- CoreTelephony.framework
- MediaPlayer.framework
- EventKit.framework
- EventKitUI.framework
- StoreKit.framework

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
	- Amazon + FAN：36895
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

### 必要なpermission

```
<uses-permission android:name = "android.permission.INTERNET" />
<uses-permission android:name = "android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name = "android.permission.ACCESS_WIFI_STATE" />
```

### 必要なActivity

```
<activity android:name = "com.amazon.device.ads.AdActivity" android:configChanges = "keyboardHidden|orientation|screenSize"/>
```

### Proguard設定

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
	- Amazon + FAN：36896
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
