# MoPub バナー広告/インタースティシャル広告 SDK連携 Android

## はじめに

MoPubのSDKと連携し、MoPubで配信されている広告を表示することができます。
開発環境としてAndroid Studioを利用し、インストール後の各種設定は準備されていることを前提とした手順となります。

### 対応バージョン

Android 4.2以降

### 導入の流れ

1. プロジェクトにSDKを追加します
2. AndroidManifest.xmlの設定を行います
3. Google Play Servicesの設定を行います
4. SDK連携時の共通作業を行います
5. Ad Generationのバナー広告/インタースティシャル広告の実装を行います
6. proguardの設定を行います

## 1. プロジェクトにSDKを追加する

### Ad Generation SDKの追加

[Getting Started / バナー広告](./Banner_Ad_Android)をご参照ください。

#### MoPub Adapterの追加
[MoPub Adapter ダウンロード](https://github.com/AdGeneration/ADG-Android-Adapters/archive/master.zip)  

ダウンロード後プロジェクトに追加してください。


### MoPub Android SDKの追加

プロジェクトレベルのbuild.gradleファイルを開き、repositories配下に以下のステートメントを追加します。

```groovy
repositories {
    jcenter()
    maven { url "https://s3.amazonaws.com/moat-sdk-builds" }
}
```

アプリレベルのbuild.gradleファイルを開き、dependencies配下に以下のステートメントを追加します。

```groovy
dependencies {
implementation('com.mopub:mopub-sdk:5.10.0@aar') {
        transitive = true
    }
}
```

## 2. AndroidManifest.xmlを修正する
[Getting Started / バナー広告](./Banner_Ad_Android)をご参照いただき、`AndroidManifest.xml` の修正を行ってください。  

以下のactivityを追加してください。

```xml
<activity
    android:name="com.mopub.mobileads.MoPubActivity"
    android:configChanges="keyboardHidden|orientation|screenSize" />
<activity
    android:name="com.mopub.mobileads.MraidActivity"
    android:configChanges="keyboardHidden|orientation|screenSize" />
<activity
    android:name="com.mopub.common.MoPubBrowser"
    android:configChanges="keyboardHidden|orientation|screenSize" />
<activity
    android:name="com.mopub.mobileads.MraidVideoPlayerActivity"
    android:configChanges="keyboardHidden|orientation|screenSize" />
<activity
    android:name="com.mopub.mobileads.RewardedMraidActivity"
    android:configChanges="keyboardHidden|orientation|screenSize" />
```

また、必要に応じてパーミッション追加を行ってください。

```xml
<!-- Optional permissions. Will pass Lat/Lon values when available. Choose either Coarse or Fine -->
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>

<!-- Optional permissions. Used for MRAID 2.0 storePicture ads -->
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
```

## 3. Google Play Servicesを設定する

[Getting Started / バナー広告](./Banner_Ad_Android)をご参照ください。

## 4. SDK連携時の共通作業を行う

こちらをご参照ください。
[アドネットワークのSDKと連携する際の注意事項及び共通手順](./SDK_Mediation_Notes)

## 5. Ad Generationのバナー広告/インタースティシャル広告の実装を行う

[Getting Started / バナー広告](./Banner_Ad_Android)  
[インタースティシャル広告](./Interstitial_Ad_Android)  
をご参照ください。

### 制限事項

- 以下のプロパティ、メソッドは利用できません。
  - ADG
    - adScale
    - preventAccidentClick
  -  ADGListener
    - preventAccidentClick

- バナー広告の拡大縮小はできません。

## 6. proguardの設定をする

[Getting Started / バナー広告](./Banner_Ad_Android)をご参照いただき、Ad Generationの設定を追加してください。
更にMoPub Android SDKの設定を行って下さい。

```
# Keep public classes and methods.
-keepclassmembers class com.mopub.** { public *; }
-keep public class com.mopub.**
-keep public class android.webkit.JavascriptInterface {}

# Explicitly keep any custom event classes in any package.
-keep class * extends com.mopub.mobileads.CustomEventBanner {}
-keep class * extends com.mopub.mobileads.CustomEventInterstitial {}
-keep class * extends com.mopub.nativeads.CustomEventNative {}
-keep class * extends com.mopub.nativeads.CustomEventRewardedAd {}

# Keep methods that are accessed via reflection
-keepclassmembers class ** { @com.mopub.common.util.ReflectionTarget *; }

# Support for Android Advertiser ID.
-keep class com.google.android.gms.common.GooglePlayServicesUtil {*;}
-keep class com.google.android.gms.ads.identifier.AdvertisingIdClient {*;}
-keep class com.google.android.gms.ads.identifier.AdvertisingIdClient$Info {*;}

# Support for Google Play Services
# http://developer.android.com/google/play-services/setup.html
-keep class * extends java.util.ListResourceBundle {
    protected Object[][] getContents();
}

-keep public class com.google.android.gms.common.internal.safeparcel.SafeParcelable {
    public static final *** NULL;
}

-keepnames @com.google.android.gms.common.annotation.KeepName class *
-keepclassmembernames class * {
    @com.google.android.gms.common.annotation.KeepName *;
}

-keepnames class * implements android.os.Parcelable {
    public static final ** CREATOR;
}
```
※ MoPub Android SDK の proguardの詳細は[こちら](https://github.com/mopub/mopub-android-sdk/blob/master/mopub-sample/proguard.cfg)です。

## テスト用ID

テスト広告の表示に使用するAd Genrationの広告枠IDです。   
このIDをセットしたままアプリをリリースしないようご注意ください。   

| サイズ | テストID | 配信広告1 | 配信広告2 |
|:------|:------:|:-------:|------:|
| 320×50 | 60159 | MoPub | テスト広告 |
| 300×250 | 60162 | MoPub | テスト広告 |
| インタースティシャル | 60158 | MoPub | テスト広告 |