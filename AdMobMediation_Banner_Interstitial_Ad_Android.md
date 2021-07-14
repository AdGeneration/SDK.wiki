# AdMobメディエーション Android SDK バナー広告/インタースティシャル広告

## はじめに

「AdMobメディエーション」の機能を使用してAd Generationの広告を表示することができます。  
AdMobの実装手順に従い、バナー広告またはインタースティシャル広告を導入済みである必要があります。  
開発環境としてAndroid Studioを利用し、インストール後の各種設定は準備されていることを前提とした手順となります。

### 対応バージョン

- Android 4.1以降(API Level 16)

### 導入の流れ

1. SDKをダウンロードします  
↓  
2. AndroidManifest.xmlの設定を行います  
↓  
3. AdMobの配信設定を行います  
↓  
4. proguardの設定を行います  

## 1. SDKをダウンロードする

こちらからダウンロードしてください。  

- Ad Generation SDK  
  追加方法は、[Getting Started / バナー広告](./Banner_Ad_Android)をご参照ください。  

- AdMobメディエーション用SDK (ADGAdMobMediation-x.x.x.jar)  
  [AdMobMediation Android SDK ダウンロード](https://github.com/AdGeneration/ADG-AdMobMediation-Android-SDK/releases)  
  (Downloads > `ADGAdMobMediation-x.x.x.jar` )

## 2. AndroidManifest.xmlを修正する

[Getting Started / バナー広告](./Banner_Ad_Android)をご参照いただき、`AndroidManifest.xml` の修正を行ってください。  
AdMob導入時に設定済みの設定は不要です。

## 3. AdMobの配信設定を行う

1. 「メディエーション」を選択し、メディエーショングループを作成します  
1. 広告のソースから「カスタム イベントを追加」を選択します  
   ![img](./img/sdk_admobmediation_01.png)  
1. カスタムイベントのラベルとeCPMを入力します  
   (初期値としてAd GenerationのレポートからeCPMを確認し、1.2〜2倍程度を推奨します)  
   ![img](./img/sdk_admobmediation_02.png)  
1. Class NameとParameterに以下の値を入力します  
   ![img](./img/sdk_admobmediation_03.png)  

### バナー広告パラメータ

|Name|Value|
|----|----|
|Class Name|`com.socdm.d.adgeneration.ADGAdMobMediation`|
|Parameter|AdGenerationの広告枠ID|  

### インタースティシャル広告パラメータ

|Name|Value|
|----|----|
|Class Name|`com.socdm.d.adgeneration.ADGAdMobInterstitialMediation`|
|Parameter|`locationId={AdGenerationの枠ID}` (例: `locationId=48549`)|  

※ **Parameterはバナー広告の場合と異なり、_key1=value1&key2=value2_という形式で指定します。locationId以外の設定は「インタースティシャル広告カスタマイズ設定」をご確認ください**

### インタースティシャル広告カスタマイズ設定

Parameterでは枠ID以外にも下記の項目の設定が可能です。

|設定|key|value|説明|
|----|----|----|----|
|背景|backgroundType|デザイン番号|デザインは、[Android インタースティシャル広告](./Interstitial_Ad_Android) からご確認ください。|
|閉じるボタン|closeButtonType|デザイン番号|デザインは、[Android インタースティシャル広告](./Interstitial_Ad_Android) からご確認ください。|
|誤タップ検知|preventAccident|true/false|trueを指定した場合、広告をタップした際にブラウザへ遷移するかどうかの確認アラートを表示します。|
|全画面|fullScreen|true/false|trueを指定した場合、RTBでの全画面インタースティシャル広告を全画面表示に設定します。|

以下は、デザイン番号3、並びに、誤タップ検知を設定した場合の例です。

```
locationId=XXXXX&backgroundType=3&closeButtonType=3&preventAccident=true
```

## 4. proguardの設定をする

[Getting Started / バナー広告](./Banner_Ad_Android)をご参照いただき、Ad Generationの設定を追加してください。  
