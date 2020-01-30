# AdMobメディエーション iOS SDK バナー広告/インタースティシャル広告

## はじめに

「AdMobメディエーション」の機能を使用してAd Generationの広告を表示することができます。  
AdMobの実装手順に従い、バナー広告またはインタースティシャル広告を導入済みである必要があります。  
開発環境にXcodeを使用することを前提とします。  

### 対応バージョン

iOS 8.0以降

### 導入の流れ

1. SDKをダウンロードします  
↓  
2. プロジェクトにSDKを追加します  
↓  
3. Ad Generation SDKが参照しているframeworkを追加します  
↓  
4. Build Setting > Other Linker Flagsの設定を行います  
↓  
5. AdMobの配信設定を行います

## 1. SDKをダウンロードする

iOS SDKのダウンロード方法は、[iOS SDK Getting Started / バナー広告](./Banner_Ad_iOS)をご確認ください。

また、AdMobメディエーション用SDKをダウンロードしてください。  

[AdMobMediation iOS SDK ダウンロード](https://github.com/AdGeneration/ADG-AdMobMediation-iOS-SDK/releases)  
(Downloads > `ADG-AdMobMediation-iOS.zip` )

## 2. プロジェクトにSDKを追加する

ダウンロードしたZIPファイルを解凍し、以下のファイルをプロジェクトに追加してください。追加方法は、[Getting Started / バナー広告](./Banner_Ad_iOS) をご参照ください。  

```
ADGAdMobMediation.h
ADGAdMobInterstitialMediation.h
libADGAdMobMediationX.X.X.a
```

## 3. Ad Generation SDKが参照しているframeworkを追加する

[Getting Started / バナー広告](./Banner_Ad_iOS) をご参照ください。

## 4. Build Setting > Other Linker Flagsの設定を行う

Xcodeのプロジェクトナビゲータからプロジェクトファイルを選択し、  
"TARGETS" > アプリケーションスキーマ > "Build Settings"タブ > "Linking" > "Other Linker Flags"に"-ObjC"を追加してください。
![IMG](./img/sdk_ios_img001.png)

## 5. AdMobの配信設定を行う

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
|Class Name|`ADGAdMobMediation`|
|Parameter|AdGenerationの広告枠ID (例: `48547`)|  

### インタースティシャル広告パラメータ

|Name|Value|
|----|----|
|Class Name|`ADGAdMobInterstitialMediation`|
|Parameter|`locationId={AdGenerationの枠ID}` (例: `locationId=48549`)|  

※ **Parameterはバナー広告の場合と異なり、_key1=value1&key2=value2_という形式で指定します。locationId以外の設定は「インタースティシャル広告カスタマイズ設定」をご確認ください**

### インタースティシャル広告カスタマイズ設定

Parameterでは枠ID以外にも下記の項目の設定が可能です。

|設定|key|value|説明|
|----|----|----|----|
|背景|backgroundType|デザイン番号|デザインは、[iOS インタースティシャル広告](./Interstitial_Ad_iOS) からご確認ください。|
|閉じるボタン|closeButtonType|デザイン番号|デザインは、[iOS インタースティシャル広告](./Interstitial_Ad_iOS) からご確認ください。|
|誤タップ検知|preventAccident|true/false|trueを指定した場合、広告をタップした際にブラウザへ遷移するかどうかの確認アラートを表示します。|
|全画面|fullScreen|true/false|trueを指定した場合、RTBでの全画面インタースティシャル広告を全画面表示に設定します。|

以下は、デザイン番号3、並びに、誤タップ検知を設定した場合の例です。

```
locationId=XXXXX&backgroundType=3&closeButtonType=3&preventAccident=true
```
