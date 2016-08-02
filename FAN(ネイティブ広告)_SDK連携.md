# SDK実装の流れ

1. AdGeneraitonのSDKを実装します  
　↓  
2. SDK連携にあたっての共通作業を行います  
　↓  
3. SDK連携対象アドネットワークのSDKを追加します

# 1.AdGenerationSDK実装

AdGenerationの広告が表示される最新環境であることを前提とします。

下記の該当するマニュアルにてAdGeneration SDKを実装します。

- バナー・ネイティブ広告
  - [iOS SDK導入マニュアル（バナー・ネイティブ広告）](https://github.com/AdGeneration/sdk/wiki/iOSSDK%E5%B0%8E%E5%85%A5%E3%82%AC%E3%82%A4%E3%83%89)
  - [Android SDK導入マニュアル（バナー・ネイティブ広告）](https://github.com/AdGeneration/sdk/wiki/AndroidSDK%E5%B0%8E%E5%85%A5%E3%82%AC%E3%82%A4%E3%83%89)
- インタースティシャル広告
  - [iOS SDK導入マニュアル（インターステシャル広告）](https://github.com/AdGeneration/sdk/wiki/%E3%82%A4%E3%83%B3%E3%82%BF%E3%83%BC%E3%82%B9%E3%83%86%E3%82%A3%E3%82%B7%E3%83%A3%E3%83%AB_iOSSDK%E5%B0%8E%E5%85%A5%E3%82%AC%E3%82%A4%E3%83%89)
  - [Android SDK導入マニュアル（インターステシャル広告）](https://github.com/AdGeneration/sdk/wiki/%E3%82%A4%E3%83%B3%E3%82%BF%E3%83%BC%E3%82%B9%E3%83%86%E3%82%A3%E3%82%B7%E3%83%A3%E3%83%AB_AndroidSDK%E5%B0%8E%E5%85%A5%E3%82%AC%E3%82%A4%E3%83%89)

  ※Plugin（Unity、Cocos2d-x、Titanium）での対応はお問い合わせください。
​

# 2.SDK連携にあたっての共通作業

## 注意事項

- 対応のOSバージョンはアドネットワーク毎に異なります。
- 連携先によっては在庫切れが多いものもございます。
- 在庫切れ対策としてエラーの際の再リクエストが行われることをご確認ください。
  - iOSの場合はADGManagerViewControllerFailedToReceiveAd
  - Androidの場合はonFailedToReceiveAd
- 連携先SDKを抜いた状態で動作させるとエラーを起こすことが可能です。
- テスト用IDをセットしたままリリースしないようにしてください。
- 動画SDKの場合、ローテーション時間は動画の再生完了を基準とします。

## iOS実装（共通）

- 広告のロードに失敗した場合は再リクエストや非表示等の処理を必ず実装してください。


```
//iOS(Objective-C)エラー時再リクエストコード例
- (void)ADGManagerViewControllerFailedToReceiveAd:(ADGManagerViewController *)adgManagerViewController
                                             code:(kADGErrorCode)code {
    switch (code) {
        case kADGErrorCodeExceedLimit:
        case kADGErrorCodeNeedConnection:
            break;
        default:
            [adgManagerViewController loadRequest];
            break;
    }
}
```

- 「広告タップ時のアプリ内ブラウザ起動」「動画のインビュー判定」のため、最前面にあるUIRootViewControllerをセットしてください。

```
_adg.rootViewController = self;
```

- 合わせて広告破棄のタイミングでnilをセットしてください。

```
- (void) dealloc {
    _adg.rootViewController = nil;
```

- XcodeのOther Linker Flagsに-ObjCを指定します。
- 接続先SDKをプロジェクトに追加します。
   - 対象外バージョンで動作するアプリの場合、追加の際はoptionalを指定してください。
- 接続先SDKで必要なframeworkをプロジェクトに追加します。
   - AdSupport.frameworkはoptionalを指定してください。

## Android実装（共通）

- 広告のロードに失敗した場合は再リクエストや非表示等の処理を必ず実装してください。

```
//Android(Java)エラー時再リクエストコード例
class AdListener extends ADGListener {
    @Override
    public void onFailedToReceiveAd(ADGErrorCode code) {
        // 不通とエラー過多のとき以外はリトライ
        switch (code) {
        case EXCEED_LIMIT:
        case NEED_CONNECTION:
            break;
        default:
            if (adg != null) {
                adg.start();
            }
            break;
        }
    }
}
```

- 接続に必要なファイルをプロジェクトに追加します。
- 接続に必要なpermissionをAndroidManifestに記述します。
- 接続に必要なActivityをAndroidManifestに記述します。
- Proguardを使う場合は設定をproguard-project.txtに記述します。

# 3.連携対象アドネットワークSDK追加

「Facebook広告（FAN) SDK」は以下よりダウンロードしてください。

 - iOS版　
  - [FBAudienceNetwork.framework ver4.10.1](https://origincache.facebook.com/developers/resources/?id=FacebookSDKs-iOS-20160316.zip)
 - Android版
  - [AudienceNetwork.jar ver4.9.0](https://origincache.facebook.com/developers/resources/?id=facebook-android-sdk-4.9.0.zip)  
 （AudienceNetwork/binフォルダ配下です）

## FAN NativeAd 詳細

### タップ後の挙動について

- FAN広告のタップ時の動作をカスタマイズすることはできません。  
- いずれの場合もFANの仕様に従います。
    - アプリ内ブラウザでのWebページ表示
    - モーダルでのストア表示
    - プレイヤーでの動画再生

### テストについて

実機でのFANの広告はFacebookユーザーとしてのターゲティングができたときに表示されます。  
下記の三つをご確認ください。

- Facebookアプリにログインした端末でFANの広告が表示されること。
- Facebookアプリにログインしていない端末でFAN以外の広告がスムーズに表示されること。
- 広告のタップによる開閉が正常に行われること。

シミュレータ/エミュレータの場合は必ずテスト広告が表示されます。  
ターゲティングについて詳しくは[オーディエンスネットワークのよくある質問](https://developers.facebook.com/docs/audience-network/faq?locale=ja_JP)に記載されています。

## iOS

### 対応iOSバージョン

- 7.0〜

### サイズ指定

タップ領域等に影響しますので、正しく指定してください。

```
// iOSでのサイズ指定例
@"adtype" : @(kADG_AdType_Free),
@"w" : @(300),
@"h" :@(250)
```

### 必要なframework

- AdSupport.framework
- StoreKit.framework
- CoreMotion.framework
- CoreMedia.framework
- AVFoundation.framework

### 無効なプロパティ

- adScale
- preventAccidentClick

### 無効なdelegate

- ADGManagerViewControllerOpenUrl
- ADGManagerViewControllerReceiveFiller

### 実装方法

#### インポート

```
#import <ADG/ADGManagerViewController.h> // ADGインポート
#import <FBAudienceNetwork/FBAdSettings.h> // FB import for test
#import <FBAudienceNetwork/FBNativeAd.h> // FB import
#import <FBAudienceNetwork/FBAdChoicesView.h> // FB import
#import <FBAudienceNetwork/FBMediaView.h> // FB import
```

#### Delegate設定

```
@interface ViewController : UIViewController <ADGManagerViewControllerDelegate>
```

#### property

```
@property (nonatomic, retain) ADGManagerViewController *adg; // AdGeneration
@property (retain, nonatomic) FBNativeAd *nativeAd; // FBNativeAd
```

#### AdGeneration枠生成、ローテーション再開

```
- (void)viewDidAppear:(BOOL)animated {
    [super viewDidAppear:animated];
    if (!_adg) {
        NSDictionary *adgparam = @{
                                   @"locationid" : @"広告枠ID",
                                   @"adtype" : @(kADG_AdType_Free),
                                   @"originx" : @(0),
                                   @"originy" : @(0),
                                   @"w" : @(300),
                                   @"h" : @(250)
                                   };
        self.adg = [[ADGManagerViewController alloc] initWithAdParams:adgparam adView:_adView];
        _adg.delegate = self;
        _adg.rootViewController = self;
        [_adg setFillerRetry:NO];
        [_adg setUsePartsResponse:YES];
        [_adg loadRequest];
    } else {
        [_adg resumeRefresh];
    }
}
```

#### 破棄とローテーション停止

```
// 通常の広告同様の破棄に加え、FBNativeAdのインスタンスを保持していればそれの破棄が必要です。
- (void) dealloc {
    // アドジェネの破棄
    // アドジェネの破棄は画面のdealloc等、広告の表示が終わるタイミングで行ってください。
    _adg.delegate = nil;
    _adg.rootViewController = nil;
    _adg = nil;
    _nativeAd = nil;
}

- (void) viewDidDisappear:(BOOL)animated{
    [super viewDidDisappear:animated];

    // ローテーション停止
    if(_adg)
    {
        [_adg pauseRefresh];
    }
}
```

#### エラー時のリトライ
```
// 通常の広告と同様です
- (void)ADGManagerViewControllerFailedToReceiveAd:(ADGManagerViewController *)adgManagerViewController code:(kADGErrorCode)code {
    NSLog(@"%@", @"ADGManagerViewControllerFailedToReceiveAd secondView");
    // 不通とエラー過多のとき以外はリトライ
    switch (code) {
     case kADGErrorCodeExceedLimit:
     case kADGErrorCodeNeedConnection:
     break;
     default:
     [adgManagerViewController loadRequest];
     break;
     }
}
```

#### NativeAdの配置

- `(void)ADGManagerViewControllerReceiveAd:(ADGManagerViewController *)adgManagerViewController mediationNativeAd:(id)mediationNativeAd {`のDelegateでmediationNativeAdを使って配置します。mediationNativeAdにFBNativeAdのインスタンスが格納されてきます。
- 下記は実装サンプルとなります。  
アプリに応じてカスタマイズください（画像ロード処理の非同期化等）。
- FBNativeAdの各要素の詳細はクラスリファレンスをご参照ください。  
[https://developers.facebook.com/docs/reference/ios/current/class/FBNativeAd/](https://developers.facebook.com/docs/reference/ios/current/class/FBNativeAd/)

```
- (void)ADGManagerViewControllerReceiveAd:(ADGManagerViewController *)adgManagerViewController
                        mediationNativeAd:(id)mediationNativeAd {

    if ([mediationNativeAd isKindOfClass:[FBNativeAd class]]) {
        if (self.nativeAd) {
            [self.nativeAd unregisterView];
        }
        FBNativeAd *nativeAd = (FBNativeAd *)mediationNativeAd;
        self.nativeAd = nativeAd;
        UIView *nativeAdView = [self createFBNativeAdView:self adgManagerViewController:self.adg nativeAd:nativeAd];

        // ViewのADGManagerViewControllerクラスインスタンスへのセット（ローテーション時等の破棄制御並びに表示のため）
        [adgManagerViewController delegateViewManagement:nativeAdView];
        [_adView addSubview:nativeAdView];
    }
}

- (UIView *)createFBNativeAdView:(UIViewController *)viewController
        adgManagerViewController:(ADGManagerViewController *)adgManagerViewController
                        nativeAd:(FBNativeAd *)nativeAd {
    // アイコン
    NSData *iconImageData = [NSData dataWithContentsOfURL:nativeAd.icon.url];
    UIImageView *iconImageView = [[UIImageView alloc] initWithFrame:CGRectMake(4, 4, 30, 30)];
    iconImageView.image = [UIImage imageWithData:iconImageData];

    // タイトル
    UILabel *titleLbl = [[UILabel alloc] initWithFrame:CGRectMake(38, 4, 258, 15)];
    titleLbl.numberOfLines = 1;
    titleLbl.font = [titleLbl.font fontWithSize:13];
    titleLbl.text = nativeAd.title;

    // 広告マーク
    UILabel *adTextLabel = [[UILabel alloc] initWithFrame:CGRectMake(40, 20, 28, 14)];
    adTextLabel.textColor = [UIColor lightGrayColor];
    adTextLabel.font = [adTextLabel.font fontWithSize:11];
    adTextLabel.text = @"広告";

    // 本文
    UILabel *descriptionLbl = [[UILabel alloc] initWithFrame:CGRectMake(4, 30, 296, 40)];
    descriptionLbl.numberOfLines = 2;
    descriptionLbl.font = [descriptionLbl.font fontWithSize:11];
    descriptionLbl.text = nativeAd.body;
    descriptionLbl.textColor = [UIColor lightGrayColor];

    // メインイメージ
    // 動画/静止画兼用のときはFBMediaViewを使用する
    // FBMediaViewはFANのSDKが提供している動画/静止画の出し分けを行うクラスとなります。
    FBMediaView *mainImageView = [[FBMediaView alloc] initWithFrame:CGRectMake(4, 64, 292, 156)];
    [mainImageView setNativeAd:nativeAd];
    mainImageView.clipsToBounds = YES;

    /*
     静止画のみのコード例
     静止画のみのときはnativeAd.coverImage.urlを元にUIImageを生成する
     NSData *coverImageData = [NSData
     dataWithContentsOfURL:nativeAd.coverImage.url];
     UIImage *coverImage = [UIImage imageWithData:coverImageData];
     UIImageView *mainImageView = [[UIImageView alloc] init];
     mainImageView.frame = CGRectMake(0, 0 , 300 , 156);
     mainImageView.image = coverImage;
     */

    // AdChoices（FANの広告オプトアウトへの導線です）
    FBAdChoicesView *adChoices = [[FBAdChoicesView alloc] initWithNativeAd:nativeAd expandable:YES];
    [adChoices setBackgroundShown:NO];
    [mainImageView addSubview:adChoices];

    // social
    UILabel *socialLbl = [[UILabel alloc] initWithFrame:CGRectMake(4, 228, 150, 20)];
    socialLbl.numberOfLines = 1;
    socialLbl.font = [socialLbl.font fontWithSize:10];
    socialLbl.textColor = [UIColor colorWithRed:0.7 green:0.7 blue:0.7 alpha:1.0];
    socialLbl.text = nativeAd.socialContext;

    // CTA
    UIButton *actionBtn = [[UIButton alloc] initWithFrame:CGRectMake(178, 223, 114, 25)];
    [actionBtn setTitle:nativeAd.callToAction forState:UIControlStateNormal];
    [actionBtn setTitleColor:[UIColor colorWithRed:0.12 green:0.56 blue:1.00 alpha:1.0] forState:UIControlStateNormal];
    [actionBtn.titleLabel setFont:[UIFont boldSystemFontOfSize:14]];
    actionBtn.backgroundColor = [UIColor whiteColor];
    actionBtn.layer.borderWidth = 1.0f;
    actionBtn.layer.borderColor = [[UIColor colorWithRed:0.12 green:0.56 blue:1.00 alpha:1.0] CGColor];
    actionBtn.layer.cornerRadius = 5.0f;
    actionBtn.titleEdgeInsets = UIEdgeInsetsMake(1.0f, 1.0f, 1.0f, 1.0f);

    UIView *nativeAdView = [[UIView alloc] initWithFrame:CGRectMake(0, 0, 300, 250)];
    [nativeAdView addSubview:iconImageView];
    [nativeAdView addSubview:titleLbl];
    [nativeAdView addSubview:adTextLabel];
    [nativeAdView addSubview:mainImageView];
    [nativeAdView addSubview:descriptionLbl];
    [nativeAdView addSubview:socialLbl];
    [nativeAdView addSubview:actionBtn];

    // AdChoices位置指定
    [adChoices updateFrameFromSuperview:UIRectCornerTopRight];

    // クリック領域の指定。詳細はリファレンスのregisterViewForInteractionを参照。
    // https://developers.facebook.com/docs/reference/ios/current/class/FBNativeAd/
    NSArray *clickableViews = @[ mainImageView, titleLbl, actionBtn, socialLbl ];
    [nativeAd registerViewForInteraction:nativeAdView
                      withViewController:viewController
                      withClickableViews:clickableViews];

    return nativeAdView;
}
```
※`[adgManagerViewController addMediationNativeAdView:nativeAdView]`を呼んでいる場合は、代わりに`[adgManagerViewController delegateViewManagement:nativeAdView]`を呼ぶようにしてください。  
既に導入されているお客様で、`[adgManagerViewController addMediationNativeAdView:nativeAdView]`を呼んでる場合は、ルートのViewControllerのaddChildViewControllerで、ADGManagerViewControllerのインスタンスを渡すようにしてください。  
`[self addChildViewController: _adg]`  
この指定がない場合、広告クリック時に正しく動作しない場合があります。  


### テスト広告の表示

下記の手順により実機でテスト広告を表示することが可能です。

- FANが配信設定された枠IDをセットして広告のリクエストを行う。
- ログにテスト広告表示のための指示が出力される。（XXXXXXXXXXXXXXXXXXXに入る文字列は環境によってユニークです）

```
2015-11-30 00:00:00.000 SampleApp[99999:9999999] [FBAudienceNetworkLog/FBAdSettings:95] When testing your app with Facebook's ad units you must specify the device hashed ID to ensure the delivery of test ads, add the following code before loading an ad: [FBAdSettings addTestDevice:@"XXXXXXXXXXXXXXXXXXX"]
```

- 指示の[FBAdSettings addTestDevice:@"XXXXXXXXXXXXXXXXXXX"]の箇所をコード上にペーストする。
- アプリのリリース時はペーストしたコードを削除してください。

### テスト用ID

- 28613

テスト広告の表示に使用するAdGenrationの広告枠IDです。  
このIDをセットしたままアプリをリリースしないようご注意ください。

### 参考

- FBNativeAdクラスリファレンス
 	- [https://developers.facebook.com/docs/reference/ios/current/class/FBNativeAd/](https://developers.facebook.com/docs/reference/ios/current/class/FBNativeAd/)
- FacebookAudienceNetwork 実装ガイドライン
	- [https://developers.facebook.com/docs/audience-network/guidelines/native-ads?locale=ja_JP](https://developers.facebook.com/docs/audience-network/guidelines/native-ads?locale=ja_JP)
- FacebookAudiecneNetwork NativeAd実装サンプル
	- 公式ページからSDKをダウンロードし、Samples/FBAudiecneNetowrk/NativeAdSample
	- [https://developers.facebook.com/docs/ios/downloads](https://developers.facebook.com/docs/ios/downloads)

## Android

### 対応AndroidOSバージョン

- 4.0.3〜

### サイズ指定

```
// Androidでのサイズ指定例
adg.setAdFrameSize(AdFrameSize.FREE.setSize(320, 50));
```

### 必要なpermission

```
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
```

### 必要なActivity

```
<activity android:name="com.facebook.ads.InterstitialAdActivity" android:configChanges="keyboardHidden|orientation|screenSize" />
```

### Proguard設定

Proguard適用後の広告表示についても必ずご確認ください。

```
-keep class com.facebook.ads.** { *;}
```

### 実装方法



##### インポート

```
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
// その他標準のクラスを必要に応じて追加してください。
```

##### AdGeneration枠生成

```
// 基本的にAdGenerationの通常広告と同様です
adg = new ADG(this);
adg.setLocationId("広告枠ID"); // AdGeneration広告枠ID
adg.setAdFrameSize(AdFrameSize.FREE.setSize(300, 250)); // サイズ指定（タップ領域等に影響しますので、正しく指定してください）
adg.setAdListener(new AdListener()); // Listener定義
adg.setReloadWithVisibilityChanged(false);
adg.setFillerRetry(false);
```

##### 破棄とローテーション停止、再開

```
@Override
protected void onResume() {
    super.onResume();
    // 広告表示/ローテーション再開
    if (adg != null) {
        adg.start();
    }
}
@Override
protected void onPause() {
    super.onPause();
    // ローテーション停止
    if (adg != null) {
        adg.pause();
    }
}
```

##### エラー時のリトライ

```
// 通常の広告と同様です
@Override
public void onFailedToReceiveAd(ADGErrorCode code) {
    // 不通とエラー過多のとき以外はリトライ
    switch (code) {
        case EXCEED_LIMIT:
        case NEED_CONNECTION:
            break;
        default:
            if (adg != null) {
                adg.start();
            }
            break;
    }
}
```

##### NativeAdの配置

- `onReceiveAd(Object mediationNativeAd)`のListenerでNativeAdのインスタンスを用いて実装します。
- 下記は実装サンプルとなります。  
アプリに応じてカスタマイズください。
- NativeAdの各要素の詳細はクラスリファレンスをご参照ください。  
[https://developers.facebook.com/docs/reference/android/current/class/NativeAd/](https://developers.facebook.com/docs/reference/android/current/class/NativeAd/)

```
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

private FrameLayout createAdView(NativeAd nativeAd, Context context) {
    // 広告枠の設定
    FrameLayout layout = new FrameLayout(context);
    layout.setLayoutParams(new ViewGroup.LayoutParams(
            FrameLayout.LayoutParams.MATCH_PARENT,
            FrameLayout.LayoutParams.MATCH_PARENT));
    layout.setBackgroundColor(Color.WHITE);

    FrameLayout nativeAdContainer = new FrameLayout(context);
    nativeAdContainer.setLayoutParams(new FrameLayout.LayoutParams(
            Utilities.convertDpToPixel(context, 300),
            Utilities.convertDpToPixel(context, 250)));
    layout.addView(nativeAdContainer);

    // 広告枠のレイアウト
    LinearLayout nativeAdFrame = new LinearLayout(context);
    nativeAdFrame.setLayoutParams(new LinearLayout.LayoutParams(
            LinearLayout.LayoutParams.MATCH_PARENT,
            LinearLayout.LayoutParams.MATCH_PARENT));
    nativeAdFrame.setOrientation(LinearLayout.VERTICAL);
    nativeAdContainer.addView(nativeAdFrame);

    // Headerの設定
    LinearLayout headerWrapper = new LinearLayout(context);
    headerWrapper.setLayoutParams(new LinearLayout.LayoutParams(
            LinearLayout.LayoutParams.MATCH_PARENT,
            Utilities.convertDpToPixel(context, 30)));
    headerWrapper.setOrientation(LinearLayout.HORIZONTAL);
    headerWrapper.setGravity(Gravity.LEFT);
    nativeAdFrame.addView(headerWrapper);

    // アイコンの設定
    ImageView nativeIcon = new ImageView(context);
    NativeAd.Image icon = nativeAd.getAdIcon();
    NativeAd.downloadAndDisplayImage(icon, nativeIcon);
    headerWrapper.addView(nativeIcon, new LinearLayout.LayoutParams(
            Utilities.convertDpToPixel(context, 30), ViewGroup.LayoutParams.WRAP_CONTENT));

    // タイトルと広告マークを縦に並べる
    LinearLayout titlesWrapper = new LinearLayout(context);
    titlesWrapper.setLayoutParams(new LinearLayout.LayoutParams(
            LinearLayout.LayoutParams.MATCH_PARENT,
            LinearLayout.LayoutParams.MATCH_PARENT));
    titlesWrapper.setOrientation(LinearLayout.VERTICAL);
    titlesWrapper.setPadding(Utilities.convertDpToPixel(context, 5), 0, 0, 0);
    headerWrapper.addView(titlesWrapper);

    // タイトルの設定
    LinearLayout nativeAdTitle = new LinearLayout(context);
    nativeAdTitle.setLayoutParams(new LinearLayout.LayoutParams(
            LinearLayout.LayoutParams.WRAP_CONTENT,
            Utilities.convertDpToPixel(context, 17)));
    TextView titleView = new TextView(context);
    titleView.setTextColor(Color.BLACK);
    titleView.setTextSize(10);
    titleView.setLayoutParams(new LinearLayout.LayoutParams(
            LinearLayout.LayoutParams.MATCH_PARENT,
            LinearLayout.LayoutParams.WRAP_CONTENT));
    titleView.setPadding(0, 0, 0, Utilities.convertDpToPixel(context, 3));
    titleView.setTypeface(Typeface.DEFAULT_BOLD);
    Utilities.setOneLineAndEllipsisForTextView(titleView);
    String title = nativeAd.getAdTitle();
    titleView.setText(title);
    nativeAdTitle.addView(titleView);
    titlesWrapper.addView(nativeAdTitle);

    // 広告マークの設定
    TextView prTextView = new TextView(context);
    prTextView.setText("広告");
    prTextView.setTextColor(Color.rgb(218, 218, 218));
    prTextView.setTextSize(9);
    prTextView.setLayoutParams(new ViewGroup.LayoutParams(
            LinearLayout.LayoutParams.WRAP_CONTENT,
            LinearLayout.LayoutParams.WRAP_CONTENT));
    titlesWrapper.addView(prTextView);

    // 本文をセット
    TextView nativeAdBody = new TextView(context);
    nativeAdBody.setLayoutParams(new LinearLayout.LayoutParams(
            LinearLayout.LayoutParams.MATCH_PARENT,
            Utilities.convertDpToPixel(context, 24)));
    nativeAdBody.setTextSize(8);
    nativeAdBody.setTextColor(Color.rgb(218, 218, 218));
    nativeAdBody.setPadding(
            0,
            Utilities.convertDpToPixel(context, 6),
            0,
            Utilities.convertDpToPixel(context, 6));
    Utilities.setOneLineAndEllipsisForTextView(nativeAdBody);
    nativeAdFrame.addView(nativeAdBody);
    String description = nativeAd.getAdBody();
    nativeAdBody.setText(description);

    // 画像または動画のViewを設定
    FrameLayout nativeAdImage = new FrameLayout(context);
    nativeAdImage.setLayoutParams(new FrameLayout.LayoutParams(
            Utilities.convertDpToPixel(context, 300),
            Utilities.convertDpToPixel(context, 156)));
    nativeAdFrame.addView(nativeAdImage);
    MediaView mediaView = new MediaView(context);
    // 動画/静止画兼用のとき
    mediaView.setLayoutParams(new ViewGroup.LayoutParams(
            ViewGroup.LayoutParams.MATCH_PARENT,
            ViewGroup.LayoutParams.MATCH_PARENT));
    mediaView.setNativeAd(nativeAd);
    nativeAdImage.addView(mediaView, new LinearLayout.LayoutParams(
            ViewGroup.LayoutParams.MATCH_PARENT,
            Utilities.convertDpToPixel(context, 157)));

    // Bottomの設定
    LinearLayout bottomWrapper = new LinearLayout(context);
    bottomWrapper.setLayoutParams(new LinearLayout.LayoutParams(
            LinearLayout.LayoutParams.MATCH_PARENT,
            LinearLayout.LayoutParams.MATCH_PARENT));
    bottomWrapper.setOrientation(LinearLayout.HORIZONTAL);
    nativeAdFrame.addView(bottomWrapper);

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

    // ソーシャルコンテキストの設定
    TextView nativeSocialContext = new TextView(context);
    nativeSocialContext.setTextColor(Color.rgb(218, 218, 218));
    nativeSocialContext.setWidth(Utilities.convertDpToPixel(context, 130));
    nativeSocialContext.setTextSize(8);
    Utilities.setOneLineAndEllipsisForTextView(nativeSocialContext);
    //〇〇人が利用中ですorドメインが表示される
    nativeSocialContext.setText(
            nativeAd.getAdSocialContext() != null ? nativeAd.getAdSocialContext() : "");
    bottomLeftWrapper.addView(nativeSocialContext);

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
    // setBackgroundDrawableはDeprecatedですが、古いバージョンの端末サポートのため使用しています
    nativeAdButton.setBackgroundDrawable(borders);
    Utilities.setOneLineAndEllipsisForTextView(nativeAdButton);
    nativeAdButton.setText(nativeAd.getAdCallToAction());
    nativeAdButtonArea.addView(nativeAdButton);
    bottomRightWrapper.addView(nativeAdButtonArea);

    // AdChoiceの設定
    LinearLayout adChoiceContainer = new LinearLayout(context);
    adChoiceContainer.setGravity(Gravity.RIGHT | Gravity.TOP);
    nativeAdImage.addView(adChoiceContainer, new ViewGroup.LayoutParams(
            LinearLayout.LayoutParams.MATCH_PARENT,
            LinearLayout.LayoutParams.MATCH_PARENT));
    AdChoicesView adChoicesView = new AdChoicesView(context, nativeAd, true);
    adChoiceContainer.addView(adChoicesView);
    nativeAd.registerViewForInteraction(nativeAdImage);

    return layout;
}
```

Utilities.java
```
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

### 無効なプロパティ

-  adScale

### 無効なListener

- onOpenUrl

### テスト広告の表示

下記の手順により実機でテスト広告を表示することが可能です。

- FANが配信設定された枠IDをセットして広告のリクエストを行う。
- ログにテスト広告表示のための指示が出力される。（XXXXXXXXXXXXXXXXXXXに入る文字列は環境によってユニークです）

```
11-30 00:00:00.000: D/AdSettings(1759): Test mode device hash: XXXXXXXXXXXXXXXXXXX
11-30 00:00:00.000: D/AdSettings(1759): When testing your app with Facebook's ad units you must specify the device hashed ID to ensure the delivery of test ads, add the following code before loading an ad: AdSettings.addTestDevice("XXXXXXXXXXXXXXXXXXX");
```

- 指示のAdSettings.addTestDevice("XXXXXXXXXXXXXXXXXXX");の箇所をコード上にペーストする。
- アプリのリリース時はペーストしたコードを削除してください。

### テスト用ID

- 28612

テスト広告の表示に使用するAdGenrationの広告枠IDです。  
このIDをセットしたままアプリをリリースしないようご注意ください。

### 参考

- FBNativeAdクラスリファレンス
 	- [https://developers.facebook.com/docs/reference/android/current/class/NativeAd/](https://developers.facebook.com/docs/reference/android/current/class/NativeAd/)
- FacebookAudienceNetwork 実装ガイドライン
	- [https://developers.facebook.com/docs/audience-network/guidelines/native-ads?locale=ja_JP](https://developers.facebook.com/docs/audience-network/guidelines/native-ads?locale=ja_JP)
- FacebookAudiecneNetwork NativeAd実装サンプル
	- 公式ページからSDKをダウンロードし、AudienceNetwork/samples/NativeAdSampleを参照してください
	- [https://developers.facebook.com/docs/android/downloads](https://developers.facebook.com/docs/android/downloads)
