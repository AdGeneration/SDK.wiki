# UnityAds iOS SDK連携 インタースティシャル広告

## はじめに

UnityAdsのSDKと連携し、UnityAdsで配信されている広告を表示することができます。
開発環境にXcodeを使用することを前提とします。

> 管理画面上で作成する広告枠のサイズは「全画面インタースティシャル」を選択してください。

### 対応バージョン

iOS 9.0以降

### 導入の流れ

1. プロジェクトにSDKを追加します  
↓  
2. SDK連携時の共通作業を行います  
↓  
3. 広告表示の実装を行います

## 1. プロジェクトにSDKを追加する

#### Ad Generation SDKの追加

[Getting Started / バナー広告](./Banner_Ad_iOS)をご確認ください。

#### UnityAds Adapterの追加

[Ad Generation Adapter ダウンロード](https://github.com/AdGeneration/ADG-iOS-Adapters/archive/master.zip)  
こちらからダウンロードして頂き、 `ADGUnityAds.framework` をプロジェクトに追加してください。

#### UnityAds iOS SDKの追加

##### CocoaPodsを使用する

```
pod 'UnityAds', '~> 3.6.0'
```

##### 手動でインストールする

[UnityAds SDK ダウンロード](https://github.com/Unity-Technologies/unity-ads-ios/releases/download/3.6.0/UnityAds.framework.zip)

ダウンロード後プロジェクトに追加してください。

## 2. SDK連携時の共通作業を行う

こちらをご参照ください。
[アドネットワークのSDKと連携する際の注意事項及び共通手順](./SDK_Mediation_Notes)

## 3. 広告表示の実装を行う

[インタースティシャル広告](./Interstitial_Ad_iOS)をご参照ください。

また、RTBによる広告配信時の全画面インタースティシャルの表示を行う場合、`ADGInterstitial`の`isFullScreen`プロパティに`YES`のセットが必要となります。
```objc
adgInterstitial.isFullscreen = YES;
```

### テスト用ID

テスト広告の表示に使用するAd Genrationの広告枠IDです。   
このIDをセットしたままアプリをリリースしないようご注意ください。   

| サイズ | テストID | 配信広告1 |
|:------|:------:|------:|
| 全画面インタースティシャル | 65630 | UnityAds |

### 制限事項

以下のプロパティ及びメソッドは利用できません。

##### ADGInterstitial

- adScale
- preventAccidentClick
