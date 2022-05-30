# Amazon Publisher Services - Ad Generation Integration [Android]

Amazon Publisher ServicesとAd Generation SDKをAndroidで連携するためのマニュアルとなります。

> #### サービスご利用にあたって
> 本連携については、Amazon Publisher Servicesの登録がお済みのうえ、行って頂くようお願いいたします。  
> Amazon Publisher Servicesのドキュメント等、公式サイトよりご確認お願いいたいます。

> #### 対応バージョン
> Android 4.4+ (KitKat API 19)
> Amazon Publisher Services SDK v9.5.1

> #### 注意
> - 広告のリフレッシュ（ローテーション）を行う場合はAmazon Publisher Servicesの機能を用いて実装してください。
>   - Ad Generationのローテーション及び、連携SDKのアドネットワークのローテーション設定はOFFにしてください。
> - Amazon Publisher Services(DTB SDK)とAmazon Mobile Ad Network SDKの併用はサポート対象外となります。

## Ad Generation管理画面での広告枠設定

1. 対象枠でカスタムタグを作成する。
2. カスタムタグ認証情報として「Amazon Header Bidding」を選択する。
3. アドネットワーク名を入力する。こちらは表示にのみ使用されます。
4. Key/CPMをデフォルト値から変更したい場合は変更します。

## Amazon Publisher Services SDKの導入

### Gradleを使用する (推奨)

`Build.Gradle`ファイルを開き、 `repositories`と `dependencies`に以下を追記してください。
```
repositories {

    ...

    mavenCentral()
}
```
```
dependencies {

    ...

    implementation ("com.amazon.android:aps-sdk:9.5.1")
}
```

### 手動でインストールする

1. [File] > [New] > [New Module] の順にクリックし、ポップアップダイアログボックスで[Import .JAR/.AAR Package] をクリックします。
2. 新しいダイアログボックスが開くので、 `aps-sdk.aar`または `DTBAndroidSDK­x.x.aar`をインポートします。
3. [File] > [Project Structure] > [app] > [Dependencies] と進み、対象のaar ファイルを依存関係として追加します。

### アクセス権限とActivityのマニフェストへの追加

- 次のアクセス権限をマニフェストに追加します。  
  INTERNET / ACCESS_WIFI_STATE / ACCESS_NETWORK_STATE は必須です。

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

位置情報ターゲティングをする場合は下記を追加してください
```xml
<uses-permission android：name = "android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android：name = "android.permission.ACCESS_FINE_LOCATION" />
```

## Ad Generation SDKの導入

- [Ad Generation AndroidSDKバナー導入マニュアル](https://github.com/AdGeneration/sdk/wiki/Banner_Ad_Android)の[1. プロジェクトにSDKを追加する](https://github.com/AdGeneration/sdk/wiki/Banner_Ad_Android#1-%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%81%ABsdk%E3%82%92%E8%BF%BD%E5%8A%A0%E3%81%99%E3%82%8B)から[3. Google Play Servicesを設定する](https://github.com/AdGeneration/sdk/wiki/Banner_Ad_Android#1-%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%81%ABsdk%E3%82%92%E8%BF%BD%E5%8A%A0%E3%81%99%E3%82%8B)をご参照ください。

## ProGuard

ProGuardの設定ファイルに以下を追加して下さい。
```
-keep class com.amazon.device.ads.** { *; }
```

## Amazon Publisher Services SDK(DTB SDK)の初期設定

```java
public static final String APP_KEY = "YOUR_APP_KEY";
public static final String SLOT_ID = "YOUR_SLOT_ID";
```

```java
// アプリケーションキーを設定する
AdRegistration.getInstance(APP_KEY, getApplicationContext());

// Ad Generationのアドサーバーを利用するために下記を追加してください
AdRegistration.setMRAIDSupportedVersions(new String[] {"1.0", "2.0"});
AdRegistration.setMRAIDPolicy(MRAIDPolicy.CUSTOM);

// 位置情報の取得を許容する場合はコメントアウトを解除してください。
// AdRegistration.useGeoLocation(true);

// デバッグ時はログレベル変更とテストモードを有効化してください※有効にしたままアプリをリリースしないようご注意ください
// AdRegistration.enableLogging(true); // ログ書き出し
// AdRegistration.enableTesting(true); // テストモード
```

## バナー広告

### DTBAdRequestの生成と広告リクエスト

DTB SDKが生成するbid情報（DTBAdResponse）の有効期間は10分となります。

```java
AdRegistration.getInstance(APP_KEY, this);

// Ad Generationのアドサーバーを利用するために下記を追加してください
AdRegistration.setMRAIDSupportedVersions(new String[] {"1.0", "2.0"});
AdRegistration.setMRAIDPolicy(MRAIDPolicy.CUSTOM);

// 位置情報の取得を許容する場合はコメントアウトを解除してください。
// AdRegistration.useGeoLocation(true);

// デバッグ時はログレベル変更とテストモードを有効化してください※有効にしたままアプリをリリースしないようご注意ください
// AdRegistration.enableLogging(true); // ログ書き出し
// AdRegistration.enableTesting(true); // テストモード

final DTBAdRequest loader = new DTBAdRequest();
loader.setSizes(new DTBAdSize(320, 50, SLOT_ID)); // 320x50広告の場合
loader.loadAd(new DTBAdCallback() {
    @Override
    public void onSuccess(DTBAdResponse dtbAdResponse) {
        android.util.Log.d("ADGSDK" , "onSuccess");
        // Amazon広告リクエスト成功時は
        // DTBAdResponseのパラメータを付与した上でAd Generationの広告のリクエストを行う。
        loadADG(dtbAdResponse);
    }

    @Override
    public void onFailure(AdError adError) {
        android.util.Log.d("ADGSDK" , "onFailure");
        // Amazon広告リクエスト失敗時は
        // DTBAdResponseのパラメータを付与せずAd Generationの広告のリクエストを行う。
        loadADG(null);
    }
});
```

### Ad Generationの呼び出し

DTBAdResponseパラメータの付与以外は通常のAd Genrationの広告リクエストと同様です。

```java
public void loadADG(DTBAdResponse dtbAdResponse) {
    ad_container = (LinearLayout) findViewById(R.id.ad_container); // 広告表示領域としてad_containerを定義済みとする。
    adg = new ADG(this); // adgはADGクラスのインスタンスとして定義済みとする。
    adg.setLocationId("YOUR_ADGENERATION_AD_ID"); // 広告枠ID指定
    adg.setAdFrameSize(ADG.AdFrameSize.FREE.setSize(320, 50)); // サイズ指定
    adg.setAdListener(new AdListener()); // Listener定義

    if(dtbAdResponse != null) {
        adg.addHeaderBiddingParamsWithAmznAdResponse(dtbAdResponse);
    }
    // 表示
    ad_container.addView(adg);
    adg.start();
}

@Override
protected void onPause() {
    super.onPause();
    // Ad Generationの広告ローテーションをオフにし忘れた時のためにpause処理を記述しておく
    if (adg != null) {
        adg.pause();
    }
}

@Override
protected void onDestroy() {
    super.onDestroy();
    if (adg != null) {
        // 広告を破棄する
        adg.stop();
    }
}
```

```java
// Ad Generationイベントリスナー
class AdListener extends ADGListener {
    private static final String _TAG = "ADGListener";
    @Override
    public void onReceiveAd() {
        Log.d(_TAG, "onReceiveAdOfBanner");
    }
    @Override
    public void onFailedToReceiveAd(ADGConsts.ADGErrorCode code) {
        Log.d(_TAG, "onFailedToReceiveAd");
        // 不通とエラー過多のとき以外はリトライ
        // エラー時のリトライは特段の理由がない限り必ず記述するようにしてください。
        switch (code) {
            case EXCEED_LIMIT:
            case NEED_CONNECTION:
            case NO_AD:
                break;
            default:
                if (adg != null) {
                    adg.start();
                }
                break;
        }
    }
    @Override
    public void onClickAd() {
        Log.d(_TAG, "onClickAd");
    }
}
```

### オートリフレッシュ（ローテーション）の実装

- 広告のオートリフレッシュ（ローテーション）はAd Generationの機能を使わずにDTB SDKの `DTBAdRequest`( `DTBAdLoader`)に設定してください。  
Ad Generationのローテーション及び、連携SDKのアドネットワークのローテーション設定はOFFにしてください。

    ```java
    loader.setAutoRefresh(45);	 // 45秒毎にリフレッシュを行う
    ```

- 自動更新を必ず停止してください。停止の推奨場所はActivityのonStop()およびonDestroy()です。実装によってはonPause()も推奨場所になります。自動更新処理を不適切に使用するとインプレッション数に矛盾が生じる恐れがあります。

    ```java
    loader.stop();	
    ```

> 注意: 
> - 広告の自動更新処理を停止し、DTBAdLoaderで使用されているリソースを解放することは、重要です。広告の自動更新処理は、明示的に停止しない限り続行されます。その場合、想定外の挙動になり、またインプレッション数が少なくなります。
> - loadAdを呼び出す前に自動更新のプロパティを設定します。loadAdを1回呼び出す際、DTBAdLoaderのインスタンスを1つだけ使用してください。また、stop()が呼び出さるとインスタンスを再使用することはできません。
> - `onSuccess`や `onFailure`コールバック等で、Viewの上に重ねてViewを生成しないでください。新しいViewを作る場合、以前のViewをクリアするようにしてください。
> - オートリフレッシュは60秒がデフォルト値であり、20秒未満で設定した場合、自動的に60秒に上書きされます。
> - `DTBAdRequest` クラスの `setAutoRefresh` メソッドを利用せず、インスタンスの再生成などで独自にローテーションをおこなうことはお控えください
> - 独自にローテーションをおこなうことが避けられない場合は、Amazon Publisher Services SDKに対してローテーションのための再リクエストであることを通知する実装が別途必要となりますので、弊社へお問い合わせ、またはAmazon社へお問い合わせください。

## インタースティシャル広告

### DTBAdRequestの生成と広告リクエスト

DTBSDKが生成するbid情報（DTBAdResponse）の有効期間は10分となります。

```java
final DTBAdRequest loader = new DTBAdRequest();
loader.setSizes(new DTBAdSize.DTBInterstitialAdSize(YOUR_SLOT_ID));
loader.loadAd(new DTBAdCallback() {
    @Override
    public void onSuccess(DTBAdResponse dtbAdResponse) {
        android.util.Log.d("ADGSDK" , "onSuccess");
        // Amazon広告リクエスト成功時は
        // DTBAdResponseのパラメータを付与した上でAd Generationの広告のリクエストを行う。
        loadADG(dtbAdResponse);
    }

    @Override
    public void onFailure(AdError adError) {
        android.util.Log.d("ADGSDK" , "onFailure");
        // Amazon広告リクエスト失敗時は
        // DTBAdResponseのパラメータを付与せずAd Generationの広告のリクエストを行う。
        loadADG(null);
    }
});
```

### Ad Generationの呼び出し

DTBAdResponseパラメータの付与以外は通常のAd Genrationの広告リクエストと同様です。  
また、Amazon Publisher Servicesのインタースティシャルは全画面に表示されるインタースティシャルとなります。  
RTBによる広告配信時も全画面インタースティシャルの表示を行うために、`ADGInterstitial`の`setFullScreen`メソッドを呼び出し`true`のセットが必要となります。

```java
public void loadADG(DTBAdResponse dtbAdResponse) {
    adgInterstitial = new ADGInterstitial(this); // adgInterstitialはADGInterstitialクラスのインスタンスとする
    adgInterstitial.setLocationId("YOUR_ADGENERATION_AD_ID"); // 広告枠ID指定
    adgInterstitial.setAdListener(new AdListener());
    adgInterstitial.setFullScreen(true);
    if (dtbAdResponse != null) {
        adgInterstitial.addHeaderBiddingParamsWithAmznAdResponse(dtbAdResponse);
    }
    adgInterstitial.preload();
}

@Override
protected void onStop() {
    if (adgInterstitial != null) {
       adgInterstitial.dismiss();
    }
    super.onStop();
}
```

```java
// Ad Generationイベントリスナー
class AdListener extends ADGInterstitialListener {
    private static final String TAG = "ADGListener";
    @Override
    public void onReceiveAd() {
        Log.d(TAG, "Received an ad.");
        if (adgInterstitial != null) {
            // Activityの画面の向きを固定していない場合、必ずshow()の前に画面向きを固定してください。
            MainActivity.this.setRequestedOrientation(getOrientation(MainActivity.this));
            adgInterstitial.show();
        }
    }
    @Override
    public void onFailedToReceiveAd(ADGConsts.ADGErrorCode code) {
        Log.d(TAG, "Failed to receive an ad.");
        // ネットワーク不通/エラー多発/広告レスポンスなし 以外はリトライしてください
        switch (code) {
            case EXCEED_LIMIT:      // エラー多発
            case NEED_CONNECTION:   // ネットワーク不通
            case NO_AD:             // 広告レスポンスなし
                break;
            default:
                if (adgInterstitial != null) {
                    adgInterstitial.preload();
                }
                break;
        }
    }
    @Override
    public void onClickAd() {
        Log.d(TAG, "Did click ad.");
    }
    @Override
    public void onCloseInterstitial() {
        Log.d(TAG, "Did close interstitial ads.");
        // Activityの画面の向きを固定していない場合、広告を閉じたら必ずActivityの画面向きを元に戻してください。
        MainActivity.this.setRequestedOrientation(ActivityInfo.SCREEN_ORIENTATION_UNSPECIFIED);
    }

    int getOrientation(Context context) {
        switch(((WindowManager) context.getSystemService(Context.WINDOW_SERVICE)).getDefaultDisplay().getRotation()) {
            case Surface.ROTATION_90:
                return ActivityInfo.SCREEN_ORIENTATION_LANDSCAPE;
            case Surface.ROTATION_270:
                return ActivityInfo.SCREEN_ORIENTATION_REVERSE_LANDSCAPE;
            case Surface.ROTATION_180:
                return ActivityInfo.SCREEN_ORIENTATION_REVERSE_PORTRAIT;
            default:
                return ActivityInfo.SCREEN_ORIENTATION_PORTRAIT;
        }
    }
}
```
## テストモード

テストモードを有効にするには、以下のコードを広告リクエストより前に実行してください。

```java
AdRegistration.enableTesting(true); 
```

> 注: テスト広告は属性の資格がないため、本番ではテストコードを忘れずに削除してください。

### 通信の検証

通信の検証を行う場合は、下記の公式サイトを参考に検証を行ってください。

> [Sending Artifacts to APS for Verification](https://ams.amazon.com/webpublisher/uam/docs/mobile-integration-documentation/sending-artifacts-to-aps-to-check.html)   
> [Mobile Integration Self-Check Guide](https://ams.amazon.com/webpublisher/uam/docs/mobile-integration-documentation/integration-verification-guide.html)   
