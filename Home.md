

# Ad Generation 導入ガイド

## はじめに
各プラットフォームごとにSDK導入についての動作環境や前提条件をご確認ください。

最新のリリースノートはこちらからご確認ください。

> [iOS](https://github.com/AdGeneration/sdk/wiki/iOSSDK_ReleaseNote) / [Android](https://github.com/AdGeneration/sdk/wiki/AndroidSDK_ReleaseNote) / [Unity](https://github.com/AdGeneration/sdk/wiki/UnityPlugin_ReleaseNote) / [Cocos2d-x](https://github.com/AdGeneration/sdk/wiki/Cocos2d-xPlugin_ReleaseNote) / [Titanium](https://github.com/AdGeneration/sdk/wiki/TitaniumModule_ReleaseNote)
 / [AdMobメディエーション](https://github.com/AdGeneration/sdk/wiki/AdMob%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A8%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3_ReleaseNote)

## バナー広告の表示について
一般的なバナー広告をアプリやWebサイトに組み込むことが出来ます。

> [Web](https://github.com/AdGeneration/sdk/wiki/BrowserSDK導入ガイド) / [iOS](https://github.com/AdGeneration/sdk/wiki/iOSSDK導入ガイド) / [Android](https://github.com/AdGeneration/sdk/wiki/AndroidSDK導入ガイド) / [Unity](https://github.com/AdGeneration/sdk/wiki/UnityPlugin導入ガイド) / [Cocos2d-x](https://github.com/AdGeneration/sdk/wiki/Cocos2d-xPlugin導入ガイド) / [Titanium](https://github.com/AdGeneration/sdk/wiki/TitaniumModule導入ガイド) / [Monaca](https://github.com/AdGeneration/sdk/wiki/Monaca導入ガイド) / [AMP(Accelerated-Mobile-Pages)](https://github.com/AdGeneration/sdk/wiki/AMP(Accelerated-Mobile-Pages)導入ガイド)

## インタースティシャル広告の表示について
インタースティシャル広告とは、アプリの上にオーバーレイで表示されるフルスクリーン広告です。

アプリの画面が切り替わるタイミングなどの使用に適しています。

> [iOS](https://github.com/AdGeneration/sdk/wiki/インタースティシャル_iOSSDK導入ガイド) / [Android](https://github.com/AdGeneration/sdk/wiki/インタースティシャル_AndroidSDK導入ガイド) / [Unity](https://github.com/AdGeneration/sdk/wiki/インタースティシャル_UnityPlugin導入ガイド) / [Cocos2d-x](https://github.com/AdGeneration/sdk/wiki/インタースティシャル_Cocos2d-xPlugin導入ガイド) / [Titanium](https://github.com/AdGeneration/sdk/wiki/インタースティシャル_TitaniumModule導入ガイド)

## ネイティブ広告の表示について
ネイティブ広告は、広告を他のコンテンツと同様に機能させることで、より統一感のあるユーザー体験を提供出来ます。

> [Web](https://github.com/AdGeneration/sdk/wiki/BrowserSDK導入ガイド) / [iOS / Android](https://github.com/AdGeneration/sdk/wiki/ネイティブ広告レイアウト)

> (※ Webはバナー広告と同様の実装方法になります)

## 各アドネットワーク提供のSDK連携について
提携しているアドネットワークからネイティブアプリ向けSDKを提供している場合、Ad GenerationのSDKに加え、アドネットワークのSDKや各種必要となるライブラリを参照する必要があります。

アドネットワークのSDKと連携するための注意事項や共通して行って頂く必要がある作業がございます。各アドネットワークのSDKを導入する前に以下をご確認ください。

[アドネットワークのSDKと連携する際の注意事項及び共通手順](./アドネットワークのSDKと連携する際の注意事項及び共通手順.md)

#### Facebook Audience Network(FAN)との連携方法
「[Audience Network](https://developers.facebook.com/products/app-monetization/audience-network/)」は、Facebook 上でユーザーに表示している広告を Facebook 以外のモバイルアプリ上でも表示出来る広告配信システムです。

##### バナー/インターステシャル広告の表示方法

> [iOS / Android](https://github.com/AdGeneration/sdk/wiki/FAN_SDK連携)

##### ネイティブ広告の表示方法

> [iOS / Android](https://github.com/AdGeneration/sdk/wiki/FAN(ネイティブ広告)_SDK連携)

#### AppVadorとの連携方法
「[AppVador](http://www.appvador.com/)」は、モバイルアプリ向け動画広告を配信するサービスです。　

> [Web](https://github.com/AdGeneration/sdk/wiki/BrowserSDK導入ガイド) / [iOS / Android](https://github.com/AdGeneration/sdk/wiki/AppVador_SDK連携)

> (※ Webはバナー広告と同様の実装方法になります)

#### FIVEとの連携方法
「[FIVE](https://www.five-corp.com/)」は、モバイルアプリ向け動画広告を配信するサービスです。　

> [iOS / Android](https://github.com/AdGeneration/sdk/wiki/FIVE_SDK連携)

#### Amazon Mobile Ad Networkとの連携方法
「[Amazon Mobile Ad Network](https://developer.amazon.com/public/ja/apis/earn/mobile-ads)」は、Amazonの提供するモバイルアプリ向けに広告を配信するサービスです。

> [iOS / Android](https://github.com/AdGeneration/sdk/wiki/AMAN_SDK連携)

## AdMob メディエーションでのAd Generationの広告表示
「[AdMob](https://www.google.co.jp/admob/)」は、Googleの運営する広告配信プラットフォームです。

AdMobから他社の配信元の広告をアプリに配信できる「AdMobメディエーション」の機能を使用してAd Generationの広告を表示する手順です。

##### バナー広告の表示方法

> [iOS / Android](https://github.com/AdGeneration/sdk/wiki/AdMobメディエーション導入ガイド)

##### インタースティシャル広告の表示方法

> [iOS / Android](https://github.com/AdGeneration/sdk/wiki/インタースティシャル_AdMobメディエーション導入ガイド)

---
テスト用の広告枠IDは[こちら](https://github.com/AdGeneration/sdk/wiki/表示確認用テストID一覧)からご確認頂けます。  
