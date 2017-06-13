# Android SDK ネイティブ広告

## はじめに

- 開発環境としてAndroid Studioを利用し、インストール後の各種設定は準備されていることを前提とした手順となります。
- [サンプルアプリはこちらです。](https://github.com/AdGeneration/ADG-Android-SDK)

### 対応バージョン

Android 2.1以降

### 導入の流れ

1. SDKをダウンロードします  
↓  
2. プロジェクトにSDKを追加します  
↓  
3. AndroidManifest.xmlの設定を行います  
↓  
4. Google Play Servicesの設定を行います  
↓  
5. 例を参考に広告表示の実装を行います  
↓  
6. proguardの設定を行います  

## 1. SDKをダウンロードする ~ 4. Google Play Servicesを設定する

[Android SDK Getting Started / バナー広告](./Banner_Ad_Android)からご確認ください。

## 5. 広告表示を実装する

`start()`を行う前に、ネイティブ広告オブジェクトをdelegateメソッドで取得するための`setUsePartsResponse()`の設定を行います。

```java
adg = new ADG(this);
adg.setLocationId("32791");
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

`mediationNativeAd`からネイティブ広告オブジェクトが取得できます。  
ネイティブ広告オブジェクトは`ADGNativeAd`クラスです。  
参照するために、該当クラスのimportに以下を追加してください。  

```java
import com.socdm.d.adgeneration.nativead.ADGNativeAd;
```

Object型から`ADGNativeAd`へキャストし、クラス判定を行ってからアクセスしてください。
`ADGNativeAd`からネイティブ広告パーツを取得するメソッドは以下の通りです。

| 要素名                        | メソッド                               |
|------------------------------|---------------------------------------|
| タイトル                      | ADGNativeAd.getTitle().getText()      |
| メイン画像(長方形画像)URL       | ADGNativeAd.getMainImage().getUrl()   |
| アイコン画像(正方形画像)URL     | ADGNativeAd.getIconImage().getUrl()   |
| リード文                      | ADGNativeAd.getDesc().getValue()      |
| CTA(Call to action)のテキスト | ADGNativeAd.getCtatext().getValue()   |
| 広告主                        | ADGNativeAd.getSponsored().getValue() |


### 実装

アプリに応じてカスタマイズください（画像ロード処理の非同期化など）。

作成される広告イメージ  
<img src="./img/sdk_android_img003.png" width="300px" style="border: 1px solid #dddddd"></img>

```java
@Override
public void onReceiveAd(Object _nativeAd) {

    if (adg != null && _nativeAd instanceof ADGNativeAd) { // クラス判定
        ADGNativeAd nativeAd = (ADGNativeAd) _nativeAd; // キャスト

        // インフォメーションアイコンのデフォルト表示OFF
        // デフォルト表示しない場合は必ずADGInformationIconViewの設置を実装してください
        adg.setInformationIconViewDefault(false);

        FrameLayout layout = this.createAdView(nativeAd, getApplicationContext());

        // クリックやローテーションの制御に必要なため必ず記述してください
        adg.delegateViewManagement(layout, nativeAd);

        ad_container.addView(layout, new LinearLayout.LayoutParams(ViewGroup.LayoutParams.MATCH_PARENT, ViewGroup.LayoutParams.WRAP_CONTENT)); // 広告を表示するべきViewにaddView
    }
}
```
```java
private FrameLayout createAdView(ADGNativeAd nativeAd, Context context) {
    // 広告枠の設定
    FrameLayout layout = new FrameLayout(context);
    layout.setLayoutParams(new ViewGroup.LayoutParams(
            FrameLayout.LayoutParams.MATCH_PARENT,
            FrameLayout.LayoutParams.MATCH_PARENT));
    layout.setBackgroundColor(Color.WHITE);

    // 広告枠のレイアウト設定
    LinearLayout nativeAdContainer = new LinearLayout(context);
    nativeAdContainer.setLayoutParams(new LinearLayout.LayoutParams(
            Utilities.convertDpToPixel(context, 300),
            Utilities.convertDpToPixel(context, 250)));
    nativeAdContainer.setOrientation(LinearLayout.VERTICAL);
    layout.addView(nativeAdContainer);

    // Headerの設定
    LinearLayout headerWrapper = new LinearLayout(context);
    headerWrapper.setLayoutParams(new LinearLayout.LayoutParams(
            LinearLayout.LayoutParams.WRAP_CONTENT,
            Utilities.convertDpToPixel(context, 30)));
    headerWrapper.setOrientation(LinearLayout.HORIZONTAL);
    headerWrapper.setGravity(Gravity.LEFT);
    nativeAdContainer.addView(headerWrapper);

    // アイコン画像の設定
    if (nativeAd.getIconImage() != null) {
        ImageView adIconView = new ImageView(context);
        adIconView.setLayoutParams(new ViewGroup.LayoutParams(
                Utilities.convertDpToPixel(context, 30),
                ViewGroup.LayoutParams.WRAP_CONTENT));
        String adIconImageUrl = nativeAd.getIconImage().getUrl();

        // 画像をロードします(方法については任意で行ってください)
        new DownloadImageAsync(adIconView).execute(adIconImageUrl);

        headerWrapper.addView(adIconView);
    }

    // タイトルと広告マークを縦に並べる
    LinearLayout titlesWrapper = new LinearLayout(context);
    titlesWrapper.setLayoutParams(new LinearLayout.LayoutParams(
            LinearLayout.LayoutParams.WRAP_CONTENT,
            LinearLayout.LayoutParams.WRAP_CONTENT));
    titlesWrapper.setOrientation(LinearLayout.VERTICAL);
    titlesWrapper.setPadding(Utilities.convertDpToPixel(context, 6), 0, 0, 0);
    headerWrapper.addView(titlesWrapper);

    // タイトルの設定
    if (nativeAd.getTitle() != null) {
        LinearLayout nativeAdTitle = new LinearLayout(context);
        nativeAdTitle.setLayoutParams(new LinearLayout.LayoutParams(
                LinearLayout.LayoutParams.WRAP_CONTENT,
                Utilities.convertDpToPixel(context, 16)));
        TextView titleView = new TextView(context);
        titleView.setTextColor(Color.BLACK);
        titleView.setTextSize(9);
        titleView.setLayoutParams(new ViewGroup.LayoutParams(
                LinearLayout.LayoutParams.WRAP_CONTENT,
                LinearLayout.LayoutParams.WRAP_CONTENT));
        titleView.setPadding(0, 0, 0, Utilities.convertDpToPixel(context, 3));
        titleView.setTypeface(Typeface.DEFAULT_BOLD);
        String title = nativeAd.getTitle().getText();
        Utilities.setOneLineAndEllipsisForTextView(titleView);
        titleView.setText(title);
        nativeAdTitle.addView(titleView);
        titlesWrapper.addView(nativeAdTitle);
    }

    // 広告マークの設定
    TextView prTextView = new TextView(context);
    prTextView.setText("広告");
    prTextView.setTextColor(Color.rgb(218, 218, 218));
    prTextView.setTextSize(9);
    prTextView.setLayoutParams(new ViewGroup.LayoutParams(
            LinearLayout.LayoutParams.WRAP_CONTENT,
            LinearLayout.LayoutParams.WRAP_CONTENT));
    titlesWrapper.addView(prTextView);

    // リード文の設定
    if (nativeAd.getDesc() != null) {
        TextView descView = new TextView(context);
        descView.setLayoutParams(new LinearLayout.LayoutParams(
                LinearLayout.LayoutParams.WRAP_CONTENT,
                Utilities.convertDpToPixel(context, 24)));
        descView.setTextSize(8);
        descView.setTextColor(Color.rgb(218, 218, 218));
        descView.setPadding(0, Utilities.convertDpToPixel(context, 6), 0, Utilities.convertDpToPixel(context, 6));
        nativeAdContainer.addView(descView);
        Utilities.setOneLineAndEllipsisForTextView(descView);
        String desc = nativeAd.getDesc().getValue();
        descView.setText(desc);
    }

    // メイン画像の設定
    FrameLayout nativeAdImage = new FrameLayout(context);
    nativeAdImage.setLayoutParams(new FrameLayout.LayoutParams(
            Utilities.convertDpToPixel(context, 300),
            Utilities.convertDpToPixel(context, 156)));
    nativeAdContainer.addView(nativeAdImage);
    if (nativeAd.getMainImage() != null) {
        ImageView adCoverView = new ImageView(context);
        adCoverView.setLayoutParams(new ViewGroup.LayoutParams(
                ViewGroup.LayoutParams.MATCH_PARENT,
                ViewGroup.LayoutParams.MATCH_PARENT));
        adCoverView.setAdjustViewBounds(true);
        adCoverView.setScaleType(ImageView.ScaleType.FIT_CENTER);
        String adCoverImageUrl = nativeAd.getMainImage().getUrl();

        // 画像をロードします(方法については任意で行ってください)
        new DownloadImageAsync(adCoverView).execute(adCoverImageUrl);

        nativeAdImage.addView(adCoverView);
    }

    // インフォメーションアイコンの設定
    ADGInformationIconView infoIcon = new ADGInformationIconView(context, nativeAd);
    nativeAdImage.addView(infoIcon);

    // Bottomの設定
    LinearLayout bottomWrapper = new LinearLayout(context);
    bottomWrapper.setLayoutParams(new LinearLayout.LayoutParams(
            LinearLayout.LayoutParams.MATCH_PARENT,
            LinearLayout.LayoutParams.MATCH_PARENT
    ));
    bottomWrapper.setOrientation(LinearLayout.HORIZONTAL);
    bottomWrapper.setGravity(Gravity.LEFT);
    nativeAdContainer.addView(bottomWrapper);

    LinearLayout bottomLeftWrapper = new LinearLayout(context);
    bottomLeftWrapper.setLayoutParams(new LinearLayout.LayoutParams(
            LinearLayout.LayoutParams.MATCH_PARENT,
            LinearLayout.LayoutParams.MATCH_PARENT,
            1.0f));
    bottomLeftWrapper.setGravity(Gravity.CENTER_VERTICAL | Gravity.LEFT);
    bottomWrapper.addView(bottomLeftWrapper);

    LinearLayout bottomRightWrapper = new LinearLayout(context);
    bottomRightWrapper.setLayoutParams(new LinearLayout.LayoutParams(
            LinearLayout.LayoutParams.MATCH_PARENT,
            LinearLayout.LayoutParams.MATCH_PARENT,
            1.0f));
    bottomRightWrapper.setGravity(Gravity.CENTER_VERTICAL | Gravity.RIGHT);
    bottomWrapper.addView(bottomRightWrapper);

    // 広告主の設定
    TextView spTextView = new TextView(context);
    spTextView.setLayoutParams(new LinearLayout.LayoutParams(
            Utilities.convertDpToPixel(context, 150),
            Utilities.convertDpToPixel(context, 14)));
    spTextView.setTextSize(8);
    spTextView.setTextColor(Color.rgb(218, 218, 218));
    spTextView.setText(
            (nativeAd.getSponsored() != null && nativeAd.getSponsored().getValue() != null) ?
                    "sponsored by " + nativeAd.getSponsored().getValue() : "sponsored");
    Utilities.setOneLineAndEllipsisForTextView(spTextView);
    bottomLeftWrapper.addView(spTextView);

    // ボタンの設定
    LinearLayout nativeAdButtonArea = new LinearLayout(context);
    nativeAdButtonArea.setLayoutParams(new LinearLayout.LayoutParams(
            LinearLayout.LayoutParams.MATCH_PARENT,
            LinearLayout.LayoutParams.MATCH_PARENT));
    nativeAdButtonArea.setGravity(Gravity.CENTER);

    TextView nativeAdButton = new TextView(context);
    nativeAdButton.setLayoutParams(new LinearLayout.LayoutParams(
            Utilities.convertDpToPixel(context, 130),
            Utilities.convertDpToPixel(context, 25)));
    nativeAdButton.setTextColor(Color.rgb(11, 144, 255));
    nativeAdButton.setTextSize(12);
    nativeAdButton.setBackgroundColor(Color.WHITE);
    nativeAdButton.setGravity(Gravity.CENTER);

    // ボタンにborderや角丸を設定
    GradientDrawable borders = new GradientDrawable();
    borders.setColor(Color.WHITE);
    borders.setCornerRadius(10);
    borders.setStroke(3, Color.rgb(11, 144, 255));
    //setBackgroundDrawableはDeprecatedですが、古いバージョンの端末サポートのため使用しています
    nativeAdButton.setBackgroundDrawable(borders);
    nativeAdButton.setText(
            (nativeAd.getCtatext() != null && nativeAd.getCtatext().getValue() != null) ?
                    nativeAd.getCtatext().getValue() : "詳しくはこちら");
    Utilities.setOneLineAndEllipsisForTextView(nativeAdButton);
    nativeAd.setClickEvent(nativeAdButton); // ボタンへのタップ設定

    nativeAdButtonArea.addView(nativeAdButton);
    bottomRightWrapper.addView(nativeAdButtonArea);

    return layout;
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

DownloadImageAsync.java
```java
import android.graphics.Bitmap;
import android.graphics.BitmapFactory;
import android.os.AsyncTask;
import android.util.Log;
import android.widget.ImageView;
import java.net.URL;

/**
 * Download image asynchronously from URL
 */
public class DownloadImageAsync extends AsyncTask<String, Void, Bitmap> {
    private ImageView imageView;

    public DownloadImageAsync(ImageView imageView) {
        this.imageView = imageView;
    }

    @Override
    protected Bitmap doInBackground(String... params) {
        try {
            String imageUrl = params[0];
            return BitmapFactory.decodeStream(new URL(imageUrl).openStream());
        } catch (Exception e) {
            Log.e("Error", e.getMessage());
            e.printStackTrace();
        }
        return null;
    }

    @Override
    protected void onPostExecute(Bitmap bitmap) {
        this.imageView.setImageBitmap(bitmap);
    }
}
```

### 注意事項

- stopを呼び出したタイミングにて、delegateViewManagementにセットされたViewインスタンスは、親ViewからのremoveViewが呼ばれます。
- テストではタップの確認も行ってください。
- 画像のロードはアプリ側で実装する必要があります。
- ADGクラスは1つの広告枠に対して1つのインスタンスを生成してください。
- **広告枠の設定によっては各ネイティブ広告オブジェクトのパラメータの値がnullになる場合があります。**
  例えば、GunosyAdsではCTA取得できません。接続先アドネットワーク毎に違いがございますので、nullを考慮した実装をお願いいたします。画像の縦横サイズも含め、すべてがoptionalな値です。
- PR表記をつける等して広告であることを示してください。
- **画像は、アスペクト比を変えず、切れることのないようしてください。**
  **(ImageViewのscaleTypeをFIT_CENTERに設定)**
- レスポンスにSponsoredがある場合は表示してください。
- Facebook Audience Networkも併用配信したい場合は、別途SDK連携が必要になります。[Facebook Audience Network ネイティブ広告 SDK連携 Android](./FacebookAudienceNetwork_Native_Ad_Android)

### インフォメーションアイコン（オプトアウトリンク）について

**※ 2016/12/8(v2.4.2)より必須項目となりました**

v2.4.2より、ターゲティングを行っている広告の場合にはデフォルトでインフォメーションアイコン（オプトアウトリンク）が表示されるようになります（ターゲティングを行っていない広告の場合は表示されません）。  
インフォメーションアイコンはタップすることで、DSP事業者が指定したオプトアウトWebサイトページへ遷移します。  
オプトアウトリンクはユーザーが広告のターゲティングをオプトアウト（拒否）することにより、ユーザーに関する情報の関連付けを防ぐことを可能とし、設置することで配信できるDSP事業者が増加します。  

表示される場所は、`delegateViewManagement(View view)`で指定したViewの右上に設置されます。  
デフォルトの表示位置から変更する場合は、`ADG.setInformationIconViewDefault(boolean b)`を設定し、`ADGInformationIconView`を生成してください。  
ターゲティングを行っていない広告の場合は、`ADGInformationIconView`を生成してもアイコンは表示されません。  

インフォメーションアイコンの表示確認は、テストID`44941`を使用してください。  

### 動画広告の実装について(Android: v2.7.0~(ADG-2.7.0.jar))
```java
/*
nativeAdは、
onReceiveAd(Object mediationNativeAd)
から取得できるADGNativeAdオブジェクトです。
必ずisValid()を呼び出し、動画配置が有効かどうかチェックしてください。
*/
ADGVideo video = nativeAd.getVideo();
if (video != null && video.isValid()) {
  ADGVideoView videoView = new ADGVideoView(context);
  videoView.setVideo(video);
  nativeAdImage.addView(
    videoView,
    ViewGroup.LayoutParams.MATCH_PARENT,
    ViewGroup.LayoutParams.MATCH_PARENT);
}
```
#### Activityにおける画面遷移時の実装

- onResumeでADGVideoViewのstartを呼んでください
- onPauseでADGVideoViewのpauseを呼んでください

#### 動画広告実装時注意事項
- 動画広告は必ずしも配信されるわけではありません。動画案件が出ない場合は、静止画を配置するような実装をする必要があります。
- 動画広告は自動で再生されます。任意のタイミングで再生したい場合はAPIリファレンスを参照下さい。
- `android:hardwareAccelerated` がfalseの場合は`true`にして下さい。

#### 動画広告開始について
- 現在動画を使ったネイティブ広告用のテストIDを公開しておりません。
- 実際に動画広告配信するまでには、本番広告枠を作成し、
アプリから広告リクエストを行う必要があります。
詳細についてはサポートまでご連絡ください。



### テスト用ID

テスト広告の表示に使用するAd Genrationの広告枠IDです。  
このIDをセットしたままアプリをリリースしないようご注意ください。  

|ID|説明|
|----|----|
| 48636 | RTB/Gunosy/自社広告のテスト広告 |

## 6. proguardの設定をする

[Android SDK Getting Started / バナー広告](,/Banner_Ad_Android)からご確認ください。
