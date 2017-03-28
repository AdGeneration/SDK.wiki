# FIVE Android SDK連携

## はじめに

FIVEのSDKと連携し、FIVEで配信されている動画広告を表示することができます。  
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

FIVEのSDKは弊社サポートより配付しております。サポートまでお問い合せください。  
[お問い合わせ](<mailto:adg-info@supership.jp>)

## 2. プロジェクトにSDKを追加する

`ADG-x.x.x.jar`及び`FiveAd-YYYYMMDD.jar`(※ YYYYMMDDにはリリース年月日が入ります。) をプロジェクトに追加してください。  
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
更にFIVEの設定を行って下さい。

```
-keep class com.five_corp.ad.** { *; }
```

## テストモード

`ADG.setEnableTestMode`を使用することでテストモードで動作させることが可能です。  
テストモードにすると、FIVEのテスト広告を再生させることができます。  
テストモード時のクリックによる収益は発生しません。  
アプリをリリースするときは必ず本コードは削除してください。  
`start` より前に `true` を設定してください
```java
public void setEnableTestMode(boolean enableTestMode)
```

## 注意事項
本番広告が流れない場合は、以下の点をご確認ください。
- テストモードが有効になっていないか
- Package Nameを広告枠申込時と異なるものを使用していないか

Package Nameに変更が合った場合は、サポートまでお知らせください。
