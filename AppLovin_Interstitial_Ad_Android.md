# AppLovin Android SDK連携 インタースティシャル広告

## はじめに

AppLovinのSDKと連携し、AppLovinで配信されている動画広告を表示することができます。  
開発環境としてAndroid Studioを利用し、インストール後の各種設定は準備されていることを前提とした手順となります。

> 管理画面上で作成する広告枠のサイズは「全画面インタースティシャル」を選択してください。

### 対応バージョン

Android 5.0以降

### 導入の流れ

1. プロジェクトにSDKを追加します  
↓  
2. AndroidManifest.xmlの設定を行います  
↓  
3. Google Play Servicesの設定を行います  
↓  
4. SDK連携時の共通作業を行います  
↓  
5. Ad Generationのインタースティシャル広告の実装を行います  
↓  
6. proguardの設定を行います  

## 1. プロジェクトにSDKを追加します  

### Ad Generation SDKの追加
  
[Getting Started / バナー広告](./Banner_Ad_Android#3-google-play-servicesを設定する)をご参照ください。

### Ad Generation AppLovin Adapterの追加
[Ad Generation Adapterをダウンロード](https://github.com/AdGeneration/ADG-Android-Adapters/archive/master.zip)  
こちらからダウンロードして頂き、 `adg-applovinadapter-x.x.x.aar` をプロジェクトに追加してください。

### AppLovin SDKの追加
  
AppLovin SDK の追加には下記をbuild.gradleに追加して下さい。

```xml
dependencies {
  compile 'com.applovin:applovin-sdk:8.0.1'
  ...
}
```

## 2. AndroidManifest.xmlを修正する

ハードウェアアクセラレーションを有効にしてください。  
ハードウェアアクセラレーションを有効にするには、`AndroidManifest.xml`で”android:hardwareAccelerated“属性の値をtrueに設定します。
以下設定例です。

```xml
<application
  android:hardwareAccelerated="true">
    (省略)
</application>
```

次に、以下のactivityの追加を行ってください。

```xml
<activity
  android:name="com.applovin.adview.AppLovinInterstitialActivity"
  android:configChanges="orientation|screenSize" />
```

## 3. Google Play Servicesを設定する

[Getting Started / バナー広告](./Banner_Ad_Android#3-google-play-servicesを設定する)をご参照ください。

## 4. SDK連携時の共通作業を行う

こちらをご参照ください。  
[アドネットワークのSDKと連携する際の注意事項及び共通手順](./SDK_Mediation_Notes)

## 5. Ad Generationのインタースティシャル広告の実装を行う
[インタースティシャル広告](./Interstitial_Ad_Android)をご参照ください。

また、RTBによる広告配信時の全画面インタースティシャルの表示を行う場合、`ADGInterstitial`の`setFullScreen`メソッドを呼び出し`true`のセットが必要となります。

```java
adgInterstitial.setFullScreen(true);
```

### 制限事項

以下のプロパティは利用できません。

##### ADGInterstitial

- adScale
- preventAccidentClick

## 6. proguardの設定をする

[Getting Started / バナー広告](./Banner_Ad_Android)をご参照いただき、Ad Generationの設定を追加してください。  

AppLovin SDKのための設定を追加してください。

```
-dontwarn com.applovin.**
-keep class com.applovin.** { *; }
-keep class com.google.android.gms.ads.identifier.** { *; }
```

## AppLovinの設定(※任意)
AppLovinのManual内に公開されているパフォーマンスを上げる方法ですが、必須ではありません。  

```xml
<!-- These permissions are strongly recommended and will result in higher performance -->
<uses-permission
    android:name="android.permission.WRITE_EXTERNAL_STORAGE"
    android:maxSdkVersion="18" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />

```

