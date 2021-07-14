# Facebook Audience Network バナー広告/インタースティシャル広告 SDK連携 Android

## はじめに

Facebook Audience NetworkのSDKと連携し、Facebook Audience Networkで配信されている広告を表示することができます。
開発環境としてAndroid Studioを利用し、インストール後の各種設定は準備されていることを前提とした手順となります。

> 既にAudience Networkを導入済みのお客様は、**2020年3月2日までに、Audience Network SDKを、v5.4.0以上にアップデートしてください。**  
> 上記対応が行われていないアプリについてはAudience Networkの広告配信が停止されます。   
> [Audience NetworkのSDKのアップグレードが必要です](https://www.facebook.com/audiencenetwork/news-and-insights/required-sdk-upgrade-for-audience-network)

### 対応バージョン

- Android 4.1以降(API Level 16)

### 導入の流れ

1. プロジェクトにSDKを追加します  
↓  
2. Google Play Servicesの設定を行います  
↓  
3. SDK連携時の共通作業を行います  
↓  
4. Ad Generationのバナー広告/インタースティシャル広告の実装を行います  
↓  
5. proguardの設定を行います  

## 1. プロジェクトにSDKを追加する

### AdGeneration SDKの追加

追加方法は、[Getting Started / バナー広告](./Banner_Ad_Android)をご参照ください。  

### Facebook Audience Network SDKの追加

アプリレベルのbuild.gradleのdependenciesに
`implementation 'com.facebook.android:audience-network-sdk:5.5.0'`
を追記して下さい。

```
dependencies {
  .
  .
  .
  implementation 'com.facebook.android:audience-network-sdk:5.5.0'
}
```

Facebook Audience Network SDK 5.3.0以降を利用する場合、 `initialize()`メソッドを呼び出す必要があります。
```
if (!AudienceNetworkAds.isInitialized(context)) {
    AudienceNetworkAds.initialize(context);
}
```
詳細は[Andience Network SDK for Android Initialization](https://developers.facebook.com/docs/audience-network/android-sdk-initialize)をご覧ください。

> - Facebook Audience Network Android SDKの手動インストールはアプリケーション実行時にクラッシュする可能性があるため、行わないでください。
> - Ad Generation Android SDK v2.5.1以降は、Facebook Audience Network Android SDKのv4.12以降に対応します。4.11以前は連携できません。
> - Facebook Audience Network SDK v4.99以降は、Ad Generation SDK v2.13以降を使用してください。v2.12以前は一部広告が表示されません。
> - 既にFacebook Audience Networkを導入済み（バージョンアップ）の場合は、プロジェクト内からFacebookAudienceNetwork.jarを削除をして下さい。
> - Facebook Audiecne Network側で古いバージョンのSDKを使うと広告が表示されない場合がございます。

## 2. Google Play Servicesを設定する

[Getting Started / バナー広告](./Banner_Ad_Android)をご参照ください。

## 3. SDK連携時の共通作業を行う

こちらをご参照ください。  
[アドネットワークのSDKと連携する際の注意事項及び共通手順](./SDK_Mediation_Notes)

## 4. Ad Generationのバナー広告/インタースティシャル広告の実装を行う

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
[Facebook Audience Network ネイティブ広告 SDK連携](./FacebookAudienceNetwork_Native_Ad_Android)

## 5. proguardの設定をする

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

| サイズ | テストID | 配信広告1 | 配信広告2 |
|:------|:------:|:------:|------:|
| 320×50 | 26807 | FAN | テスト広告 |
| インタースティシャル | 26808 | FAN | テスト広告 |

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

#### targetSDKVersionが28以上のアプリでご利用される場合について

Facebook Audience Network SDK内では、メディアファイルをキャッシュするためにローカルアドレスへの通信をおこなっており、
targetSDKVersionが28以上のアプリでは、Android Pie(9.0)での動作環境においてHTTP通信がデフォルトで制限されてしまうため、
Facebook Audience Network SDKのメディアキャッシュ機能に影響してしまうことが案内されています。

こちらの回避策として、下記を記述いただくことが公式の手法となります。

1. AndroidManifest.xmlで、次のようにアプリケーション属性に設定を追加します。
```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest ... >
    <application android:networkSecurityConfig="@xml/network_security_config"
                    ... >
        ...
    </application>
</manifest>
```

2. res/xml/network_security_config.xmlファイルに以下を追加することでメディアキャッシュが正常に機能いたします。
```xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    ...
    <domain-config cleartextTrafficPermitted="true">
        <domain includeSubdomains="true">127.0.0.1</domain>
    </domain-config>
    ...
</network-security-config>
```

詳細は[Androidネットワークセキュリティ設定](https://developers.facebook.com/docs/audience-network/android-network-security-config) をご覧ください。
