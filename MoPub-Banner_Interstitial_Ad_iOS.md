# MoPub バナー広告 / インタースティシャル広告 SDK連携 iOS

## はじめに

MoPubのSDKと連携し、MoPubで配信されている広告を表示することができます。
開発環境にXcodeを使用することを前提とします。

### 対応バージョン

iOS 10.0以降

### 導入の流れ

1. プロジェクトにSDKを追加します
2. SDK連携時の共通作業を行います
3. Ad Generationのバナー広告/インタースティシャル広告の実装を行います

## 1. プロジェクトにSDKを追加する

#### Ad Generation SDKの追加

[Getting Started / バナー広告](./Banner_Ad_iOS)をご確認ください。

#### MoPub Adapterの追加
[MoPub Adapter ダウンロード](https://github.com/AdGeneration/ADG-iOS-Adapters/archive/master.zip)  

ダウンロード後プロジェクトに追加してください。

#### MoPub iOS SDKの追加

##### CocoaPodsを使用する

```
pod 'mopub-ios-sdk', '~> 5.14.1'
```

##### 手動でインストールする

[MoPub iOS SDK ダウンロード (5.14.1) ](https://github.com/mopub/mopub-ios-sdk/releases/download/5.14.1/mopub-base-5.14.1.zip)

MoPub iOS SDKをダウンロードして解凍し作成された`MoPubSDK`フォルダーをXcode アプリケーショングループにドラッグドロップしてください。

※ "Copy items into destination group's folder"にオプションにチェックが入っているか確認してください。

以下のframeworkをプロジェクトに追加してください。

- AdSupport.framework( * )
- CoreGraphics.framework
- CoreLocation.framework( * )
- CoreTelephony.framework( * )
- SystemConfiguration.framework( * )
- MediaPlayer.framework( * )
- QuartzCore.framework( * )
- EventKit.framework
- EventKitUI.framework
- StoreKit.framework

( * ) Ad Generationでも参照しています。AdSupportはOptionalで指定してください。

> `Include of non-modular header inside framework module ...'`  
> というエラーが発生する場合は、  
> `Build Settings > Apple LLVM x.x - Language - Modules > Allow Non-moduler Inclueds In Framework Modules` を`YES`に設定してください。

## 2. SDK連携時の共通作業を行う

こちらをご参照ください。
[アドネットワークのSDKと連携する際の注意事項及び共通手順](./SDK_Mediation_Notes)

## 3. Ad Generationのバナー広告/インタースティシャル広告の実装を行う

[Getting Started / バナー広告](./Banner_Ad_iOS)  
[インタースティシャル広告](./Interstitial_Ad_iOS)  
をご参照ください。

MoPubの配信には必ず最前面にあるUIViewControllerをセットしてください。

#### ADGManagerViewController
```
@property (nonatomic, assign) UIViewController *rootViewController
```

#### ADGInterstitial
```
@property (nonatomic, assign) UIViewController *rootViewController
```

### 制限事項

- 以下のプロパティ及びメソッドは利用できません。

  - ADGManagerViewController
    - adScale
    - preventAccidentClick

  - ADGManagerViewControllerDelegate
    - ADGManagerViewControllerReceiveFiller:

- バナー広告のサイズの拡大縮小はできません。

## テスト用ID

テスト広告の表示に使用するAd Genrationの広告枠IDです。   
このIDをセットしたままアプリをリリースしないようご注意ください。   

| サイズ | テストID | 配信広告1 | 配信広告2 |
|:------|:------:|:------:|------:|
| 320×50 | 60157 | MoPub | テスト広告 |
| 300×250 | 60161 | MoPub | テスト広告 |
| インタースティシャル | 60156 | MoPub | テスト広告 |
