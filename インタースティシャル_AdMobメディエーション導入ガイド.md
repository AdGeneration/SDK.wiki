* [ReleaseNote](https://github.com/AdGeneration/sdk/wiki/AdMob%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A8%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3_ReleaseNote)
* 本マニュアルはAdMobのインタースティシャル広告が導入済みであることを前提としています。  
https://developers.google.com/mobile-ads-sdk/docs/admob/advanced?hl=ja#play

## ファイルのダウンロード

https://github.com/AdGeneration/sdk/archive/master.zip


## Android

* 対象：Android2.3 以降
* 開発環境としてAndroid Studioを利用し、インストール後の各種設定は準備されていることを前提とした手順となります。

### 1.SDKのインストール

libsディレクトリに下記のファイルをコピーする。（libsディレクトリがない場合は作成してください）

* ADG_AndroidSDK/ADG-X.X.X.jar
* ADG_AdMobMediation/Android/ADGAdMobMediation-X.X.X.jar  
※ X.X.Xには各ファイルのバージョン番号が入ります。

### 2.AndroidManifest.xmlの設定

以下の設定をAndroidManifest.xmlに追加します。

#### Activityの設定

    <activity android:name="com.socdm.d.adgeneration.ADGClickWebView"
              android:configChanges="orientation|keyboardHidden" />

#### permissionの設定

AdMobバナー広告の導入時点で設定済の場合は追加不要です。

    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />

### 3.AdMob管理画面での設定

1. ヘッダーメニューの「収益化」をクリックする。
1. 対象のアプリをサイドメニューから選択する。
1. 対象の広告ユニットの「メディエーションを編集」をクリックする。
1. 「eCPM上に並べた広告のソース」の「新しい広告ネットワーク」をクリックする。
1. 「カスタムイベント」を選択し、以下を入力する。  
  ・Class Name：com.socdm.d.adgeneration.ADGAdMobInterstitialMediation  
  ・Label：自由につけて問題ありません。後から変更できないのでご注意ください。  
  ・Parameter：locationId=XXXXX  
  　※ XXXXXの箇所にAdGenerationの枠IDを記述してください。  
  　※ **バナー広告の場合と異なり、_key1=value1&key2=value2_という形式で指定します。locationId以外の設定は「設定のカスタマイズ」をご確認ください**  
1. CPM（$）は仮の値（例：1.00）を入力し、運用しながら適正値に変更してください。


### 4.設定のカスタマイズ

Parameterでは枠ID以外にも下記の項目の設定が可能です。

* 背景 / 閉じるボタン

デザイン番号を指定してください。  
[デフォルトパーツ](https://github.com/AdGeneration/sdk/wiki/インタースティシャル_デフォルトパーツ)

<pre>
backgroundType=1
</pre>
<pre>
closeButtonType=1
</pre>

背景、閉じるボタン共にオリジナルの画像に差し替えることが可能です。  
詳しくは下記をご参照ください。  
[Androidカスタムパーツ](https://github.com/AdGeneration/sdk/wiki/インタースティシャル_iOSSDK導入ガイド#5-カスタムパーツ)

* 誤タップ検知

trueを指定した場合、広告をタップした際にブラウザへ遷移するかどうかの確認アラートを表示します。

<pre>
preventAccident=true
</pre>

#### 実装例

デザイン番号3、並びに、誤タップ検知を設定した場合。

<pre>
locationId=XXXXX&backgroundType=3&closeButtonType=3&preventAccident=true
</pre>

## iOS

* 対象：iOS6.0〜
* GoogleMobileAdsSdkiOS-7.0.0にて動作確認済み
* 開発環境としてXcodeを利用し、iOSアプリケーション開発に必要な環境がインストールされていることを前提としています。

### 1.SDKのインストール

ビルド設定のOther Linker Flagsに-ObjCを指定した後、以下のファイルをXcodeでプロジェクトに追加してください。

* ADG_AdMobMediation/iOS/libADGAdMobMediationX.X.X.a
* ADG_AdMobMediation/iOS/ADGAdMobInterstitialMediation.h
* ADG_iOSSDKフォルダ内のADG.framework

※ X.X.XにはAdGenerationのAdMobメディエーション用ファイルのバージョン番号が入ります。

合わせましてADG_iOSSDKのフォルダにあるADG-Resources.bundleをXcodeより追加してください。  
ADG-Resources.bundleはADG.framework/Resourcesにあります。  
インタースティシャル表示用の画像素材となります。

### 2.frameworkの追加

以下のframeworkをプロジェクトに追加
（AdMobのSDK導入時点で追加済みのものは再追加不要です）

* SystemConfiguration.framework
* CoreTelephony.framework
* MediaPlayer.framework
* Security.framework
* QuartzCore.framework
* AdSupport.framework
* CoreGraphics.framework

※ AdSupport.frameworkはOptionalで追加

### 3.AdMob管理画面での設定

1. ヘッダーメニューの「収益化」をクリックする。
1. 対象のアプリをサイドメニューから選択する。
1. 対象の広告ユニットの「メディエーションを編集」をクリックする。
1. 「eCPM上に並べた広告のソース」の「新しい広告ネットワーク」をクリックする。
1. 「カスタムイベント」を選択し、以下を入力する。  
  ・Class Name：ADGAdMobInterstitialMediation  
  ・Label：自由につけて問題ありません。後から変更できないのでご注意ください。   
  ・Parameter：locationId=XXXXX  
　  ※ XXXXXの箇所にAdGenerationの枠IDを記述してください。  
　  ※ **バナー広告の場合と異なり、_key1=value1&key2=value2_という形式で指定します。locationId以外の設定は「設定のカスタマイズ」をご確認ください**
1. CPM（$）は仮の値（例：1.00）を入力し、運用しながら適正値に変更してください。

### 4.設定のカスタマイズ

Parameterでは枠ID以外にも下記の項目の設定が可能です。

* 背景 / 閉じるボタン

デザイン番号を指定してください。  
[デフォルトパーツ](https://github.com/AdGeneration/sdk/wiki/インタースティシャル_デフォルトパーツ)

<pre>
backgroundType=1
</pre>
<pre>
closeButtonType=1
</pre>

背景、閉じるボタン共にオリジナルの画像に差し替えることが可能です。  
詳しくは下記をご参照ください。  
[iOSカスタムパーツ](https://github.com/AdGeneration/sdk/wiki/インタースティシャル_iOSSDK導入ガイド#5-カスタムパーツ)

* 誤タップ検知

trueを指定した場合、広告をタップした際にブラウザへ遷移するかどうかの確認アラートを表示します。

<pre>
preventAccident=true
</pre>

#### 実装例

デザイン番号3、並びに、誤タップ検知を設定した場合。

<pre>
locationId=XXXXX&backgroundType=3&closeButtonType=3&preventAccident=true
</pre>
