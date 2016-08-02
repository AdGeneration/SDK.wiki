* [ReleaseNote](https://github.com/AdGeneration/sdk/wiki/AdMob%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A8%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3_ReleaseNote)
* 本マニュアルはAdMobのバナー広告が導入済みであることを前提としています。  
https://developers.google.com/mobile-ads-sdk/docs/admob/fundamentals?hl=ja
* 広告ローテーションはAdMobで制御されるため、AdGenerationではOFFにしてください。

## ファイルのダウンロード

https://github.com/AdGeneration/sdk/archive/master.zip


## Android

* 対象OS：Android 2.3 以降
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
  ・Class Name：com.socdm.d.adgeneration.ADGAdMobMediation  
  ・Label：自由につけて問題ありません。後から変更できないのでご注意ください。  
  ・Parameter：AdGenerationの広告枠ID  
1. CPM（$）は0.20を入力し、運用しながら適正値に変更してください。

## iOS

* 対象：iOS7.0〜
* GoogleMobileAdsSdkiOS-7.8.1にて動作確認済み
* 開発環境としてXcodeを利用し、iOSアプリケーション開発に必要な環境がインストールされていることを前提としています。

### 1.SDKのインストール

ビルド設定のOther Linker Flagsに-ObjCを指定した後、以下のファイルをXcodeでプロジェクトに追加してください。

* ADG_AdMobMediation/iOS/libADGAdMobMediationX.X.X.a
* ADG_AdMobMediation/iOS/ADGAdMobMediation.h
* ADG_iOSSDKフォルダ内のADG.framework

※ X.X.XにはAdGenerationのAdMobメディエーション用ファイルのバージョン番号が入ります。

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
  ・Class Name：ADGAdMobMediation  
  ・Label：自由につけて問題ありません。後から変更できないのでご注意ください。  
  ・Parameter：AdGenerationの広告枠ID  
1. CPM（$）は0.20を入力し、運用しながら適正値に変更してください。
