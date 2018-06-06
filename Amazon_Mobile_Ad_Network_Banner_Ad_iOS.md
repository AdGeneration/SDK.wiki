# Amazon Mobile Ad Network バナー広告 SDK連携

## はじめに

Amazon Mobile Ad NetworkのSDKと連携し、Amazon Mobile Ad Networkで配信されている広告を表示することができます。  
開発環境にXcodeを使用することを前提とします。

### 対応バージョン

iOS 7.0以降

### 導入の流れ

1. SDKをダウンロードします  
↓  
2. プロジェクトにSDKを追加します  
↓  
3. Ad Generation SDK及びAmazon Mobile Ad Network SDKが参照しているframeworkを追加します  
↓  
4. info.plistの設定の設定をします  
↓  
5. SDK連携時の共通作業を行います  
↓  
6. Ad Generationのバナー広告の実装を行います

## 1. SDKをダウンロードする

#### Ad Generation iOS SDK ダウンロード

[iOS SDK Getting Started / バナー広告](./Banner_Ad_iOS)をご確認ください。

#### Ad Generation Amazon Mobile Ad Network Adapter ダウンロード

[Ad Generation Amazon Mobile Ad Network Adapter ダウンロード](https://github.com/AdGeneration/ADG-iOS-Adapters/raw/master/AmazonMobileAdNetwork/ADGAmazonAd.framework.zip)

#### Amazon Mobile Ad Network SDK ダウンロード

[Amazon Mobile Ad Network SDK (2.2.15.1) ダウンロード](https://github.com/AdGeneration/ADG-iOS-Adapters/raw/master/AmazonMobileAdNetwork/AmazonAd.framework.zip)  

## 2. プロジェクトにSDKを追加する

`ADG.framework` 、`ADGAmazonAd.framework`、`AmazonAd.framework` をプロジェクトに追加してください。  
追加方法は、[Getting Started / バナー広告](./Banner_Ad_iOS) をご参照ください。  

※ 対象外バージョンで動作するアプリの場合は、Optionalの指定してください。

## 3. Ad Generation SDK及びAmazon Mobile Ad Network SDKが参照しているframeworkを追加する

#### Ad Generation  

[Getting Started / バナー広告](./Banner_Ad_iOS) をご参照ください。

#### Amazon Mobile Ad Network

- AdSupport.framework( * )
- CoreLocation.framework( * )
- SystemConfiguration.framework( * )
- CoreTelephony.framework( * )
- MediaPlayer.framework( * )
- EventKit.framework
- EventKitUI.framework
- StoreKit.framework
- JavaScriptCore.framework
- SafariServices.framework

( * ) Ad Generationでも参照しています。AdSupportはOptionalで指定してください。

## 4. info.plistの設定の設定をする

iOS10以降、ユーザーデータにアクセスする場合、その使用目的をInfo.plistに記載する必要があります。（[Apple公式ドキュメント](https://developer.apple.com/library/prerelease/content/documentation/General/Reference/InfoPlistKeyReference/Articles/CocoaKeys.html)）

ユーザーデータにアクセスするため、以下の設定を行ってください。  
使用目的本文は例となりますので、アプリで別の目的で使用する場合等は適宜変更してください。

|key|string|
|----|----|
|NSCalendarsUsageDescription<br /> (Privacy - Calendars Usage Description)|インタラクティブな広告制御のために使用します。|

## 5. SDK連携時の共通作業を行う

こちらをご参照ください。  
[アドネットワークのSDKと連携する際の注意事項及び共通手順](./SDK_Mediation_Notes)

## 6. Ad Generationのバナー広告の実装を行う

[Getting Started / バナー広告](./Banner_Ad_iOS)をご参照ください。

### 制限事項

以下のプロパティは利用できません。

##### ADGManagerViewController

- adScale

## 配信条件について

Amazon Mobile Ad Networkの広告が配信されるためには以下の様な条件が揃っている必要があります。
 1. Amazonアプリが端末にインストールしてあり、ログインしている
 2. 端末で広告ターゲティングがオプトアウトされていない  
   > オプトアウト設定  
   >「設定」>「プライバシー」>「広告」で「追跡型広告を制限」をオフ

## テストについて

#### テスト用ID

テスト広告の表示に使用するAd Genrationの広告枠IDです。   
このIDをセットしたままアプリをリリースしないようご注意ください。   

|ID|サイズ|配信広告|
|----|----|----|
| 36893 | 横320 x 縦50 または 横300 x 縦250 | Amazon         |
| 36884 | 横320 × 縦50                    | Amazon / Zucks |
| 36879 | 横300 × 縦250                   | Amazon / Zucks |

#### テスト広告の表示

`ADGManagerViewController.setEnableTestMode`を使用することでテストモードで動作させることが可能です。  
テストモードにすると、Amazon Mobile Ad Networkのテスト広告を再生させることができます。  
テストモード時のクリックによる収益は発生しません。  
アプリをリリースするときは必ず本コードは削除してください。  
`loadRequest` より前に `YES` を設定してください
```objective-c
- (void)setEnableTestMode:(BOOL)isTest
```
