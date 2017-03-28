# AppVador iOS SDK連携

## はじめに

AppVadorのSDKと連携し、AppVadorで配信されている動画広告を表示することができます。  
開発環境にXcodeを使用することを前提とします。

### 対応バージョン

iOS 7.0以降

### 導入の流れ

1. SDKをダウンロードします  
↓  
2. プロジェクトにSDKを追加します  
↓  
3. Ad Generation SDK及びAppVador SDKが参照しているframeworkを追加します  
↓  
4. SDK連携時の共通作業を行います  
↓  
5. Ad Generationのバナー広告/インタースティシャル広告の実装を行います

## 1. SDKをダウンロードする

こちらからダウンロードしてください。  

[Ad Generation iOS SDK ダウンロード](https://github.com/AdGeneration/ADG-iOS-SDK/releases)  
(Downloads > `ADG.framework.zip` )  

[AppVador SDK (3.08) ダウンロード](https://github.com/appvador/AppVadorSample-3.0-iOS/blob/master/SDK/AppVadorSDK.framework.3.08.zip?raw=true)

## 2. プロジェクトにSDKを追加する

`ADG.framework` 及び、 `AppVadorSDK.framework` をプロジェクトに追加してください。  
追加方法は、[Getting Started / バナー広告](./Banner_Ad_iOS) をご参照ください。  

※ 対象外バージョンで動作するアプリの場合は、Optionalの指定してください。

## 3. Ad Generation SDK及びAppVador SDKが参照しているframeworkを追加する

#### Ad Generation  

[Getting Started / バナー広告](./Banner_Ad_iOS) をご参照ください。

#### AppVador

以下のframeworkをプロジェクトに追加してください。

- AdSupport.framework( * )
- AVFoundation.framework
- CoreMedia.framework
- CoreTelephony.framework( * )
- SystemConfiguration.framework( * )

( * ) Ad Generationでも参照しています。AdSupportはOptionalで指定してください。

## 4. SDK連携時の共通作業を行う

こちらをご参照ください。  
[アドネットワークのSDKと連携する際の注意事項及び共通手順](./SDK_Mediation_Notes)

## 5. Ad Generationのバナー広告/インタースティシャル広告の実装を行う

[Getting Started / バナー広告](./Banner_Ad_iOS)  
[インタースティシャル広告](./Interstitial_Ad_iOS)  
をご参照ください。

配信されるサイズは、いずれも16:9サイズ比の動画となります。

### 制限事項

以下のプロパティ及びメソッドは利用できません。

##### ADGManagerViewController

- adScale
- preventAccidentClick

##### ADGManagerViewControllerDelegate

- ADGManagerViewControllerOpenUrl:

## テスト用ID

テスト広告の表示に使用するAd Genrationの広告枠IDです。   
このIDをセットしたままアプリをリリースしないようご注意ください。   

|ID|説明|配信広告|
|----|----|----|
|26493|横300 x 縦180| AppVador |
|26812|横300 x 縦180| AppVador / Zucks |
|26811|インタースティシャル| AppVador / Zucks |
