# 対象アドネットワーク

下記のアドネットワークについてはネイティブアプリでの表示にSDKの連携が必要となります。  
本マニュアルを参考の上で実装をお願いいたします。

- AppVador
- Yahoo!アプリインストール広告


# 前提

AdGenerationの広告が表示される最新環境であることを前提とします。

- バナー広告導入ガイド
  - [Android](https://github.com/AdGeneration/sdk/wiki/AndroidSDK導入ガイド)
  - [iOS](https://github.com/AdGeneration/sdk/wiki/iOSSDK導入ガイド)
- インタースティシャル広告導入ガイド
  - [Android](https://github.com/AdGeneration/sdk/wiki/インタースティシャル_AndroidSDK導入ガイド)
  - [iOS](https://github.com/AdGeneration/sdk/wiki/インタースティシャル_iOSSDK導入ガイド)

Plugin（Unity、Cocos2d-x、Titanium）での対応はお問い合わせください。

# 注意

- 対応のOSバージョンはアドネットワーク毎に異なります。
- 連携先によっては在庫切れが多いものもございます。  
在庫切れ対策としてエラーの際の再リクエストが行われることをご確認ください（iOSの場合はADGManagerViewControllerFailedToReceiveAd、Androidの場合はonFailedToReceiveAd）
	- 連携先SDKを抜いた状態で動作させるとエラーを起こすことが可能です。
- テスト用IDをセットしたままリリースしないようにしてください。
- 動画広告の場合、ローテーション時間は動画の再生完了を基準とします。

# iOS実装（共通）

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
            [adgManagerViewController loadRequest];
            break;
    }
}
```

- 「広告タップ時のアプリ内ブラウザ起動」「動画のインビュー判定」のため、最前面にあるUIRootViewControllerをセットしてください。

```
_adg.rootViewController = self;
```

合わせて広告破棄のタイミングでnilをセットしてください。

```
- (void) dealloc {
    _adg.rootViewController = nil;
```

- XcodeのOther Linker Flagsに-ObjCを指定します。
- 接続先SDKをプロジェクトに追加します。
   - 対象外バージョンで動作するアプリの場合、追加の際はoptionalを指定してください。
- 接続先SDKで必要なframeworkをプロジェクトに追加します。
   - AdSupport.frameworkはoptionalを指定してください。

# Android実装（共通）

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

# AppVador詳細

## iOS

### 対応iOSバージョン

- 6.1〜

### 必要な外部ファイル

- AppVadorSDK.framework
	- 現在動作確認がとれている最新バージョンは3.06となります。
	- [こちらからダウンロードください](https://github.com/appvador/AppVadorSample-3.0-iOS/blob/94f6ef4226408fe203b2cc1c1f7e16eea147598b/SDK/AppVadorSDK.framework.3.06.zip?raw=true)  

### 必要なframework

- CoreTelephony
- AdSupport
- AvFoundation
- CoreMedia

### 無効なプロパティ

-  adScale
-  preventAccidentClick

### 無効なdelegate

- ADGManagerViewControllerOpenUrl 

### テスト用ID

- 横300 x 縦250：26812
- インタースティシャル：26811

## Android

### 対応AndroidOSバージョン

- 4.0〜

### 必要な外部ファイル

- AppVadorSDK-x.x.jar  
	- 現在動作確認がとれている最新バージョンは3.05となります。
	- [こちらからダウンロードください](https://github.com/appvador/AppVadorSample-3.0-Android/blob/4ff4da1d12f57f0b7e6b05e3e87c13322d4093c4/SDK/AppVadorSDK-3.05.jar?raw=true)  


### 必要な設定

ハードウェアアクセラレーションが有効になっている必要があります。

### 必要なpermission

```
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>

```

### 必要なActivity

```
<activity android:name="com.appvador.ads.FullscreenActivity" android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize" />
```

### 必要なProguard設定

```
-keepclassmembers class com.appvador.** { public *; }
-keep public class com.appvador.**
```

### 無効なプロパティ

-  adScale
-  preventAccidentClick

### テスト用ID

- 横300 x 縦250：26805
- インタースティシャル：26803


# Yahoo!アプリインストール広告詳細

## iOS

### 対応iOSバージョン

- 6.0〜

### 必要な外部ファイル

- YJADSDK.framework  
	- 個別にご連絡ください。

### 必要なframework

- AdSupport.framework
- Security.framework
- StoreKit.framework
- CoreTelephony.framework
- SystemConfiguration.framework

### 無効なプロパティ

-  adScale

### 無効なdelegate

- ADGManagerViewControllerOpenUrl

## Android

### 対応AndroidOSバージョン

- 2.3〜

### 必要な外部ファイル

- YJAdsSdkAndroid-x.x.x.jar  
	- 個別にご連絡ください。  

### 必要なpermission

```
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
```

### 必要なActivity

```
<activityandroid:name="jp.co.yahoo.android.ads.adcomponent.YJAdSdkBrowserActivity"/>
```
### 必要なProguard設定

```
-keepclasseswithmembers class jp.co.yahoo.android.ads.** { *; }
```

### 無効なプロパティ

-  adScale

### 無効なListener

- onOpenUrl