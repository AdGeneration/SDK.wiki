# Facebook Audience Network ネイティブ広告 SDK連携 Android

## はじめに

Facebook Audience NetworkのSDKと連携し、Facebook Audience Networkで配信されている広告を表示することができます。
開発環境としてAndroid Studioを利用し、インストール後の各種設定は準備されていることを前提とした手順となります。  

> 既にAudience Networkを導入済みのお客様は、**2017年11月1日までに**、以下の対応が行われていることを確認してください。  
> **- Audience Network SDKを、v4.23以上にアップデートしてください。**  
> **- 広告をキャッシュする場合は、60分以内としてください。**  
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

```java
adg = new ADG(this);
adg.setLocationId("28612");
adg.setAdFrameSize(ADG.AdFrameSize.FREE.setSize(300, 250));
adg.setAdListener(new AdListener());
adg.setReloadWithVisibilityChanged(false);
adg.setFillerRetry(false);
adg.setUsePartsResponse(true); // ネイティブ広告オブジェクトを取得する

ad_container.addView(adg); // バナー広告と併用する場合はViewに配置してください
```

ネイティブ広告オブジェクトが取得できた場合、Listenerメソッドの以下が呼び出されます。

```java
public void onReceiveAd(Object mediationNativeAd)
```

`mediationNativeAd`からFacebook Audience Networkネイティブ広告オブジェクトが取得できます。  
ネイティブ広告オブジェクトは`NativeAd`クラスです。  
参照するために、該当クラスのimportに以下を追加してください。  

下記はイメージのような広告を配置するための実装例です。  
アプリに応じてカスタマイズください（画像ロード処理の非同期化等）。  

作成される広告イメージ  
<img src="./img/sdk_android_img005.png" width="300px" style="border: 1px solid #dddddd"></img>


```java
// AdGeneration
import com.socdm.d.adgeneration.ADG;
import com.socdm.d.adgeneration.ADG.AdFrameSize;
import com.socdm.d.adgeneration.ADGConsts.ADGErrorCode;
import com.socdm.d.adgeneration.ADGListener;
// Facebook
import com.facebook.ads.AdSettings;
import com.facebook.ads.NativeAd;
import com.facebook.ads.MediaView;
import com.facebook.ads.AdChoicesView;

// 省略

@Override
public void onReceiveAd(Object _nativeAd) {

    if (adg != null && _nativeAd instanceof NativeAd) {
      NativeAd nativeAd = (NativeAd) _nativeAd;

      FrameLayout layout = this.createAdView(nativeAd, getApplicationContext());

      //広告をclickした時のイベントを追加
      nativeAd.registerViewForInteraction(layout);

      adg.delegateViewManagement(layout);
      ad_container.addView(layout, new LinearLayout.LayoutParams(ViewGroup.LayoutParams.MATCH_PARENT, ViewGroup.LayoutParams.WRAP_CONTENT)); // 広告を表示するべきViewにaddView
    }
}

public static FrameLayout createAdView(NativeAd nativeAd, Context context) {
        final int FMP = FrameLayout.LayoutParams.MATCH_PARENT;
        final int LMP = LinearLayout.LayoutParams.MATCH_PARENT;
        final int LWC = LinearLayout.LayoutParams.WRAP_CONTENT;


        // 広告枠の設定
        FrameLayout layout = new FrameLayout(context);
        layout.setLayoutParams(new ViewGroup.LayoutParams(FMP, FMP));
        layout.setBackgroundColor(Color.WHITE);

        FrameLayout nativeAdContainer = new FrameLayout(context);
        nativeAdContainer.setLayoutParams(new FrameLayout.LayoutParams(
                Utilities.convertDpToPixel(context, 300),
                Utilities.convertDpToPixel(context, 250)));
        layout.addView(nativeAdContainer);

        // 広告枠のレイアウト
        LinearLayout nativeAdFrame = new LinearLayout(context);
        nativeAdFrame.setLayoutParams(new LinearLayout.LayoutParams(LMP, LMP));
        nativeAdFrame.setOrientation(LinearLayout.VERTICAL);
        nativeAdContainer.addView(nativeAdFrame);

        // Headerの設定
        LinearLayout headerWrapper = new LinearLayout(context);
        headerWrapper.setLayoutParams(new LinearLayout.LayoutParams(LMP, Utilities.convertDpToPixel(context, 30)));
        headerWrapper.setOrientation(LinearLayout.HORIZONTAL);
        headerWrapper.setPadding(0, 0, 0, Utilities.convertDpToPixel(context, 5));
        headerWrapper.setGravity(Gravity.LEFT);
        nativeAdFrame.addView(headerWrapper);

        // アイコンの設定
        ImageView nativeIcon = new ImageView(context);
        NativeAd.Image icon = nativeAd.getAdIcon();
        NativeAd.downloadAndDisplayImage(icon, nativeIcon);
        headerWrapper.addView(nativeIcon, new LinearLayout.LayoutParams(Utilities.convertDpToPixel(context, 30), LWC));

        // タイトルの設定
        LinearLayout nativeAdTitle = new LinearLayout(context);
        nativeAdTitle.setLayoutParams(new LinearLayout.LayoutParams(LMP, LMP));
        TextView titleView = new TextView(context);
        titleView.setTextColor(Color.BLACK);
        titleView.setTextSize(16);
        titleView.setLayoutParams(new LinearLayout.LayoutParams(LMP, LMP));
        titleView.setGravity(Gravity.CENTER_VERTICAL);
        titleView.setPadding(Utilities.convertDpToPixel(context, 3), 0, 0, Utilities.convertDpToPixel(context, 3));
        titleView.setSingleLine(true);
        titleView.setEllipsize(TextUtils.TruncateAt.END);
        String title = nativeAd.getAdTitle();
        titleView.setText(title);

        nativeAdTitle.addView(titleView);
        headerWrapper.addView(nativeAdTitle);

        // 画像または動画のViewを設定
        FrameLayout nativeAdImage = new FrameLayout(context);
        nativeAdImage.setLayoutParams(new FrameLayout.LayoutParams(
                Utilities.convertDpToPixel(context, 300),
                Utilities.convertDpToPixel(context, 157)));
        nativeAdFrame.addView(nativeAdImage);
        MediaView mediaView = new MediaView(context);
        // 動画/静止画兼用のとき
        mediaView.setLayoutParams(new ViewGroup.LayoutParams(
                ViewGroup.LayoutParams.MATCH_PARENT,
                ViewGroup.LayoutParams.MATCH_PARENT));
        mediaView.setNativeAd(nativeAd);
        nativeAdImage.addView(mediaView, new LinearLayout.LayoutParams(
                Utilities.convertDpToPixel(context, 300),
                Utilities.convertDpToPixel(context, 157)));

        // 本文をセット
        TextView nativeAdBody = new TextView(context);
        nativeAdBody.setLayoutParams(new LinearLayout.LayoutParams(LMP, Utilities.convertDpToPixel(context, 32)));
        nativeAdBody.setTextSize(12);
        nativeAdBody.setTextColor(Color.BLACK);
        nativeAdBody.setText(nativeAd.getAdBody());
        nativeAdBody.setLines(2);
        nativeAdBody.setEllipsize(TextUtils.TruncateAt.END);
        nativeAdFrame.addView(nativeAdBody);

        // footerの設定
        LinearLayout footerWrapper = new LinearLayout(context);
        footerWrapper.setLayoutParams(new LinearLayout.LayoutParams(LMP, LMP));
        footerWrapper.setOrientation(LinearLayout.HORIZONTAL);
        nativeAdFrame.addView(footerWrapper);

        LinearLayout footerLeftWrapper = new LinearLayout(context);
        footerLeftWrapper.setLayoutParams(new LinearLayout.LayoutParams(LMP, LMP, 1.0f));
        footerLeftWrapper.setGravity(Gravity.CENTER_VERTICAL | Gravity.LEFT);
        footerWrapper.addView(footerLeftWrapper);

        LinearLayout footerRightWrapper = new LinearLayout(context);
        footerRightWrapper.setLayoutParams(new LinearLayout.LayoutParams(LMP, LMP, 1.0f));
        footerRightWrapper.setGravity(Gravity.CENTER_VERTICAL | Gravity.RIGHT);
        footerWrapper.addView(footerRightWrapper);

        // 広告マークの設定
        TextView prTextView = new TextView(context);
        prTextView.setText("AD");
        prTextView.setTextColor(Color.WHITE);
        prTextView.setTextSize(12);
        prTextView.setLayoutParams(new ViewGroup.LayoutParams(
                Utilities.convertDpToPixel(context, 37),
                LWC));
        prTextView.setBackgroundColor(Color.rgb(254, 144, 0));
        prTextView.setGravity(Gravity.CENTER);
        footerLeftWrapper.addView(prTextView);

        // ソーシャルコンテキストの設定
        TextView nativeSocialContext = new TextView(context);
        nativeSocialContext.setTextColor(Color.BLACK);
        nativeSocialContext.setWidth(Utilities.convertDpToPixel(context, 130));
        nativeSocialContext.setTextSize(11);
        nativeSocialContext.setPadding(Utilities.convertDpToPixel(context, 3), 0, 0, 0);
        Utilities.setOneLineAndEllipsisForTextView(nativeSocialContext);
        //〇〇人が利用中ですorドメインが表示される
        nativeSocialContext.setText(nativeAd.getAdSocialContext() != null ? nativeAd.getAdSocialContext() : "");
        footerLeftWrapper.addView(nativeSocialContext);

        // ボタンの設定
        LinearLayout nativeAdButtonArea = new LinearLayout(context);
        nativeAdButtonArea.setLayoutParams(new LinearLayout.LayoutParams(LMP, LMP));
        nativeAdButtonArea.setGravity(Gravity.CENTER);

        TextView nativeAdButton = new TextView(context);
        nativeAdButton.setLayoutParams(new LinearLayout.LayoutParams(
                Utilities.convertDpToPixel(context, 130),
                Utilities.convertDpToPixel(context, 25)));
        nativeAdButton.setTextColor(Color.WHITE);
        nativeAdButton.setTextSize(10);
        nativeAdButton.setBackgroundColor(Color.rgb(51, 204, 102));
        nativeAdButton.setGravity(Gravity.CENTER);

        // ボタンにborderや角丸を設定
        GradientDrawable borders = new GradientDrawable();
        borders.setColor(Color.rgb(51, 204, 102));
        borders.setCornerRadius(10);
        borders.setStroke(3, Color.rgb(51, 204, 102));
        // setBackgroundDrawableはDeprecatedですが、古いバージョンの端末サポートのため使用しています
        nativeAdButton.setBackgroundDrawable(borders);
        Utilities.setOneLineAndEllipsisForTextView(nativeAdButton);
        nativeAdButton.setText(nativeAd.getAdCallToAction());
        nativeAdButtonArea.addView(nativeAdButton);
        footerRightWrapper.addView(nativeAdButtonArea);

        // AdChoiceの設定
        LinearLayout adChoiceContainer = new LinearLayout(context);
        adChoiceContainer.setGravity(Gravity.RIGHT);
        nativeAdImage.addView(adChoiceContainer, new LinearLayout.LayoutParams(LMP, LWC));
        AdChoicesView adChoicesView = new AdChoicesView(context, nativeAd, true);
        adChoiceContainer.addView(adChoicesView);
        nativeAd.registerViewForInteraction(nativeAdImage);

        return layout;
    }
}


```

Utilities.java
```java
import android.content.Context;
import android.text.TextUtils;
import android.widget.TextView;

public class Utilities {
    /**
     * DPをピクセルに変換
     *
     * @param context Context
     * @param dp      dp
     * @return pixel
     */
    public static int convertDpToPixel(Context context, int dp) {
        // density (比率)を取得する
        float density = context.getResources().getDisplayMetrics().density;

        // 50 dp を pixel に変換する ( dp × density + 0.5f（四捨五入) )
        int px = (int) (dp * density + 0.5f);
        return px;
    }

    /**
     * TextViewの末尾に...を設置
     *
     * @param tv TextView
     */
    public static void setOneLineAndEllipsisForTextView(TextView tv) {
        tv.setHorizontallyScrolling(true);
        tv.setLines(1);
        tv.setEllipsize(TextUtils.TruncateAt.END);
    }
}
```

### 実装時の注意事項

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

#### テスター登録(2017年3月~)
現在Facebookテスト広告を表示するにはテスター登録が必須となりました。  
お手数ではございますが、テスト開始時にはサポートまでご連絡ください。

#### テスト用ID

テスト広告の表示に使用するAd Generationの広告枠IDです。   
このIDをセットしたままアプリをリリースしないようご注意ください。   

|ID|説明|
|----|----|
|32780|FacebookAudienceNetworkが設定されています|
|28612|FacebookAudienceNetwork / Zucks(バナー)が設定されています|
|32791|FacebookAudienceNetwork / GunosyAds / Zucks(バナー)が設定されています|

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

### 参考

- [NativeAdクラスリファレンス](https://developers.facebook.com/docs/reference/android/current/class/NativeAd/)
- [FacebookAudienceNetwork 実装ガイドライン](https://developers.facebook.com/docs/audience-network/guidelines/native-ads?locale=ja_JP)
- [FacebookAudiecneNetwork NativeAd実装サンプル](https://developers.facebook.com/docs/android/downloads)
- [オーディエンスネットワークのよくある質問](https://developers.facebook.com/docs/audience-network/faq?locale=ja_JP)
