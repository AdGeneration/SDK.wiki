# AdMobメディエーション Android SDK バナー広告/インタースティシャル広告

## はじめに

「AdMobメディエーション」の機能を使用してAd Generationの広告を表示することができます。  
AdMobの実装手順に従い、バナー広告またはインタースティシャル広告を導入済みである必要があります。  
開発環境としてAndroid Studioを利用し、インストール後の各種設定は準備されていることを前提とした手順となります。

### 対応バージョン

Android 2.3以降

### 導入の流れ

1. SDKをダウンロードします  
↓  
2. プロジェクトにSDKを追加します  
↓  
3. AndroidManifest.xmlの設定を行います  
↓  
4. AdMobの配信設定を行います  
↓  
5. proguardの設定を行います  

## 1. SDKをダウンロードする

こちらからダウンロードしてください。  

[Android SDK ダウンロード](https://github.com/AdGeneration/ADG-Android-SDK/releases)  
(Downloads > `ADG-x.x.x.jar` )

[AdMobMediation Android SDK ダウンロード](https://github.com/AdGeneration/ADG-AdMobMediation-Android-SDK/releases)  
(Downloads > `ADGAdMobMediation-x.x.x.jar` )

## 2. プロジェクトにSDKを追加する

ダウンロードしたZIPファイルを解凍し、以下のファイルをプロジェクトに追加してください。追加方法は、[Getting Started / バナー広告](./Banner_Ad_Android) をご参照ください。  

```
ADG_AdMobMediation
  ├ Android
  │   └ ADGAdMobMediation-X.X.X.jar
ADG_AndroidSDK
  └ ADG-X.X.X.jar
```
※ X.X.Xには各ファイルのバージョン番号が入ります。

## 3. AndroidManifest.xmlを修正する

[Getting Started / バナー広告](./Banner_Ad_Android)をご参照いただき、`AndroidManifest.xml` の修正を行ってください。  
AdMob導入時に設定済みの設定は不要です。

## 4. AdMobの配信設定を行う

1. ヘッダーメニューの「収益化」をクリックする。
1. 対象のアプリをサイドメニューから選択する。
1. 対象の広告ユニットの「メディエーションを編集」をクリックする。
1. 「eCPM上に並べた広告のソース」の「新しい広告ネットワーク」をクリックする。
1. 「カスタムイベント」を選択し、以下のパラメータを入力する。  
  (`Label`は自由につけて問題ありません。後から変更できないのでご注意ください。)  
1. CPM（$）を入力し、運用しながら適正値に変更してください。  
  (初期値としてAd GenerationのレポートからeCPMを確認し、1.2〜2倍程度を推奨します)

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

以下は、デザイン番号3、並びに、誤タップ検知を設定した場合の例です。

```
locationId=XXXXX&backgroundType=3&closeButtonType=3&preventAccident=true
```

## 5. proguardの設定をする

[Getting Started / バナー広告](./Banner_Ad_Android)をご参照いただき、Ad Generationの設定を追加してください。  
