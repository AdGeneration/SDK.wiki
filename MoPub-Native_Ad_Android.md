# MoPub ネイティブ広告 SDK連携 Android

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
5. 例を参考に広告表示の実装を行います
6. proguardの設定を行います

## 1. プロジェクトにSDKを追加する

#### Ad Generation Android SDK の追加

追加方法は、[Getting Started / バナー広告](./Banner_Ad_Android)をご参照ください。

#### Ad Generation Android MoPub Adapter ダウンロード
[Ad Generation Android MoPub Adapter ダウンロード](https://github.com/AdGeneration/ADG-Android-Adapters/archive/master.zip)

#### MoPub Android SDKの追加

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
implementation('com.mopub:mopub-sdk:5.6.0@aar') {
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

## 5. 広告表示の実装を行う

`ADG#start()`で広告リクエストを行います。
MoPubのネイティブ広告ではリクエスト前に広告のレイアウトを設定するためListenerメソッドの以下を実装してください。

```java
public void onReadyMediation(Object mediation)
```
ネイティブ広告オブジェクトが取得できた場合、Listenerメソッドの以下が呼び出されます。

```java
public void onReceiveAd(Object mediationNativeAd)
```
mediationNativeAdからMoPubネイティブ広告オブジェクトが取得できます。
ネイティブ広告オブジェクトはcom.mopub.nativeads.NativeAdクラスです。

ネイティブ広告オブジェクト取得後、お客様側でレイアウトを構築していただいた後、
AD Generation SDKに対して、構築したネイティブ広告のViewを登録するために `ADG.getNativeMediationView()` を実行してください。

その後、画面へのaddなど表示処理を適宜おこなってください。

### 実装例

```java
//    private FrameLayout adContainer;
//    private ADG adg;

class AdListener extends ADGListener {
    @Override
    public void onReadyMediation(Object mediation) {
        if (mediation instanceof com.socdm.d.adgeneration.adapter.mopub.NativeAd) {
            com.socdm.d.adgeneration.adapter.mopub.NativeAd nativeAd = (com.socdm.d.adgeneration.adapter.mopub.NativeAd) mediation;
            // 広告レイアウトを指定する
            MoPubStaticNativeAdRenderer moPubStaticNativeAdRenderer = new MoPubStaticNativeAdRenderer(
                    new ViewBinder.Builder(R.layout.mopub_native_ad_layout)
                            .mainImageId(R.id.mopub_native_ad_main_image)
                            .iconImageId(R.id.mopub_native_ad_icon_image)
                            .titleId(R.id.mopub_native_ad_title)
                            .textId(R.id.mopub_native_ad_text)
                            .privacyInformationIconImageId(R.id.mopub_native_ad_privacy_information_icon_image)
                            .callToActionId(R.id.mopub_native_ad_cta)
                            .build()
            );
            nativeAd.setRenderer(moPubStaticNativeAdRenderer);
            nativeAd.startRequestProcess();
        }
    }

    @Override
    public void onReceiveAd(Object mediationNativeAd) {
        if (adg != null && mediationNativeAd instanceof com.mopub.nativeads.NativeAd) {
            com.mopub.nativeads.NativeAd nativeAd = (com.mopub.nativeads.NativeAd) mediationNativeAd;
            ViewGroup containerLayout = (ViewGroup)LayoutInflater.from(getApplicationContext())
                                            .inflate(R.layout.mopub_native_ad_layout, adContainer);
            View nativeAdLayout = containerLayout.getChildAt(0);
            nativeAd.prepare(nativeAdLayout);
            nativeAd.renderAdView(nativeAdLayout);
            
            if (nativeAdLayout != null) {
                // AD Generation SDKにViewをセットして登録する
                nativeAdLayout = adg.getNativeMediationView(nativeAdLayout);
                // ローテーション時に自動的にViewを削除します
                adg.setAutomaticallyRemoveOnReload(nativeAdLayout);
            }
        }
    }
}
```

レイアウトはアプリに応じてカスタマイズしてください。

mopub_native_ad_layout.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="#333"
    android:orientation="vertical">

    <RelativeLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginEnd="10dp"
        android:layout_marginStart="10dp"
        android:layout_marginTop="10dp">

        <ImageView
            android:id="@+id/mopub_native_ad_icon_image"
            android:layout_width="60dp"
            android:layout_height="60dp" />

        <TextView
            android:id="@+id/mopub_native_ad_title"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_centerVertical="true"
            android:layout_marginEnd="5dp"
            android:layout_marginStart="5dp"
            android:layout_toEndOf="@+id/mopub_native_ad_icon_image"
            android:layout_toRightOf="@+id/mopub_native_ad_icon_image" />

        <ImageView
            android:id="@+id/mopub_native_ad_privacy_information_icon_image"
            android:layout_width="20dp"
            android:layout_height="20dp"
            android:layout_alignParentEnd="true"
            android:layout_alignParentRight="true"
            android:layout_alignParentTop="true" />

    </RelativeLayout>

    <TextView
        android:id="@+id/mopub_native_ad_text"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginEnd="10dp"
        android:layout_marginStart="10dp"
        android:layout_marginTop="10dp" />

    <ImageView
        android:id="@+id/mopub_native_ad_main_image"
        android:layout_width="match_parent"
        android:layout_height="156dp"
        android:layout_marginEnd="10dp"
        android:layout_marginStart="10dp"
        android:layout_marginTop="10dp" />

    <TextView
        android:id="@+id/mopub_native_ad_cta"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_gravity="end"
        android:layout_marginEnd="10dp"
        android:layout_marginStart="10dp"
        android:layout_marginTop="10dp"
        android:textAlignment="textEnd" />
</LinearLayout>
```


### 制限事項

以下のプロパティ、メソッドは利用できません。

##### ADG

- adScale
- preventAccidentClick

##### ADGListener

- preventAccidentClick

### 広告サイズについて

バナーとの併用する場合などを踏まえ、配置するViewの大きさを指定してください。
```java
adg.setAdFrameSize(ADG.AdFrameSize.FREE.setSize(300, 250));
```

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
|:------|:------:|:------:|------:|
| ネイティブ | 66922 | MoPub | テスト広告 |
