# Facebook Audience Network バナー広告/インタースティシャル広告 SDK連携 iOS

## はじめに

Facebook Audience NetworkのSDKと連携し、Facebook Audience Networkで配信されている広告を表示することができます。
開発環境にXcodeを使用することを前提とします。

> 既にAudience Networkを導入済みのお客様は、**2020年3月2日までに、Audience Network SDKを、v5.4.0以上にアップデートしてください。**  
> 上記対応が行われていないアプリについてはAudience Networkの広告配信が停止されます。   
> [Audience NetworkのSDKのアップグレードが必要です](https://www.facebook.com/audiencenetwork/news-and-insights/required-sdk-upgrade-for-audience-network)

### 対応バージョン

iOS 9.0以降 / Xcode 12以降

### 導入の流れ

1. SDKをダウンロードします  
↓  
2. プロジェクトにSDKを追加します  
↓  
3. Ad Generation SDK及びFacebook Audience Network SDKが参照しているframeworkを追加します  
↓  
4. SDK連携時の共通作業を行います  
↓  
5. Ad Generationのバナー広告/インタースティシャル広告の実装を行います

## 1. SDKをダウンロードする

#### Ad Generation iOS SDK ダウンロード

[iOS SDK Getting Started / バナー広告](./Banner_Ad_iOS)をご確認ください。

#### Facebook Audience Network SDK ダウンロード

##### CocoaPodsを使用する
```
pod 'FBAudienceNetwork', '~> 6.2.1'
```

<!-- ##### 手動でインストールする
[Facebook Audience Network SDK (6.2.1) ダウンロード](https://origincache.facebook.com/developers/resources/?id=FBAudienceNetwork-6.2.1.zip)   

`FBSDKCoreKit`または `FBSDKCoreKit_Basics`が必要になります。   
[facebook-ios-sdk (8.2.0) ダウンロード](https://github.com/facebook/facebook-ios-sdk/releases/tag/v8.2.0) -->

**6.0.0以降のご利用の場合、iOS14での広告表示において必須の実装が追加されております。**

詳細は[iOS14での広告表示について](#ios14での広告表示について) 項をご参照ください。

## 2. プロジェクトにSDKを追加する

`ADG.framework` 及び、 `FBAudienceNetwork.framework`, `FBSDKCoreKit.framework`をプロジェクトに追加してください。

追加方法は、[Getting Started / バナー広告](./Banner_Ad_iOS) をご参照ください。  

※ 対象外バージョンで動作するアプリの場合は、Optionalの指定してください。

## 3. Ad Generation SDK及びFacebook Audience Network SDKが参照しているframeworkを追加する

#### Ad Generation  

[Getting Started / バナー広告](./Banner_Ad_iOS) をご参照ください。

#### Facebook Audience Network

以下のframeworkをプロジェクトに追加してください。

- AdSupport.framework( * )
- StoreKit.framework
- CoreMotion.framework
- CoreMedia.framework( * )
- AVFoundation.framework( * )
- AudioToolbox.framework
- libxml2.tbd
- libc++.tbd

( * ) Ad Generationでも参照しています。AdSupportはOptionalで指定してください。

## 4. SDK連携時の共通作業を行う

こちらをご参照ください。  
[アドネットワークのSDKと連携する際の注意事項及び共通手順](./SDK_Mediation_Notes)

## 5. Ad Generationのバナー広告/インタースティシャル広告の実装を行う

[Getting Started / バナー広告](./Banner_Ad_iOS)  
[インタースティシャル広告](./Interstitial_Ad_iOS)  
をご参照ください。

「広告タップ時のアプリ内ブラウザ起動」「動画のインビュー判定」のため、最前面にある`UIViewController`をinit時にセットしてください。

```objc
self.adg = [[ADGManagerViewController alloc] initWithLocationID:@"48547"
                                                        adType:kADG_AdType_Sp
                                            rootViewController:self];
```

### iOS14での広告表示について
`Facebook Audience Network SDK (6.0.0)` 以降より、ユーザーの追跡についての可否によって事前に下記の実装をおこなっていただく必要がございます。

```objectivec
// ユーザーがトラッキングを許可した場合
[FBAdSettings setAdvertiserTrackingEnabled:YES];
 
// ユーザーがトラッキングを拒否した場合
[FBAdSettings setAdvertiserTrackingEnabled:NO];
```

```swift
// ユーザーがトラッキングを許可した場合
FBAdSettings.setAdvertiserTrackingEnabled(true)

// ユーザーがトラッキングを拒否した場合
FBAdSettings.setAdvertiserTrackingEnabled(false)
```

詳細は [公式のご案内ページ](https://developers.facebook.com/docs/audience-network/support/faq/advertising-tracking-enabled/)をご参照ください。

併せて、[公式のサンプルコード](https://developers.facebook.com/docs/app-events/getting-started-app-events-ios/) につきましてもご参照ください。
※ `Get User Consent` 項が該当の箇所となります

### 制限事項

以下のプロパティ及びメソッドは利用できません。

##### ADGManagerViewController

- adScale
- preventAccidentClick

##### ADGManagerViewControllerDelegate

- ADGManagerViewControllerReceiveFiller:

### 広告サイズについて

##### バナー

縦は50ptか90ptを指定してください。  
横は自由です（320以外を指定した場合はFacebook Audience Network側で自動調整が行われます）。

※ フリーサイズ指定方法
```objc
self.adg = [[ADGManagerViewController alloc] initWithLocationID:@"xxxxx"
                                                          adType:kADG_AdType_Free
                                              rootViewController:self];
self.adg.adSize = CGSizeMake(320, 50);
```

レクタングルサイズ(300×250)はネイティブ広告で実装してください。  
[Facebook Audience Network ネイティブ広告 SDK連携](./FacebookAudienceNetwork_Native_Ad_iOS)

## 配信条件について

Facebook Audience Networkの広告が配信されるためには以下の様な条件が揃っている必要があります。
 1. Facebookアプリが端末にインストールしてあり、ログインしている
 2. 端末で広告ターゲティングがオプトアウトされていない  
   > オプトアウト設定  
   >「設定」>「プライバシー」>「広告」で「追跡型広告を制限」をオフ

## テストについて

#### テスト用ID

テスト広告の表示に使用するAd Generationの広告枠IDです。   
このIDをセットしたままアプリをリリースしないようご注意ください。   

| サイズ | テストID | 配信広告1 | 配信広告2 |
|:------|:------:|:------:|------:|
| 320×50 | 26809 | FAN | テスト広告 | 
| インタースティシャル | 26813 | FAN | テスト広告 |

#### テスト広告の表示

下記の手順により実機でテスト広告を表示することが可能です。

1. 以下のコードを追加する。

  ```objective-c
  [FBAdSettings setLogLevel:FBAdLogLevelNotification];
  ```

2. Facebook Audience Networkが配信設定された枠IDをセットして広告のリクエストを行う。
3. ログにテスト広告表示のための指示が出力される。（XXXXXXXXXXXXXXXXXXXに入る文字列は環境によってユニークです）

  ```
  2015-11-30 00:00:00.000 SampleApp[99999:9999999]
   [FBAudienceNetworkLog/FBAdSettings:95]
   When testing your app with Facebook's ad units
   you must specify the device hashed ID to ensure the delivery of test ads,
   add the following code before loading an ad:
   [FBAdSettings addTestDevice:@"XXXXXXXXXXXXXXXXXXX"]
  ```

4. 指示の`[FBAdSettings addTestDevice:@"XXXXXXXXXXXXXXXXXXX"]`の箇所をコード上にペーストする。(アプリのリリース時はペーストしたコードを削除してください)

シミュレータの場合は本番広告は表示されません。  
`addTestDevice` のコードを削除した後もテスト広告が表示される場合は、以下を実行してください。

```objective-c
[FBAdSettings clearTestDevices];
```

## 注意事項

#### 表示速度について

広告クリエイティブによっては読み込みまで時間がかかるケースもございます。  
その回避の為、ロードタイミングをできるだけ早めることを推奨いたします。

#### タップ後の挙動について

Facebook Audience Networkの広告タップ時の動作をカスタマイズすることはできません。以下のいずれの場合もFacebook Audience Networkの仕様に従います。

- アプリ内ブラウザでのWebページ表示
- モーダルでのストア表示
- プレイヤーでの動画再生

#### 動作確認について

以下のような点を踏まえて動作確認を行ってください
- Facebookアプリにログインした端末でFacebook Audience Networkの広告が表示されること
- Facebookアプリにログインしていない端末でFacebook Audience Network以外の広告がスムーズに表示されること
- 広告のタップによる遷移が正常に行われること
