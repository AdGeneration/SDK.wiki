# Facebook Audience Network ネイティブ広告 SDK連携 Android

## はじめに

Facebook Audience NetworkのSDKと連携し、Facebook Audience Networkで配信されている広告を表示することができます。
開発環境としてAndroid Studioを利用し、インストール後の各種設定は準備されていることを前提とした手順となります。  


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
6. 例を参考に広告表示の実装を行います  
↓  
7. proguardの設定を行います  

## 1. SDKをダウンロードする ~ 3. AndroidManifest.xmlを修正する

[Facebook Audience Network バナー広告/インタースティシャル広告 SDK連携 Android](./FacebookAudienceNetwork_Banner_Interstitial_Ad_Android)をご参照ください。

## 4. Google Play Servicesを設定する

[Getting Started / バナー広告](./Banner_Ad_Android)をご参照ください。

## 5. SDK連携時の共通作業を行う

こちらをご参照ください。  
[アドネットワークのSDKと連携する際の注意事項及び共通手順](./SDK_Mediation_Notes)

## 6. 広告表示の実装を行う

`start()`を行う前に、ネイティブ広告オブジェクトをdelegateメソッドで取得するための`setUsePartsResponse()`の設定を行います。

ネイティブ広告オブジェクトが取得できた場合、Listenerメソッドの以下が呼び出されます。

```java
public void onReceiveAd(Object mediationNativeAd)
```

`mediationNativeAd`からFacebook Audience Networkネイティブ広告オブジェクトが取得できます。  
ネイティブ広告オブジェクトは`com.facebook.ads.NativeAd`クラスです。  

ネイティブ広告オブジェクト取得後、お客様側でレイアウトを構築していただいた後、
AD Generation SDKに対して、構築したネイティブ広告のViewを登録するために `ADG.getNativeMediationView()` を実行してください。

その後、画面へのaddなど表示処理を適宜おこなってください。

### 実装例

```java
public class MainActivity extends AppCompatActivity {

    private FrameLayout adContainer;
    private ADG adg;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        adg = new ADG(this);

        // 管理画面から払い出された広告枠ID
        adg.setLocationId("28612");

        /**
         * 枠サイズ
         * AdFrameSize.SP：320x50, AdFrameSize.Large:320x100,
         * AdFrameSize.Rect:300x250, AdFrameSize.Tablet:728x90,
         * AdFrameSize.Free:自由設定
         */
        adg.setAdFrameSize(ADG.AdFrameSize.FREE.setSize(300, 250));

        // ネイティブ広告パーツ取得を有効
        adg.setUsePartsResponse(true);

        // インフォメーションアイコンのデフォルト表示
        // デフォルト表示しない場合は必ずADGInformationIconViewの設置を実装してください
        adg.setInformationIconViewDefault(false);

        // Listenerの設定
        adg.setAdListener(new AdListener());

        // HTMLテンプレートを使用したネイティブ広告を表示のためにはaddViewする必要があります
        adContainer = (FrameLayout) findViewById(R.id.ad_container);
        adContainer.addView(adg);

        /**
         * 実機でAudience Networkのテスト広告を表示する場合、
         * ログに出力されるデバイスハッシュを取得し、addTestDeviceを実行してください
         * AdSettings.addTestDevice("{device_hash}");
         */

         findViewById(R.id.btn_stopstart).setOnClickListener(new View.OnClickListener() {
             @Override
             public void onClick(View v) {
                 if (adg != null) {
                     // 広告表示/ローテーション再開
                     adg.stop();
                     adg.start();
                 }
             }
         });
    }

    @Override
    protected void onPause() {
        super.onPause();
        if (adg != null) {
            // ローテーション停止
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

    class AdListener extends ADGListener {
        private static final String TAG = "ADGListener";

        @Override
        public void onReceiveAd() {
            Log.d(TAG, "Received an ad.");
        }

        @Override
        public void onReceiveAd(Object o) {
            Log.d(TAG, "Received an ad.");

            View view = null;
            if (o instanceof ADGNativeAd) {
                ADGNativeAdView nativeAdView = new ADGNativeAdView(getApplicationContext());
                nativeAdView.apply((ADGNativeAd) o);
                view = nativeAdView;
            } else if (o instanceof NativeAd) {
                FBNativeAdView nativeAdView = new FBNativeAdView(getApplicationContext());
                nativeAdView.apply((NativeAd) o);
                view = nativeAdView;
            }

            if (view != null) {
                // AD Generation SDKにViewをセットして登録する
                view = adg.getNativeMediationView(view);
                // ローテーション時に自動的にViewを削除します
                adg.setAutomaticallyRemoveOnReload(view);

                adContainer.addView(view);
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
                    if (adg != null) {
                        adg.start();
                    }
                    break;
            }
        }
    }
}
```

ネイティブ広告デザイン例
- 作成される広告イメージ  
  <img src="./img/sdk_android_img005.png" width="300px" style="border: 1px solid #dddddd"></img>
- アプリに応じてカスタマイズください（画像ロード処理の非同期化等）。  
- レイアウトファイルはサンプルを参照してください。  https://github.com/AdGeneration/ADG-Android-SDK/tree/master/Samples

<details>
<summary>Facebook Audience Network SDK 4.28以前</summary>

```java
public class FBNativeAdView extends RelativeLayout {

    private Context mContext;
    private RelativeLayout mContainer;
    private ImageView mIconImageView;
    private TextView mTitleLabel;
    private TextView mBodyLabel;
    private RelativeLayout mMediaViewContainer;
    private TextView mSocialContextLabel;
    private TextView mCTALabel;

    public FBNativeAdView(Context context) {
        this(context, null);
    }

    public FBNativeAdView(Context context, AttributeSet attrs) {
        this(context, attrs, 0);
    }

    public FBNativeAdView(Context context, AttributeSet attrs, int defStyleAttr) {
        super(context, attrs, defStyleAttr);
        init(context, attrs, defStyleAttr, 0);
    }

    @TargetApi(21)
    public FBNativeAdView(Context context, AttributeSet attrs, int defStyleAttr, int defStyleRes) {
        super(context, attrs, defStyleAttr, defStyleRes);
        init(context, attrs, defStyleAttr, 0);
    }

    private void init(Context context, AttributeSet attrs, int defStyleAttr, int defStyleRes) {
        mContext = context;
        View layout = LayoutInflater.from(context).inflate(R.layout.fb_nativead_view, this);
        mContainer = (RelativeLayout) layout.findViewById(R.id.fb_nativead_view_container);
        mIconImageView = (ImageView) layout.findViewById(R.id.fb_nativead_view_icon);
        mTitleLabel = (TextView) layout.findViewById(R.id.fb_nativead_view_title);
        mTitleLabel.setText("");
        mBodyLabel = (TextView) layout.findViewById(R.id.fb_nativead_view_body);
        mBodyLabel.setText("");
        mMediaViewContainer = (RelativeLayout) layout.findViewById(R.id.fb_nativead_view_media_view_container);
        mSocialContextLabel = (TextView) layout.findViewById(R.id.fb_nativead_view_social_context);
        mCTALabel = (TextView) layout.findViewById(R.id.fb_nativead_view_cta);
        mCTALabel.setText("");

        if (mCTALabel.getBackground() instanceof ColorDrawable) {
            ColorDrawable cd = (ColorDrawable) mCTALabel.getBackground();
            int colorCode = cd.getColor();
            GradientDrawable borders = new GradientDrawable();
            borders.setColor(colorCode);
            borders.setCornerRadius(10);
            borders.setStroke(3, colorCode);
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.JELLY_BEAN) {
                mCTALabel.setBackground(borders);
            } else {
                mCTALabel.setBackgroundDrawable(borders);
            }
        }
    }

    public void apply(NativeAd nativeAd) {

        // アイコン画像
        NativeAd.Image icon = nativeAd.getAdIcon();
        NativeAd.downloadAndDisplayImage(icon, mIconImageView);

        // タイトル
        mTitleLabel.setText(nativeAd.getAdTitle());

        // MediaView
        MediaView mediaView = new MediaView(mContext);
        mediaView.setNativeAd(nativeAd);
        mMediaViewContainer.addView(mediaView);

        // 本文
        mBodyLabel.setText(nativeAd.getAdBody());

        // ソーシャルコンテキスト
        mSocialContextLabel.setText(nativeAd.getAdSocialContext());

        // CTA
        mCTALabel.setText(nativeAd.getAdCallToAction());

        // AdChoice
        AdChoicesView adChoicesView = new AdChoicesView(mContext, nativeAd, true);
        RelativeLayout.LayoutParams layoutParams = (RelativeLayout.LayoutParams) adChoicesView.getLayoutParams();
        layoutParams.addRule(ALIGN_PARENT_TOP);
        layoutParams.addRule(ALIGN_PARENT_RIGHT);
        mMediaViewContainer.addView(adChoicesView, layoutParams);

        // クリックイベント
        nativeAd.registerViewForInteraction(mContainer,
                Arrays.asList(mIconImageView, mTitleLabel, mBodyLabel, mSocialContextLabel, mCTALabel));
    }
}
```

</details>

<details open>
<summary>Facebook Audience Network SDK 4.99以降</summary>

```java
public class FBNativeAdView extends RelativeLayout {

    private Context mContext;
    private View mContainer;
    private AdIconView mIconImageView;
    private RelativeLayout mMediaViewContainer;
    private TextView mSocialContextLabel;
    private TextView mCTALabel;
    private TextView mBodyLabel;
    private TextView mTitleLabel;

    public FBNativeAdView(Context context) {
        this(context, null);
    }

    public FBNativeAdView(Context context, AttributeSet attrs) {
        this(context, attrs, 0);
    }

    public FBNativeAdView(Context context, AttributeSet attrs, int defStyleAttr) {
        super(context, attrs, defStyleAttr);
        init(context, attrs, defStyleAttr, 0);
    }

    @TargetApi(21)
    public FBNativeAdView(Context context, AttributeSet attrs, int defStyleAttr, int defStyleRes) {
        super(context, attrs, defStyleAttr, defStyleRes);
        init(context, attrs, defStyleAttr, 0);
    }

    private void init(Context context, AttributeSet attrs, int defStyleAttr, int defStyleRes) {
        mContext = context;

        View layout         = LayoutInflater.from(context).inflate(R.layout.fb_nativead_view, this);
        mContainer          = layout.findViewById(R.id.fb_nativead_view_container);
        mIconImageView      = (AdIconView) layout.findViewById(R.id.fb_nativead_view_icon);
        mMediaViewContainer = (RelativeLayout) layout.findViewById(R.id.fb_nativead_view_media_view_container);
        mTitleLabel         = (TextView) layout.findViewById(R.id.fb_nativead_view_title);
        mBodyLabel          = (TextView) layout.findViewById(R.id.fb_nativead_view_body);
        mSocialContextLabel = (TextView) layout.findViewById(R.id.fb_nativead_view_social_context);
        mCTALabel           = (TextView) layout.findViewById(R.id.fb_nativead_view_cta);

        mTitleLabel.setText("");
        mBodyLabel.setText("");
        mSocialContextLabel.setText("");
        mCTALabel.setText("");

        if (mCTALabel.getBackground() instanceof ColorDrawable) {
            ColorDrawable cd = (ColorDrawable) mCTALabel.getBackground();
            int colorCode = cd.getColor();
            GradientDrawable borders = new GradientDrawable();
            borders.setColor(colorCode);
            borders.setCornerRadius(10);
            borders.setStroke(3, colorCode);
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.JELLY_BEAN) {
                mCTALabel.setBackground(borders);
            } else {
                mCTALabel.setBackgroundDrawable(borders);
            }
        }
    }

    public void apply(NativeAd nativeAd) {
        // MediaView
        MediaView mediaView = new MediaView(mContext);
        mMediaViewContainer.addView(mediaView);

        // タイトル
        mTitleLabel.setText(nativeAd.getAdHeadline());

        // 本文
        mBodyLabel.setText(nativeAd.getAdBodyText());

        // ソーシャルコンテキスト
        mSocialContextLabel.setText(nativeAd.getAdSocialContext());

        // CTA
        mCTALabel.setVisibility(nativeAd.hasCallToAction() ? View.VISIBLE : View.INVISIBLE);
        mCTALabel.setText(nativeAd.getAdCallToAction());

        // AdChoice
        AdChoicesView adChoicesView = new AdChoicesView(mContext, nativeAd, true);
        RelativeLayout.LayoutParams layoutParams = (RelativeLayout.LayoutParams) adChoicesView.getLayoutParams();
        layoutParams.addRule(ALIGN_PARENT_TOP);
        layoutParams.addRule(ALIGN_PARENT_RIGHT);
        mMediaViewContainer.addView(adChoicesView, layoutParams);

        //クリックイベント
        List<View> clickableViews = new ArrayList<>();
        clickableViews.add(mTitleLabel);
        clickableViews.add(mCTALabel);
        clickableViews.add(mBodyLabel);
        clickableViews.add(mSocialContextLabel);

        nativeAd.registerViewForInteraction(mContainer, mediaView, mIconImageView, clickableViews);
    }
}
```
</details>

### 実装時の注意事項

> v2.8.0から `ADG#delegateViewManagement` は非推奨となりました。  
> 代わりに `ADG#setAutomaticallyRemoveOnReload(View view)` を使用してください。

- ADGクラスは1つの広告枠に対して1つのインスタンスを生成してください。

### 制限事項

以下のプロパティ及びメソッドは利用できません。

##### ADG

- adScale

### 広告サイズについて

バナーとの併用する場合などを踏まえ、配置するViewの大きさを指定してください。
```java
adg.setAdFrameSize(AdFrameSize.FREE.setSize(320, 50));
```

## 7. proguardの設定をする

[Facebook Audience Network バナー広告/インタースティシャル広告 SDK連携 Android](./FacebookAudienceNetwork_Banner_Interstitial_Ad_Android)をご参照ください。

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
| 300×250 ネイティブ広告 | 28612 | FAN | テスト広告 |
| ネイティブ | 32791 | FAN | テスト広告 |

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

#### 広告キャッシュについて

広告をキャッシュする場合はAudience Networkの利用規約に基づき、60分以内としてください。  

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


### Facebook Audience Network SDK 5.3.0以降の実装について

Facebook Audience Network SDK 5.3.0以降を利用する場合、 `initialize()`メソッドを呼び出す必要があります。
詳細は[Andience Network SDK for Android Initialization](https://developers.facebook.com/docs/audience-network/android-sdk-initialize)をご覧ください。

### 参考

- [NativeAdクラスリファレンス](https://developers.facebook.com/docs/audience-network/reference/android/com/facebook/ads/nativead.html/?version=v5.0.1)
- [FacebookAudienceNetwork 実装ガイドライン](https://developers.facebook.com/docs/audience-network/guidelines/native-ads?locale=ja_JP)
- [FacebookAudiecneNetwork NativeAd実装サンプル](https://developers.facebook.com/docs/audience-network/android-native)
- [オーディエンスネットワークのよくある質問](https://developers.facebook.com/docs/audience-network/faq?locale=ja_JP)
- [Androidネットワークセキュリティ設定](https://developers.facebook.com/docs/audience-network/android-network-security-config)