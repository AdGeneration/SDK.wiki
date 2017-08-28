# Facebook Audience Network バナー広告/インタースティシャル広告 SDK連携 Android

## はじめに

Facebook Audience NetworkのSDKと連携し、Facebook Audience Networkで配信されている広告を表示することができます。
開発環境としてAndroid Studioを利用し、インストール後の各種設定は準備されていることを前提とした手順となります。

> 既にAudience Networkを導入済みのお客様は、**2017年11月1日までに、Audience Network SDKを、v4.23以上にアップデートしてください。**  
> 上記対応が行われていないアプリについてはAudience Networkの広告配信が停止されます。  
> ([Audience Networkのパブリッシャーと開発者の皆様へ。必要な変更について](https://www.facebook.com/audiencenetwork/news-and-insights/required-changes-for-audience-network-publishers))  

### 対応バージョン

Android 4.0.3以降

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

## 2. プロジェクトにSDKを追加する
### AdGeneration SDKの追加

`ADG-x.x.x.jar`をプロジェクトに追加してください。  
追加方法は、[Getting Started / バナー広告](./Banner_Ad_Android)をご参照ください。  

### Facebook Audience Network SDKの追加

アプリレベルのbuild.gradleのdependenciesに `compile 'com.facebook.android:audience-network-sdk:4.24.0'`を追記して下さい。

```
dependencies {
  .
  .
  .
  compile 'com.facebook.android:audience-network-sdk:4.24.0'
}
```
> - Facebook Audience Network Android SDKの手動インストールはアプリケーション実行時にクラッシュする可能性があるため、行わないでください。
> - Ad Generation Android SDK v2.5.1以降は、Facebook Audience Network Android SDKのv4.12以降に対応します。4.11以前は連携できません。  
> - 既にFacebook Audience Networkを導入済み（バージョンアップ）の場合は、プロジェクト内からFacebookAudienceNetwork.jarを削除をして下さい。
> - Facebook Audiecne Network側で古いバージョンのSDKを使うと広告が表示されない場合がございます。

## 3. AndroidManifest.xmlを修正する

[Getting Started / バナー広告](./Banner_Ad_Android)をご参照いただき、`AndroidManifest.xml` の修正を行ってください。  
更に以下のactivityの追加を行ってください。

```xml
<activity
  android:name="com.facebook.ads.InterstitialAdActivity"
  android:configChanges="keyboardHidden|orientation|screenSize" />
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

### 制限事項

以下のプロパティ、メソッドは利用できません。

##### ADG

- adScale
- preventAccidentClick

##### ADGListener

- preventAccidentClick

### 広告サイズについて

##### バナー

縦は50ptか90ptを指定してください。  
横は自由です（320以外を指定した場合はFacebook Audience Network側で自動調整が行われます）。

※ フリーサイズ指定方法
```java
ADG adg = new ADG(this);
adg.setLocationId("xxxx");
adg.setAdFrameSize(AdFrameSize.FREE.setSize(320, 50));
```

レクタングルサイズ(300×250)はネイティブ広告で実装してください。  
[Facebook Audience Network ネイティブ広告 SDK連携](./FacebookAudienceNetwork_Banner_Interstitial_Ad_Android)

## 7. proguardの設定をする

[Getting Started / バナー広告](./Banner_Ad_Android)をご参照いただき、Ad Generationの設定を追加してください。  
更にFacebook Audience Networkの設定を行って下さい。

```
-keep class com.facebook.ads.** { *;}
```

## 配信条件について

Facebook Audience Networkの広告が配信されるためには以下の様な条件が揃っている必要があります。
 1. Facebookアプリが端末にインストールしてあり、ログインしている
 2. 端末で広告ターゲティングがオプトアウトされていない  
   > オプトアウト設定  
   >「Google設定」>「広告」で「インタレストベース広告をオプトアウト」しない

## テストについて

#### テスト用ID

テスト広告の表示に使用するAd Generationの広告枠IDです。   
このIDをセットしたままアプリをリリースしないようご注意ください。   

|ID|説明|配信広告|
|----|----|----|
|26807|横320 x 縦50|Facebook Audience Network / Zucks|
|26160|インタースティシャル|Facebook Audience Network|
|26808|インタースティシャル|Facebook Audience Network / Zucks|

#### テスト広告の表示

下記の手順により実機でテスト広告を表示することが可能です。

1. Facebook Audience Networkが配信設定された枠IDをセットして広告のリクエストを行う。
2. ログにテスト広告表示のための指示が出力される。（XXXXXXXXXXXXXXXXXXXに入る文字列は環境によってユニークです）

  ```
  11-30 00:00:00.000: D/AdSettings(1759):
    Test mode device hash: XXXXXXXXXXXXXXXXXXX
  11-30 00:00:00.000: D/AdSettings(1759):
    When testing your app with Facebook's ad units
    you must specify the device hashed ID to ensure the delivery of test ads,
    add the following code before loading an ad:
    AdSettings.addTestDevice("XXXXXXXXXXXXXXXXXXX");
  ```

3. 指示の`AdSettings.addTestDevice("XXXXXXXXXXXXXXXXXXX");`の箇所をコード上にペーストする。(アプリのリリース時はペーストしたコードを削除してください)

エミュレータの場合は本番広告は表示されません。  

## 注意事項

#### 表示速度について

広告クリエイティブによっては読み込みまで時間がかかるケースもございます。  
その回避の為、ロードタイミングをできるだけ早めることを推奨いたします。

#### タップ後の挙動について

Facebook Audience Networkの広告タップ時の動作をカスタマイズすることはできません。以下のいずれの場合もFacebook Audience Networkの仕様に従います。

- アプリ内ブラウザでのWebページ表示
- モーダルでのストア表示
- プレイヤーでの動画再生

#### 動作確認について

以下のような点を踏まえて動作確認を行ってください
- Facebookアプリにログインした端末でFacebook Audience Networkの広告が表示されること
- Facebookアプリにログインしていない端末でFacebook Audience Network以外の広告がスムーズに表示されること
- 広告のタップによる遷移が正常に行われること
