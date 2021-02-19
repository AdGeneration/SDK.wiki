# AppLovin iOS SDK連携 インタースティシャル広告

## はじめに

AppLovinのSDKと連携し、AppLovinで配信されている広告を表示することができます。
開発環境にXcodeを使用することを前提とします。

> 管理画面上で作成する広告枠のサイズは「全画面インタースティシャル」を選択してください。

### 対応バージョン

iOS 9.0以降

### 導入の流れ

1. プロジェクトにSDKを追加します  
↓  
2. SDK連携時の共通作業を行います  
↓  
3. 例を参考に広告表示の実装を行います

## 1. プロジェクトにSDKを追加する

### Ad Generation SDKの追加

[Getting Started / バナー広告](./Banner_Ad_iOS)をご確認ください。

### Ad Generation AppLovin Adapterの追加

[Ad Generation Adapterをダウンロード](https://github.com/AdGeneration/ADG-iOS-Adapters/archive/master.zip)  
こちらからダウンロードして頂き、 `ADGAppLovin.framewrok` をプロジェクトに追加してください。

### AppLovin iOS SDKの追加

##### CocoaPodsを使用する

```ruby
pod 'AppLovinSDK', '~> 6.15.2'
```

##### 手動でインストールする

[AppLovin iOS SDK ダウンロード](https://bintray.com/applovin/iOS/sdk_ios/release_6_15_2)

ダウンロード後プロジェクトに追加してください。

以下のframeworkをプロジェクトに追加してください。

- AdSupport.framework( * )
- AVFoundation.framework( * )
- CoreGraphics.framework
- CoreMedia.framework( * )
- CoreTelephony.framework( * )
- StoreKit.framework
- SystemConfiguration.framework( * )
- WebKit.framework( * )
- libz.tbd


( * ) Ad Generationでも参照しています。AdSupportはOptionalで指定してください。

## 2. SDK連携時の共通作業を行う

こちらをご参照ください。
[アドネットワークのSDKと連携する際の注意事項及び共通手順](./SDK_Mediation_Notes)

## 3. 広告表示の実装を行う

[インタースティシャル広告](./Interstitial_Ad_iOS)をご参照ください。

また、RTBによる広告配信時の全画面インタースティシャルの表示を行う場合、`ADGInterstitial`の`isFullScreen`プロパティに`YES`のセットが必要となります。

```objc
adgInterstitial.isFullscreen = YES;
```

### 制限事項

以下のプロパティ及びメソッドは利用できません。

##### ADGInterstitial

- adScale
- preventAccidentClick