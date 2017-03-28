# AppVador Android SDK連携

## はじめに

AppVadorのSDKと連携し、AppVadorで配信されている動画広告を表示することができます。  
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
6. Ad Generationのバナー広告/インタースティシャル広告の実装を行います  
↓  
7. proguardの設定を行います  

## 1. SDKをダウンロードする

こちらからダウンロードしてください。  

[Ad Generation Android SDK ダウンロード](https://github.com/AdGeneration/ADG-Android-SDK/releases)  
(Downloads > `ADG-x.x.x.jar` )  

[AppVador SDK (3.05) ダウンロード](https://github.com/appvador/AppVadorSample-3.0-Android/blob/4ff4da1d12f57f0b7e6b05e3e87c13322d4093c4/SDK/AppVadorSDK-3.05.jar?raw=true)

## 2. プロジェクトにSDKを追加する

`ADG-x.x.x.jar`及び`AppVadorSDK-x.xx.jar`をプロジェクトに追加してください。  
追加方法は、[Getting Started / バナー広告](./Banner_Ad_Android)をご参照ください。

## 3. AndroidManifest.xmlを修正する

[Getting Started / バナー広告](./Banner_Ad_Android)をご参照いただき、`AndroidManifest.xml` の修正を行ってください。  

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
  android:name="com.appvador.ads.FullscreenActivity"
  android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize" />
```

## 4. Google Play Servicesを設定する

[Getting Started / バナー広告](./Banner_Ad_Android)をご参照ください。

## 5. SDK連携時の共通作業を行う

こちらをご参照ください。  
[アドネットワークのSDKと連携する際の注意事項及び共通手順](./SDK_Mediation_Notes)

## 6. Ad Generationのバナー広告/インタースティシャル広告の実装を行う

[Getting Started / バナー広告](./Banner_Ad_Android)  
[インタースティシャル広告](./Interstitial_Ad_Android)  
をご参照ください。

配信されるサイズは、いずれも16:9サイズ比の動画となります。

### 制限事項

以下のプロパティは利用できません。

##### ADG

- adScale
- preventAccidentClick

## 7. proguardの設定をする

[Getting Started / バナー広告](./Banner_Ad_Android)をご参照いただき、Ad Generationの設定を追加してください。  
更にAppVadorの設定を行って下さい。

```
-keepclassmembers class com.appvador.** { public *; }
-keep public class com.appvador.**
```

## テスト用ID

テスト広告の表示に使用するAd Genrationの広告枠IDです。   
このIDをセットしたままアプリをリリースしないようご注意ください。   

|ID|説明|配信広告|
|----|----|----|
|26494|横300 x 縦180| AppVador |
|26805|横300 x 縦180| AppVador / Zucks |
|26803|インタースティシャル| AppVador / Zucks |
