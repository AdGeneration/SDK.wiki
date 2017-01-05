# Ad Generation 導入ガイド

Ad Generationとは、複数のDSP・アドネットワークから、最も収益の高い広告を自動配信するSSPサービスです。　　

http://www.scaleout.jp/ad-generation/

## Getting Started / バナー広告
一般的なバナー広告をアプリやWebサイトに組み込むことが出来ます。

> [Web](./Banner_Ad_Web) / [iOS](./Banner_Ad_iOS) / [Android](./Banner_Ad_Android) / [Unity](./Banner_Ad_Unity) / [Cocos2d-x](./Banner_Ad_Cocos2d-x) / [Titanium](./Banner_Ad_Titanium) / [Monaca](./Banner_Ad_Monaca) / [AMP(Accelerated-Mobile-Pages)](./Banner_Ad_AMP)

## インタースティシャル広告
インタースティシャル広告とは、アプリの上にオーバーレイで表示されるフルスクリーン広告です。

アプリの画面が切り替わるタイミングなどの使用に適しています。

> [iOS](./インタースティシャル_iOSSDK導入ガイド) / [Android](./インタースティシャル_AndroidSDK導入ガイド) / [Unity](./インタースティシャル_UnityPlugin導入ガイド) / [Cocos2d-x](./インタースティシャル_Cocos2d-xPlugin導入ガイド) / [Titanium](./インタースティシャル_TitaniumModule導入ガイド)

## ネイティブ広告
ネイティブ広告は、広告を他のコンテンツと同様に機能させることで、より統一感のあるユーザー体験を提供出来ます。

> [Web](./BrowserSDK導入ガイド) / [iOS / Android](./ネイティブ広告レイアウト)

> (※ Webはバナー広告と同様の実装方法になります)

## 各アドネットワーク提供のSDK連携について
提携しているアドネットワークからネイティブアプリ向けSDKを提供している場合、Ad GenerationのSDKに加え、アドネットワークのSDKや各種必要となるライブラリを参照する必要があります。

アドネットワークのSDKと連携するための注意事項や共通して行って頂く必要がある作業がございます。各アドネットワークのSDKを導入する前に以下をご確認ください。

[アドネットワークのSDKと連携する際の注意事項及び共通手順](./アドネットワークのSDKと連携する際の注意事項及び共通手順)

#### Facebook Audience Network(FAN)との連携方法
「[Audience Network](https://developers.facebook.com/products/app-monetization/audience-network/)」は、Facebook 上でユーザーに表示している広告を Facebook 以外のモバイルアプリ上でも表示出来る広告配信システムです。

##### バナー/インターステシャル広告の表示方法

> [iOS / Android](./FAN_SDK連携)

##### ネイティブ広告の表示方法

> [iOS / Android](./FAN(ネイティブ広告)_SDK連携)

#### AppVadorとの連携方法
「[AppVador](http://www.appvador.com/)」は、モバイルアプリ向け動画広告を配信するサービスです。　

> [Web](./BrowserSDK導入ガイド) / [iOS / Android](./AppVador_SDK連携)

> (※ Webはバナー広告と同様の実装方法になります)

#### FIVEとの連携方法
「[FIVE](https://www.five-corp.com/)」は、モバイルアプリ向け動画広告を配信するサービスです。　

> [iOS / Android](./FIVE_SDK連携)

#### Amazon Mobile Ad Networkとの連携方法
「[Amazon Mobile Ad Network](https://developer.amazon.com/public/ja/apis/earn/mobile-ads)」は、Amazonの提供するモバイルアプリ向けに広告を配信するサービスです。

> [iOS / Android](./AMAN_SDK連携)

## AdMob メディエーションでのAd Generationの広告表示
「[AdMob](https://www.google.co.jp/admob/)」は、Googleの運営する広告配信プラットフォームです。

AdMobから他社の配信元の広告をアプリに配信できる「AdMobメディエーション」の機能を使用してAd Generationの広告を表示する手順です。

##### バナー広告の表示方法

> [iOS / Android](./AdMobメディエーション導入ガイド)

##### インタースティシャル広告の表示方法

> [iOS / Android](./インタースティシャル_AdMobメディエーション導入ガイド)

---
## リファレンス
> [iOS](./Reference_iOS) / [Android](./Reference_Android)

## テスト用の広告枠ID一覧
[こちらからご確認ください。(テスト用の広告枠ID一覧)](./表示確認用テストID一覧)

## iOS App Transport Security(ATS)について
[こちらをご確認ください。(iOS SDK導入時のApp Transport Security(ATS)対応について)](./iOS_ATS)

## リリースノート
> [iOS](./ReleaseNote_iOS) / [Android](./ReleaseNote_Android) / [Unity](./ReleaseNote_Unity) / [Cocos2d-x](./ReleaseNote_Cocos2d-x) / [Titanium](./ReleaseNote_Titanium) / [AdMobメディエーション](./ReleaseNote_AdMobMediation)
