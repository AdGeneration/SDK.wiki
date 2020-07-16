# FIVE iOS SDK連携

## はじめに

FIVEのSDKと連携し、FIVEで配信されている動画広告を表示することができます。  
開発環境にXcodeを使用することを前提とします。

### 対応バージョン

iOS 9.0以降

### 導入の流れ

1. SDKをダウンロードします  
↓  
2. プロジェクトにSDKを追加します  
↓  
3. Ad Generation SDK及びFIVE SDKが参照しているframeworkを追加します  
↓  
4. SDK連携時の共通作業を行います  
↓  
5. Ad Generationのバナー広告/インタースティシャル広告の実装を行います

## 1. SDKをダウンロードする

#### Ad Generation iOS SDK ダウンロード

[iOS SDK Getting Started / バナー広告](./Banner_Ad_iOS)をご確認ください。

#### FIVE iOS SDK ダウンロード

弊社では v20200427 のFIVESDKをサポートしております。下記よりダウンロードしてください。  
[DL](https://s3-ap-northeast-1.amazonaws.com/fivecdm-public/release-sdk/ios/20200427/FiveAd.framework-20200427.zip)

## 2. プロジェクトにSDKを追加する

`ADG.framework` 及び、 `FiveAd.framework` をプロジェクトに追加してください。  
追加方法は、[Getting Started / バナー広告](./Banner_Ad_iOS) をご参照ください。  

※ 対象外バージョンで動作するアプリの場合は、Optionalの指定してください。

## 3. Ad Generation SDK及びFIVE SDKが参照しているframeworkを追加する

[Getting Started / バナー広告](./Banner_Ad_iOS) をご参照ください。

※ FIVE SDK 参照framework

- AdSupport.framework
- AVFoundation.framework
- CoreMedia.framework
- CoreTelephony.framework
- SystemConfiguration.framework
- AudioToolbox.framework
- WebKit.framework
- StoreKit.framework

## 4. SDK連携時の共通作業を行う

こちらをご参照ください。  
[アドネットワークのSDKと連携する際の注意事項及び共通手順](./SDK_Mediation_Notes)

## 5. Ad Generationのバナー広告/インタースティシャル広告の実装を行う

[Getting Started / バナー広告](./Banner_Ad_iOS)  
[インタースティシャル広告](./Interstitial_Ad_iOS)  
をご参照ください。

配信されるサイズは、いずれも16:9サイズ比の動画となります。

### 制限事項

以下のプロパティは利用できません。

##### ADGManagerViewController

- adScale
- preventAccidentClick

## バックグラウンド音声について

iOSのデフォルトでは別のアプリでバックグラウンド音声再生中に動画広告を再生すると、バックグラウンド再生中の音声は自動的に停止されます。 `AVAudioSession` に `AVAudioSessionCategoryAmbient` を設定することでバックグラウンドの再生を続けることができます。

```objective-c
@import AVFoundation;

AVAudioSession *audioSession = [AVAudioSession sharedInstance];
[audioSession setCategory:AVAudioSessionCategoryAmbient error:nil];
```

## テストモード

`ADGManagerViewController.setEnableTestMode`を使用することでテストモードで動作させることが可能です。  
テストモードにすると、FIVEのテスト広告を再生させることができます。  
テストモード時のクリックによる収益は発生しません。  
アプリをリリースするときは必ず本コードは削除してください。  
`loadRequest` より前に `YES` を設定してください
```objective-c
- (void)setEnableTestMode:(BOOL)isTest
```

## 注意事項
- 本番広告が流れない場合は、以下の点をご確認ください。
  - テストモードが有効になっていないか
  - Bundle IDを広告枠申込時と異なるものを使用していないか
    Bundle IDに変更があった場合は、サポートまでお知らせください。

- App Transport Security(ATS)

  **2016年2月5日以前にご提供したFiveAd.framework** で、App Transport Security(ATS)有効時は、info.plistにFIVEのドメイン`fivecdm.com`のhttp通信を許容するように以下の設定を行ってください。  
  **2016年2月6日以降にご提供したFiveAd.framework** では、https通信に対応されたため不要です。
  ```xml
  <key>NSAppTransportSecurity</key>
  <dict>
    <key>NSExceptionDomains</key>
    <dict>
      <key>fivecdm.com</key>
      <dict>
        <key>NSExceptionAllowsInsecureHTTPLoads</key>
        <true/>
      </dict>
    </dict>
  </dict>
  ```
