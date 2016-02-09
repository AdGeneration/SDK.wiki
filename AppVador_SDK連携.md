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

「AppVador（動画広告) SDK」　以下よりダウンロードしてください。

 - iOS版　
  - [AppVadorSDK.framework ver3.0.6](https://github.com/appvador/AppVadorSample-3.0-iOS/blob/94f6ef4226408fe203b2cc1c1f7e16eea147598b/SDK/AppVadorSDK.framework.3.06.zip?raw=true)
 - Android版
  - [AppVadorSDK-x.x.jar ver3.0.5](https://github.com/appvador/AppVadorSample-3.0-Android/blob/4ff4da1d12f57f0b7e6b05e3e87c13322d4093c4/SDK/AppVadorSDK-3.05.jar?raw=true)

## AppVador詳細

## iOS

### 対応iOSバージョン

- 6.1〜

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

テスト広告の表示に使用するAdGenrationの広告枠IDです。  
このIDをセットしたままアプリをリリースしないようご注意ください。

## Android

### 対応AndroidOSバージョン

- 4.0〜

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

テスト広告の表示に使用するAdGenrationの広告枠IDです。  
このIDをセットしたままアプリをリリースしないようご注意ください。