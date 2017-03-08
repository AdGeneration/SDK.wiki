# Ad Generation(アドジェネ)導入マニュアル

![logo](https://raw.githubusercontent.com/wiki/AdGeneration/sdk/img/logo.png)

Ad Generationとは、複数のDSP・アドネットワークから、最も収益の高い広告を自動配信するSSPサービスです。　　

http://www.scaleout.jp/ad-generation/

## Getting Started / バナー広告
一般的なバナー広告をアプリやWebサイトに組み込むことが出来ます。

> [Web](./Banner_Ad_Web) / [iOS](./Banner_Ad_iOS) / [Android](./Banner_Ad_Android) / [Unity](./Banner_Ad_Unity) / [Cocos2d-x](./Banner_Ad_Cocos2d-x) / [Titanium](./Banner_Ad_Titanium) / [Monaca](./Banner_Ad_Monaca) / [AMP(Accelerated-Mobile-Pages)](./Banner_Ad_AMP)

###### ※ 端末いっぱいまでバナー広告を拡大するには
> [iOS](./Banner_Ad_iOS_expand) / [Android](./Banner_Ad_Android_expand)

## インタースティシャル広告
インタースティシャル広告とは、アプリの上にオーバーレイで表示されるフルスクリーン広告です。

アプリの画面が切り替わるタイミングなどの使用に適しています。

> [iOS](./Interstitial_Ad_iOS) / [Android](./Interstitial_Ad_Android) / [Unity](./Interstitial_Ad_Unity) / [Cocos2d-x](./Interstitial_Ad_Cocos2d-x) / [Titanium](./Interstitial_Ad_Titanium)

## ネイティブ広告
ネイティブ広告は、広告を他のコンテンツと同様に機能させることで、より統一感のあるユーザー体験を提供出来ます。

> [Web](./Banner_Ad_Web) / [iOS](./Native_Ad_iOS) / [Android](./Native_Ad_Android)

> (※ Webはバナー広告と同様の実装方法になります)

## 各アドネットワーク提供のSDK連携について
提携しているアドネットワークからネイティブアプリ向けSDKを提供している場合、Ad GenerationのSDKに加え、アドネットワークのSDKや各種必要となるライブラリを参照する必要があります。

アドネットワークのSDKと連携するための注意事項や共通して行って頂く必要がある作業がございます。各アドネットワークのSDKを導入する前に以下をご確認ください。

[アドネットワークのSDKと連携する際の注意事項及び共通手順](./SDK_Mediation_Notes)

#### Facebook Audience Network(FAN)との連携方法
「[Audience Network](https://developers.facebook.com/products/app-monetization/audience-network/)」は、Facebook 上でユーザーに表示している広告を Facebook 以外のモバイルアプリ上でも表示出来る広告配信システムです。

##### バナー/インターステシャル広告の表示方法

> [iOS](./FacebookAudienceNetwork_Banner_Interstitial_Ad_iOS) / [Android](./FacebookAudienceNetwork_Banner_Interstitial_Ad_Android)  


##### ネイティブ広告の表示方法

> [iOS](./FacebookAudienceNetwork_Native_Ad_iOS) / [Android](./FacebookAudienceNetwork_Native_Ad_Android)  

#### AppVadorとの連携方法
「[AppVador](http://www.appvador.com/)」は、モバイルアプリ向け動画広告を配信するサービスです。　

> [Web](./Banner_Ad_Web) / [iOS](./AppVador_Banner_Interstitial_Ad_iOS) / [Android](./AppVador_Banner_Interstitial_Ad_Android)

> (※ Webはバナー広告と同様の実装方法になります)

#### FIVEとの連携方法
「[FIVE](https://www.five-corp.com/)」は、モバイルアプリ向け動画広告を配信するサービスです。　

> [iOS](./FIVE_Banner_Interstitial_Ad_iOS) / [Android](./FIVE_Banner_Interstitial_Ad_Android)  

#### Amazon Mobile Ad Networkとの連携方法
「[Amazon Mobile Ad Network](https://developer.amazon.com/public/ja/apis/earn/mobile-ads)」は、Amazonの提供するモバイルアプリ向けに広告を配信するサービスです。

> [iOS](./Amazon_Mobile_Ad_Network_Banner_Ad_iOS) / [Android](./Amazon_Mobile_Ad_Network_Banner_Ad_Android)  


## AdMobメディエーションでのAd Generationの広告表示
「[AdMob](https://www.google.co.jp/admob/)」は、Googleの運営する広告配信プラットフォームです。

AdMobから他社の配信元の広告をアプリに配信できる「AdMobメディエーション」の機能を使用してAd Generationの広告を表示する手順です。

> [iOS](./AdMobMediation_Banner_Interstitial_Ad_iOS) / [Android](./AdMobMediation_Banner_Interstitial_Ad_Android)  


## リファレンス
> [iOS](./Reference_iOS) / [Android](./Reference_Android)

## テスト用の広告枠ID一覧
[こちらからご確認ください。(テスト用の広告枠ID一覧)](./Test_ID)

## iOS App Transport Security(ATS)について
[こちらをご確認ください。(iOS SDK導入時のApp Transport Security(ATS)対応について)](./iOS_ATS)

## リリースノート
> [iOS](./ReleaseNote_iOS) / [Android](./ReleaseNote_Android) / [Unity](./ReleaseNote_Unity) / [Cocos2d-x](./ReleaseNote_Cocos2d-x) / [Titanium](./ReleaseNote_Titanium) / [AdMobメディエーション](./ReleaseNote_AdMobMediation)

---
## 動画リワード広告

動画リワード広告とは、ユーザーに15秒～30秒ほどの動画広告を完全視聴してもらい、その報酬（インセンティブ）を与える広告フォーマットです。

SDKの導入手順はこちらをご確認ください。
> [iOS](https://github.com/AdGeneration/VAMP-iOS-SDK/wiki) / [Android](https://github.com/AdGeneration/VAMP-Android-SDK/wiki)
