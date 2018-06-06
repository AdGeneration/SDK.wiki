# カスタムSDK連携 AdMob iOS

## はじめに
Ad Generationの「カスタムタグ」設定にて、Ad Generation SDKからAdMobのSDKを呼び出し、AdMobの広告を表示することができます。

## 前提条件

- Xcode 7以降
- iOS 7以降

GoogleMobileAds.frameworkはv7.15で検証しています。

## 実装の流れ

1. Ad Generation SDKをプロジェクトに追加します。
2. AdMob SDKをプロジェクトに追加します。
3. Ad Generationの広告表示の実装をします。
4. SDK連携にあたっての共通作業を行います。

## 1. Ad Generation SDKをプロジェクトに追加する

- Ad Generation SDK (ADG.framework)  
  追加方法は、[Getting Started / バナー広告](./Banner_Ad_iOS) をご参照ください。  

- Ad Generation AdMob Adapter (ADGAdMob.framework)  
  [AdMob Adapter ダウンロード](https://github.com/AdGeneration/ADG-iOS-Adapters/raw/master/AdMob/ADGAdMob.framework.zip)よりダウンロードし、プロジェクトに追加してください。

## 2. AdMob SDKをプロジェクトに追加する

AdMob SDK (GoogleMobileAds.framework) をプロジェクトに追加してください。  
追加方法は、[AdMobドキュメント](https://firebase.google.com/docs/admob/ios/quick-start)をご参照ください。

手動で追加する場合は、以下のframeworkの参照追加が必要になります。

- AudioToolbox
- AVFoundation
- MessageUI
- StoreKit
- SafariServices
- GLKit
- OpenGLES
- CoreMotion
- CoreVideo

## 3. Ad Generationの広告表示の実装をする

- [バナー広告](https://github.com/AdGeneration/SDK/wiki/Banner_Ad_iOS)
- [インターステシャル広告](https://github.com/AdGeneration/SDK/wiki/Interstitial_Ad_iOS)
- [ネイティブ広告](https://github.com/AdGeneration/sdk/wiki/Native_Ad_iOS)

## 4. SDK連携にあたっての共通作業を行う

アドネットワークのSDKと連携するための注意事項や共通して行って頂く必要がある作業がございます。各アドネットワークのSDKを導入する前に以下をご確認ください。

[アドネットワークのSDKと連携する際の注意事項及び共通手順](https://github.com/AdGeneration/SDK/wiki/SDK_Mediation_Notes)

## ネイティブ広告（エクスプレス）について

Ad Generationの実装手順はバナー広告と同様です。

## ネイティブ広告（アドバンス）について

`ADGManagerViewControllerReceiveAd:mediationNativeAd:`のDelegateのメソッドにて、
コンテンツ広告オブジェクトおよびアプリインストール広告オブジェクトが取得できます。  
コンテンツ広告、アプリインストール広告の実装方法については、AdMobの公式リファレンスをご参照ください。  
[AdMob iOS ネイティブ広告](https://firebase.google.com/docs/admob/ios/native?hl=ja)

```objective-c
- (void)ADGManagerViewControllerReceiveAd:(ADGManagerViewController *)adgManagerViewController mediationNativeAd:(id)mediationNativeAd {
    if ([mediationNativeAd isKindOfClass:[GADNativeContentAd class]]) {
        GADNativeContentAd *nativeContentAd = (GADNativeContentAd *)mediationNativeAd;
        // コンテンツ広告の処理
    } else if ([mediationNativeAd isKindOfClass:[GADNativeAppInstallAd class]]) {
        GADNativeAppInstallAd *nativeAppInstallAd = (GADNativeAppInstallAd *)mediationNativeAd;
        // アプリインストール広告の処理
    }
}
```

## スマートバナーについて

スマートバナーとは、AdMobで提供されているバナー広告の幅を端末幅まで自動で拡大する機能です。  
Ad Generation SDKからスマートバナーを有効にするには以下のように`expandframe`を`YES`に指定してください。  
また、 広告を表示する`adView`にしているViewは、水平方向が中央に配置されるよう実装してください。  

```objective-c
NSDictionary *adgparam = @{
    @"locationid" : @"43468",
    @"adtype" : @(kADG_AdType_Sp),
    @"originx" : @(0),
    @"originy" : @(0),
    @"expandframe": @(YES)
};
ADGManagerViewController *adgvc = [[ADGManagerViewController alloc] initWithAdParams:adgparam adView:self.adgview];
```

## テスト広告の表示について

以下を使用してテスト広告の表示確認が行えます。

|広告枠ID|種類|
|----|----|
|43468|バナー|
|43249|インタースティシャル|
|46517|ネイティブ（Express）|
|46153|ネイティブ（Advanced/Contents）|
|46154|ネイティブ（Advanced/AppInstall）|
|46470|ネイティブ（Advanced/AppInstall,Contents）|
