## SDK連携にあたっての共通作業
アドネットワークのSDKと連携するための注意事項や共通して行って頂く必要がある作業がございます。各アドネットワークのSDKを導入する前に以下をご確認ください。

[アドネットワークのSDKと連携する際の注意事項及び共通手順](./アドネットワークのSDKと連携する際の注意事項及び共通手順)

## SDKの追加

- SDKに関しては個別でお渡しいたします。  
サポートまでお問い合わせください。

## FIVE詳細

## iOS

### 対応iOSバージョン

- 6.0〜

### 必要な外部ファイル

- FiveAd.framework

### 必要なframework

- AdSupport.framework
- AVFoundation.framework
- CoreMedia.framework
- CoreTelephony.framework
- SystemConfiguration.framework

### 無効なプロパティ

-  adScale
-  preventAccidentClick

### info.plistの設定

App Transport Security(ATS)有効時は、info.plistにFIVEのドメイン`fivecdm.com`のhttp通信を許容するように以下の設定を行ってください。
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

### テストモード

下記コードを挿入することでテストモードで動作させることが可能です。  
テストモードにすると、FIVEのテスト広告を再生させることができます。テストモード時のクリックによる収益は発生しません。アプリをリリースするときは必ず本コードは削除してください。

```
// loadRequestより前にsetEnableTestModeでYESを設定する
[adg setEnableTestMode:YES];
```

### バックグラウンド音声について
iOSのデフォルトでは別のアプリでバックグラウンド音声再生中に動画広告を再生すると、バックグラウンド再生中の音声は自動的に停止されます。 ```AVAudioSession``` に ```AVAudioSessionCategoryAmbient``` を設定することでバックグラウンドの再生を続けることができます。
```
@import AVFoundation;

  AVAudioSession *audioSession = [AVAudioSession sharedInstance];
  [audioSession setCategory:AVAudioSessionCategoryAmbient error:nil];

```

## Android

### 対応AndroidOSバージョン

- 4.0〜

### 必要な外部ファイル

- FiveAd-YYYYMMDD.jar  

※ YYYYMMDDにはリリース年月日が入ります。

### 必要な設定

- ハードウェアアクセラレーションが有効になっている必要があります。（デフォルトは有効）

### 必要なpermission

```
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

#### 必要なProguard設定

```
-keep class com.five_corp.ad.** { *; }
```

### 無効なプロパティ

-  adScale
-  preventAccidentClick

### テストモード

下記コードを挿入することでテストモードで動作させることが可能です。  
テストモードにすると、FIVEのテスト広告を再生させることができます。テストモード時のクリックによる収益は発生しません。アプリをリリースするときは必ず本コードは削除してください。

```
// startより前にsetEnableTestModeでtrueを設定する
adg.setEnableTestMode(true);
```

## 検証時の注意事項
本番広告が流れない場合は、以下の点をご確認ください。
- テストモードが有効になっていないか
- Bundle ID (iOS)またはPackage Name (Android)を広告枠申込時と異なるものを使用していないか

Bundle ID (iOS)またはPackage Name (Android)に変更が合った場合は、サポートまでお知らせください。
