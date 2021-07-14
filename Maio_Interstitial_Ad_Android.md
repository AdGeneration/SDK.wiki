# Maio Android SDK連携

## はじめに

MaioのSDKと連携し、Maioで配信されている動画広告を表示することができます。  
開発環境としてAndroid Studioを利用し、インストール後の各種設定は準備されていることを前提とした手順となります。  

> 管理画面上で作成する広告枠のサイズは「全画面インタースティシャル」を選択してください。　　


### 対応バージョン

- Android 4.1以降(API Level 16)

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

### Ad Generation SDK  

追加方法は、[Android SDK インタースティシャル広告](./Interstitial_Ad_Android)をご参照ください。  

### Ad Generation Maio Adapter
[Ad Generation Adapter ダウンロード](https://github.com/AdGeneration/ADG-Android-Adapters/archive/master.zip)  
こちらからダウンロードして頂き、 `adg-maioadapter-1.0.1.aar` をプロジェクトに追加してください。  

### Maio SDK  

Maio SDKはGradleを使用して導入してください。

プロジェクトレベルのbuild.gradleファイルを開き、以下のステートメントを追加します。
```
repositories {
    maven{
        url "https://imobile-maio.github.io/maven"
    }
}
```

アプリレベルのbuild.gradleファイルを開き、dependencies配下に以下のステートメントを追加します。

```
dependencies {
    (省略)
    implementation 'com.maio:android-sdk:1.1.7@aar'
}
```

## 2. AndroidManifest.xmlを修正する

[Android SDK インタースティシャル広告](./Interstitial_Ad_Android)をご参照いただき、`AndroidManifest.xml` の修正を行ってください。  

ハードウェアアクセラレーションを有効にしてください。

ハードウェアアクセラレーションを有効にするには、`AndroidManifest.xml`で”android:hardwareAccelerated“属性の値をtrueに設定します。
以下設定例です。

```xml
<application
  android:hardwareAccelerated="true">
    (省略)
</application>
```

## 3. Google Play Servicesを設定する

[Getting Started / バナー広告](./Banner_Ad_Android#3-google-play-servicesを設定する)をご参照ください。

## 4. SDK連携時の共通作業を行う

こちらをご参照ください。  
[アドネットワークのSDKと連携する際の注意事項及び共通手順](./SDK_Mediation_Notes)

## 5. Ad Generationのインタースティシャル広告の実装を行う
[インタースティシャル広告](./Interstitial_Ad_Android)  
をご参照ください。  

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


