## SDK連携にあたっての共通作業
アドネットワークのSDKと連携するための注意事項や共通して行って頂く必要がある作業がございます。各アドネットワークのSDKを導入する前に以下をご確認ください。

[アドネットワークのSDKと連携する際の注意事項及び共通手順](./アドネットワークのSDKと連携する際の注意事項及び共通手順)

## SDKの追加

「Facebook広告（FAN) SDK」は以下よりダウンロードしてください。

 - iOS版　
  - [FBAudienceNetwork.framework ver4.18.0](https://origincache.facebook.com/developers/resources/?id=FacebookSDKs-iOS-4.18.0.zip)
 - Android版
  - [AudienceNetwork.jar ver4.9.0](https://origincache.facebook.com/developers/resources/?id=facebook-android-sdk-4.9.0.zip)  
 （AudienceNetwork/binフォルダ配下です）

## Facebook Audience Network（FAN）詳細

### 表示速度について

- 広告クリエイティブによっては読み込みまで時間がかかるケースもございます。  
その回避の為、ロードタイミングをできるだけ早めることを推奨いたします。

### タップ後の挙動について

- FAN広告のタップ時の動作をカスタマイズすることはできません。  
- いずれの場合もFANの仕様に従います。
    - アプリ内ブラウザでのWebページ表示
    - モーダルでのストア表示
    - プレイヤーでの動画再生

### テストについて

実機でのFANの広告はFacebookユーザーとしてのターゲティングができたときに表示されます。  
下記の三つをご確認ください。

- Facebookアプリにログインした端末でFANの広告が表示されること。
- Facebookアプリにログインしていない端末でFAN以外の広告がスムーズに表示されること。
- 広告のタップによる開閉が正常に行われること。

シミュレータ/エミュレータの場合は必ずテスト広告が表示されます。  
ターゲティングについて詳しくは[オーディエンスネットワークのよくある質問](https://developers.facebook.com/docs/audience-network/faq?locale=ja_JP)に記載されています。
​
## iOS

### 対応iOSバージョン

- 7.0〜

### サイズ指定

- インタースティシャル
- 縦50pxバナー / 縦90pxバナー
    - 縦は50pxか90pxを指定してください。横は自由です（320以外を指定した場合はFAN側で自動調整が行われます）。
- カルーセル（横は可変ですが、縦は100、120、300、400のいずれかとしてください）

```
// iOSでのサイズ指定例
@"adtype" : @(kADG_AdType_Free),
@"w" : @(320),
@"h" :@(50)
```

### 必要なframework

- AdSupport.framework
- StoreKit.framework
- CoreMotion.framework
- CoreMedia.framework
- AVFoundation.framework
- AudioToolbox.framework
- libxml2.tbd
- libc++.tbd

### 無効なプロパティ

- adScale
- preventAccidentClick

### 無効なdelegate

- ADGManagerViewControllerOpenUrl
- ADGManagerViewControllerReceiveFiller

### テスト広告の表示

下記の手順により実機でテスト広告を表示することが可能です。

- FANが配信設定された枠IDをセットして広告のリクエストを行う。
- ログにテスト広告表示のための指示が出力される。（XXXXXXXXXXXXXXXXXXXに入る文字列は環境によってユニークです）

```
2015-11-30 00:00:00.000 SampleApp[99999:9999999] [FBAudienceNetworkLog/FBAdSettings:95] When testing your app with Facebook's ad units you must specify the device hashed ID to ensure the delivery of test ads, add the following code before loading an ad: [FBAdSettings addTestDevice:@"XXXXXXXXXXXXXXXXXXX"]
```

- 指示の[FBAdSettings addTestDevice:@"XXXXXXXXXXXXXXXXXXX"]の箇所をコード上にペーストする。
- アプリのリリース時はペーストしたコードを削除してください。

### テスト用ID

- 横320 x 縦50：26809
- インタースティシャル：26813

テスト広告の表示に使用するAdGenrationの広告枠IDです。  
このIDをセットしたままアプリをリリースしないようご注意ください。

## Android

### 対応AndroidOSバージョン

- 4.0.3〜

### サイズ指定

- インタースティシャル
- 縦50pxバナー / 縦90pxバナー
    - 縦は50pxか90pxを指定してください。横は自由です（FAN側で自動調整が行われます）。
- カルーセル（横は可変ですが、縦は100、120、300、400のいずれかとしてください）

```
// Androidでのサイズ指定例
adg.setAdFrameSize(AdFrameSize.FREE.setSize(320, 50));
```

### 必要なpermission

```
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
```

### 必要なActivity

```
<activity android:name="com.facebook.ads.InterstitialAdActivity" android:configChanges="keyboardHidden|orientation|screenSize" />
```

### Proguard設定

Proguard適用後の広告表示についても必ずご確認ください。

```
-keep class com.facebook.ads.** { *;}
```

### 無効なプロパティ

-  adScale

### 無効なListener

- onOpenUrl
- preventAccidentClick

### テスト広告の表示

下記の手順により実機でテスト広告を表示することが可能です。

- FANが配信設定された枠IDをセットして広告のリクエストを行う。
- ログにテスト広告表示のための指示が出力される。（XXXXXXXXXXXXXXXXXXXに入る文字列は環境によってユニークです）

```
11-30 00:00:00.000: D/AdSettings(1759): Test mode device hash: XXXXXXXXXXXXXXXXXXX
11-30 00:00:00.000: D/AdSettings(1759): When testing your app with Facebook's ad units you must specify the device hashed ID to ensure the delivery of test ads, add the following code before loading an ad: AdSettings.addTestDevice("XXXXXXXXXXXXXXXXXXX");
```

- 指示のAdSettings.addTestDevice("XXXXXXXXXXXXXXXXXXX");の箇所をコード上にペーストする。
- アプリのリリース時はペーストしたコードを削除してください。

### テスト用ID

- 横320 x 縦50：26807
- インタースティシャル：26808

テスト広告の表示に使用するAdGenrationの広告枠IDです。  
このIDをセットしたままアプリをリリースしないようご注意ください。
