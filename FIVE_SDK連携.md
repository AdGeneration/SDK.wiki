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

- SDKに関しては個別でお渡しいたします。  
サポートまでお問い合わせください。

## FIVE詳細

## iOS

### 対応iOSバージョン

- 6.0〜

### 必要な外部ファイル

- FiveAd.framework

### 必要なframework

- AdSupport.framework
- AVFoundation.framework
- CoreMedia.framework
- CoreTelephony.framework
- SystemConfiguration.framework

### 無効なプロパティ

-  adScale
-  preventAccidentClick

### テストモード

下記コードを挿入することでテストモードで動作させることが可能です。  
テストモードにすると、FIVEのテスト広告を再生させることができます。テストモード時のクリックによる収益は発生しません。アプリをリリースするときは必ず本コードは削除してください。

```
// loadRequestより前にsetEnableTestModeでYESを設定する
[adg setEnableTestMode:YES];
```

### バックグラウンド音声について
iOSのデフォルトでは別のアプリでバックグラウンド音声再生中に動画広告を再生すると、バックグラウンド再生中の音声は自動的に停止されます。 ```AVAudioSession``` に ```AVAudioSessionCategoryAmbient``` を設定することでバックグラウンドの再生を続けることができます。
```
@import AVFoundation;

  AVAudioSession *audioSession = [AVAudioSession sharedInstance];
  [audioSession setCategory:AVAudioSessionCategoryAmbient error:nil];

```

## Android

### 対応AndroidOSバージョン

- 4.0〜

### 必要な外部ファイル

- FiveAd-YYYYMMDD.jar  

※ YYYYMMDDにはリリース年月日が入ります。

### 必要な設定

- ハードウェアアクセラレーションが有効になっている必要があります。（デフォルトは有効）

### 必要なpermission

```
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

#### 必要なProguard設定

```
-keep class com.five_corp.ad.** { *; }
```

### 無効なプロパティ

-  adScale
-  preventAccidentClick

### テストモード

下記コードを挿入することでテストモードで動作させることが可能です。  
テストモードにすると、FIVEのテスト広告を再生させることができます。テストモード時のクリックによる収益は発生しません。アプリをリリースするときは必ず本コードは削除してください。

```
// startより前にsetEnableTestModeでtrueを設定する
adg.setEnableTestMode(true);
```

## 検証時の注意事項
本番広告が流れない場合は、以下の点をご確認ください。
- テストモードが有効になっていないか
- Bundle ID (iOS)またはPackage Name (Android)を広告枠申込時と異なるものを使用していないか

Bundle ID (iOS)またはPackage Name (Android)に変更が合った場合は、サポートまでお知らせください。
