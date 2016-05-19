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

「Facebook広告（FAN) SDK」は以下よりダウンロードしてください。

 - iOS版　
  - [FBAudienceNetwork.framework ver4.10.1](https://origincache.facebook.com/developers/resources/?id=FacebookSDKs-iOS-20160316.zip)
 - Android版
  - [AudienceNetwork.jar ver4.9.0](https://origincache.facebook.com/developers/resources/?id=facebook-android-sdk-4.9.0.zip)  
 （AudienceNetwork/binフォルダ配下です）

## Facebook Audience Network（FAN）詳細

### 表示速度について

- 広告クリエイティブによっては読み込みまで時間がかかるケースもございます。  
その回避の為、ロードタイミングをできるだけ早めることを推奨いたします。

### タップ後の挙動について

- FAN広告のタップ時の動作をカスタマイズすることはできません。  
- いずれの場合もFANの仕様に従います。
    - アプリ内ブラウザでのWebページ表示
    - モーダルでのストア表示
    - プレイヤーでの動画再生

### テストについて

実機でのFANの広告はFacebookユーザーとしてのターゲティングができたときに表示されます。  
下記の三つをご確認ください。

- Facebookアプリにログインした端末でFANの広告が表示されること。
- Facebookアプリにログインしていない端末でFAN以外の広告がスムーズに表示されること。
- 広告のタップによる開閉が正常に行われること。

シミュレータ/エミュレータの場合は必ずテスト広告が表示されます。  
ターゲティングについて詳しくは[オーディエンスネットワークのよくある質問](https://developers.facebook.com/docs/audience-network/faq?locale=ja_JP)に記載されています。
​
## iOS

### 対応iOSバージョン

- 7.0〜

### サイズ指定

- インタースティシャル
- 縦50pxバナー / 縦90pxバナー
    -     - 縦は50pxか90pxを指定してください。横は自由です（320以外を指定した場合はFAN側で自動調整が行われます）。
- カルーセル（横は可変ですが、縦は100、120、300、400のいずれかとしてください）

```
// iOSでのサイズ指定例
@"adtype" : @(kADG_AdType_Free),
@"w" : @(320),
@"h" :@(50)
```

### 必要なframework

- AdSupport.framework
- StoreKit.framework
- CoreMotion.framework
- CoreMedia.framework
- AVFoundation.framework

### 無効なプロパティ

- adScale
- preventAccidentClick

### 無効なdelegate

- ADGManagerViewControllerOpenUrl
- ADGManagerViewControllerReceiveFiller

### テスト広告の表示

下記の手順により実機でテスト広告を表示することが可能です。

- FANが配信設定された枠IDをセットして広告のリクエストを行う。
- ログにテスト広告表示のための指示が出力される。（XXXXXXXXXXXXXXXXXXXに入る文字列は環境によってユニークです）

```
2015-11-30 00:00:00.000 SampleApp[99999:9999999] [FBAudienceNetworkLog/FBAdSettings:95] When testing your app with Facebook's ad units you must specify the device hashed ID to ensure the delivery of test ads, add the following code before loading an ad: [FBAdSettings addTestDevice:@"XXXXXXXXXXXXXXXXXXX"]
```

- 指示の[FBAdSettings addTestDevice:@"XXXXXXXXXXXXXXXXXXX"]の箇所をコード上にペーストする。
- アプリのリリース時はペーストしたコードを削除してください。

### テスト用ID

- 横320 x 縦50：26809
- インタースティシャル：26813

テスト広告の表示に使用するAdGenrationの広告枠IDです。  
このIDをセットしたままアプリをリリースしないようご注意ください。

## Android

### 対応AndroidOSバージョン

- 4.0.3〜

### サイズ指定

- インタースティシャル
- 縦50pxバナー / 縦90pxバナー
    - 縦は50pxか90pxを指定してください。横幅は自由です（FAN側で自動調整が行われます）。
- カルーセル（横は可変ですが、縦は100、120、300、400のいずれかとしてください）

```
// Androidでのサイズ指定例
adg.setAdFrameSize(AdFrameSize.FREE.setSize(320, 50));
```

### 必要なpermission

```
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
```

### 必要なActivity

```
<activity android:name="com.facebook.ads.InterstitialAdActivity" android:configChanges="keyboardHidden|orientation|screenSize" />
```

### Proguard設定

Proguard適用後の広告表示についても必ずご確認ください。

```
-keepclasseswithmembers class com.facebook.ads.** { *; }
```

### 無効なプロパティ

-  adScale

### 無効なListener

- onOpenUrl
- preventAccidentClick

### テスト広告の表示

下記の手順により実機でテスト広告を表示することが可能です。

- FANが配信設定された枠IDをセットして広告のリクエストを行う。
- ログにテスト広告表示のための指示が出力される。（XXXXXXXXXXXXXXXXXXXに入る文字列は環境によってユニークです）

```
11-30 00:00:00.000: D/AdSettings(1759): Test mode device hash: XXXXXXXXXXXXXXXXXXX
11-30 00:00:00.000: D/AdSettings(1759): When testing your app with Facebook's ad units you must specify the device hashed ID to ensure the delivery of test ads, add the following code before loading an ad: AdSettings.addTestDevice("XXXXXXXXXXXXXXXXXXX");
```

- 指示のAdSettings.addTestDevice("XXXXXXXXXXXXXXXXXXX");の箇所をコード上にペーストする。
- アプリのリリース時はペーストしたコードを削除してください。

### テスト用ID

- 横320 x 縦50：26807
- インタースティシャル：26808

テスト広告の表示に使用するAdGenrationの広告枠IDです。  
このIDをセットしたままアプリをリリースしないようご注意ください。