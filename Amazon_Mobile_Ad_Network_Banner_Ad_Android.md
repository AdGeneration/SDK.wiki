# Amazon Mobile Ad Network バナー広告 SDK連携 Android

## はじめに

Amazon Mobile Ad NetworkのSDKと連携し、Amazon Mobile Ad Networkで配信されている広告を表示することができます。  
開発環境としてAndroid Studioを利用し、インストール後の各種設定は準備されていることを前提とした手順となります。

### 対応バージョン

Android 4.0以降

### 導入の流れ

1. SDKをダウンロードします  
↓  
2. プロジェクトにSDKを追加します  
↓  
3. AndroidManifest.xmlの設定を行います  
↓  
4. Google Play Servicesの設定を行います  
↓  
5. SDK連携時の共通作業を行います  
↓  
6. Ad Generationのバナー広告の実装を行います  
↓  
7. proguardの設定を行います  


## 1. SDKをダウンロードする

SDKはこちらからダウンロードしてください。  

[Ad Generation Android SDK ダウンロード](https://github.com/AdGeneration/ADG-Android-SDK/releases)  
(Downloads > `ADG-x.x.x.jar` )  

[Amazon Mobile Ad Network SDK (5.7.1.1) ダウンロード](https://s3-ap-northeast-1.amazonaws.com/ad-generation-adg/files/sdk/aman_sdk_android_5.7.1.1.zip)

## 2. プロジェクトにSDKを追加する

`ADG-x.x.x.jar`及び`amazon-ads-x.x.x.x.jar`(※ x.x.x.xにはバージョンが入ります) をプロジェクトに追加してください。  
追加方法は、[Getting Started / バナー広告](./Banner_Ad_Android)をご参照ください。

## 3. AndroidManifest.xmlを修正する

[Getting Started / バナー広告](./Banner_Ad_Android)をご参照いただき、`AndroidManifest.xml` の修正を行ってください。  

更に、以下の修正を行ってください。

- permissionの追加

  ```xml
  <uses-permission
    android:name = "android.permission.INTERNET" />
  <uses-permission
    android:name = "android.permission.ACCESS_NETWORK_STATE" />
  <uses-permission
    android:name = "android.permission.ACCESS_WIFI_STATE" />
  ```

- activityの追加
  ```xml
  <activity
    android:name = "com.amazon.device.ads.AdActivity"
    android:configChanges = "keyboardHidden|orientation|screenSize"/>
  ```

## 4. Google Play Servicesを設定する

[Getting Started / バナー広告](./Banner_Ad_Android)をご参照ください。

## 5. SDK連携時の共通作業を行う

こちらをご参照ください。  
[アドネットワークのSDKと連携する際の注意事項及び共通手順](./SDK_Mediation_Notes)

## 6. Ad Generationのバナー広告の実装を行う

[Getting Started / バナー広告](./Banner_Ad_Android)をご参照ください。

### 制限事項

以下のプロパティは利用できません。

##### ADG

- adScale

## 7. proguardの設定をする

[Getting Started / バナー広告](./Banner_Ad_Android)をご参照いただき、Ad Generationの設定を追加してください。  
更にAmazon Mobile Ad Networkの設定を行って下さい。

```
-dontwarn com.amazon.device.ads.**
-keep class com.amazon.device.ads.** {*;}
```

## 配信条件について

Amazon Mobile Ad Networkの広告が配信されるためには以下の様な条件が揃っている必要があります。
 1. Amazonアプリが端末にインストールしてあり、ログインしている
 2. 端末で広告ターゲティングがオプトアウトされていない  
   > オプトアウト設定  
   >「Google設定」>「広告」で「インタレストベース広告をオプトアウト」しない

## テストについて

#### テスト用ID

テスト広告の表示に使用するAd Genrationの広告枠IDです。   
このIDをセットしたままアプリをリリースしないようご注意ください。   

|ID|サイズ|配信広告|
|----|----|----|
| 36894 | 横320 x 縦50 または 横300 x 縦250 | Amazon         |
| 36883 | 横320 × 縦50                    | Amazon / Zucks |
| 36880 | 横300 × 縦250                   | Amazon / Zucks |

#### テスト広告の表示

`ADG.setEnableTestMode`を使用することでテストモードで動作させることが可能です。  
テストモードにすると、Amazon Mobile Ad Networkのテスト広告を再生させることができます。  
テストモード時のクリックによる収益は発生しません。  
アプリをリリースするときは必ず本コードは削除してください。  
`start` より前に `true` を設定してください
```java
public void setEnableTestMode(boolean enableTestMode)
```
