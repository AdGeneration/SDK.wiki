# Facebook Audience Network ネイティブ広告 SDK連携 iOS

## はじめに

Facebook Audience NetworkのSDKと連携し、Facebook Audience Networkで配信されている広告を表示することができます。
開発環境にXcodeを使用することを前提とします。  

> 既にAudience Networkを導入済みのお客様は、**2017年11月1日までに**、以下の対応が行われていることを確認してください。  
> **- Audience Network SDKを、v4.23以上にアップデートしてください。**  
> **- 広告をキャッシュする場合は、60分以内としてください。**  
> 上記対応が行われていないアプリについてはAudience Networkの広告配信が停止されます。  
> ([Audience Networkのパブリッシャーと開発者の皆様へ。必要な変更について](https://www.facebook.com/audiencenetwork/news-and-insights/required-changes-for-audience-network-publishers))  

### 対応バージョン

iOS 8.0以降

### 導入の流れ

1. SDKをダウンロードします  
↓  
2. プロジェクトにSDKを追加します  
↓  
3. Ad Generation SDK及びFacebook Audience Network SDKが参照しているframeworkを追加します  
↓  
4. SDK連携時の共通作業を行います  
↓  
5. 例を参考に広告表示の実装を行います

## 1. SDKをダウンロードする ~ 3. 参照しているframeworkを追加する

[Facebook Audience Network バナー広告/インタースティシャル広告 SDK連携 iOS](./FacebookAudienceNetwork_Banner_Interstitial_Ad_iOS) をご参照ください。

## 4. SDK連携時の共通作業を行う

こちらをご参照ください。  
[アドネットワークのSDKと連携する際の注意事項及び共通手順](./SDK_Mediation_Notes)

## 5. 広告表示の実装を行う

`loadRequest`を行う前に、ネイティブ広告オブジェクトをdelegateメソッドで取得するための`setUsePartsResponse`の設定を行います。  

##### ViewController .hファイル
```objective-c
@interface ViewController : UIViewController <ADGManagerViewControllerDelegate>

@property (nonatomic, retain) ADGManagerViewController *adg;

@end
```

##### ViewController .mファイル
```objective-c
#import <ADG/ADGManagerViewController.h>
//省略

@interface ViewController ()
@end

@implementation ViewController
//省略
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
        self.adg = [[ADGManagerViewController alloc] initWithAdParams:adgparam adView:_adView]; // バナー広告と併用する場合は、adViewに配置するviewを指定してください
        _adg.delegate = self;
        _adg.rootViewController = self;
        [_adg setFillerRetry:NO];
        [_adg setUsePartsResponse:YES]; // ネイティブ広告オブジェクトを取得する
        [_adg loadRequest];
    } else {
        [_adg resumeRefresh];
    }
}

//省略

- (void) dealloc {
    // 画面のdealloc等、広告の表示が終わるタイミングでインスタンス破棄を行ってください。
    _adg.delegate = nil;
    _adg.rootViewController = nil;
    _adg = nil;
    _nativeAd = nil;
}

- (void) viewDidDisappear:(BOOL)animated{
    [super viewDidDisappear:animated];

    // ローテーション停止
    if(_adg) {
        [_adg pauseRefresh];
    }
}

@end
```

ネイティブ広告オブジェクトが取得できた場合、delegateメソッドの以下が呼び出されます。

```objective-c
- (void)ADGManagerViewControllerReceiveAd:(ADGManagerViewController *)adgManagerViewController
                        mediationNativeAd:(id)mediationNativeAd
```

`mediationNativeAd`からFacebook Audience Networkネイティブ広告オブジェクトが取得できます。  
ネイティブ広告オブジェクトは`FBNativeAd`クラスです。  
参照するために、該当クラスにimportを追加してください。

下記はイメージのような広告を配置するための実装例です。  
アプリに応じてカスタマイズください（画像ロード処理の非同期化など）。  

作成される広告イメージ  
<img src="./img/sdk_ios_img007.png" width="300px" style="border: 1px solid #dddddd"></img>

##### ViewController .hファイル

```objective-c
@interface ViewController : UIViewController <ADGManagerViewControllerDelegate>

@property (nonatomic, retain) ADGManagerViewController *adg;
@property (retain, nonatomic) FBNativeAd *nativeAd; // 追加

@end
```

##### ViewController .mファイル

```objective-c
#import <FBAudienceNetwork/FBNativeAd.h>
#import <FBAudienceNetwork/FBAdChoicesView.h>
#import <FBAudienceNetwork/FBMediaView.h>

//省略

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

- (UIView*) createFBNativeAdView:(UIViewController *)viewController adgManagerViewController:(ADGManagerViewController *)adgManagerViewController nativeAd:(FBNativeAd *)nativeAd {

    // アイコン
    NSData *iconImageData = [NSData dataWithContentsOfURL:nativeAd.icon.url];
    UIImageView *iconImageView = [[UIImageView alloc] initWithFrame:CGRectMake(4, 2, 30 ,30)];
    iconImageView.image = [UIImage imageWithData:iconImageData];

    // タイトル
    UILabel *titleLbl = [[UILabel alloc] initWithFrame:CGRectMake(38, 2, 258, 30)];
    titleLbl.numberOfLines = 1;
    titleLbl.textColor = [UIColor blackColor];
    [titleLbl setBaselineAdjustment:UIBaselineAdjustmentAlignCenters];
    titleLbl.font = [titleLbl.font fontWithSize:16];
    titleLbl.text = nativeAd.title;

    // メインイメージ
    // 動画/静止画兼用のときはFBMediaViewを使用する
    // FBMediaViewはAudienceNetworkのSDKが提供している動画/静止画の出し分けを行うクラスとなります。
    FBMediaView *mainImageView = [[FBMediaView alloc] initWithFrame:CGRectMake(0, 34 , 300 , 157)];
    [mainImageView setClipsToBounds:YES];
    [mainImageView setNativeAd:nativeAd];

    /*
     静止画のみのコード例
     静止画のみのときはnativeAd.coverImage.urlを元にUIImageを生成する
     NSData *coverImageData = [NSData dataWithContentsOfURL:nativeAd.coverImage.url];
     UIImage *coverImage = [UIImage imageWithData:coverImageData];
     UIImageView *mainImageView = [[UIImageView alloc] init];
     mainImageView.frame = CGRectMake(0, 0 , 300 , 156);
     mainImageView.image = coverImage;
     */

    // AdChoices（AudienceNetworkの広告オプトアウトへの導線です）
    FBAdChoicesView *adChoices = [[FBAdChoicesView alloc] initWithNativeAd:nativeAd expandable:YES];
    [adChoices setBackgroundShown:NO];
    [mainImageView addSubview:adChoices];

    // 本文
    UILabel *descriptionLbl = [[UILabel alloc] initWithFrame:CGRectMake(4, 192, 296, 30)];
    descriptionLbl.numberOfLines = 2;
    descriptionLbl.font = [descriptionLbl.font fontWithSize:11];
    descriptionLbl.text = nativeAd.body;
    descriptionLbl.textColor = [UIColor blackColor];

    // 広告マーク
    UILabel *adTextLabel = [[UILabel alloc] initWithFrame:CGRectMake(4, 225, 28, 20)];
    adTextLabel.textColor = [UIColor whiteColor];
    adTextLabel.backgroundColor = [UIColor orangeColor];
    adTextLabel.font = [adTextLabel.font fontWithSize:11];
    [adTextLabel setTextAlignment:NSTextAlignmentCenter];
    adTextLabel.text = @"AD";

    // socialContext
    UILabel *socialLbl = [[UILabel alloc] initWithFrame:CGRectMake(38, 226, 100, 20)];
    socialLbl.numberOfLines = 1;
    socialLbl.font = [socialLbl.font fontWithSize:10];
    socialLbl.textColor = [UIColor colorWithRed:0.7 green:0.7 blue:0.7 alpha:1.0];
    socialLbl.textColor = [UIColor blackColor];
    socialLbl.text = nativeAd.socialContext;

    // CTA
    UIButton *actionBtn = [[UIButton alloc] initWithFrame:CGRectMake(150 , 223 , 144 , 25)];
    UIColor *ctaMainColor = [UIColor colorWithRed:0.20 green:0.80 blue:0.40 alpha:1.0];
    [actionBtn setTitle:nativeAd.callToAction forState:UIControlStateNormal];
    [actionBtn setTitleColor:[UIColor whiteColor] forState:UIControlStateNormal];
    [actionBtn.titleLabel setFont: [UIFont boldSystemFontOfSize:10]];
    actionBtn.titleLabel.numberOfLines = 1;
    actionBtn.titleLabel.lineBreakMode = NSLineBreakByTruncatingTail;
    actionBtn.backgroundColor = ctaMainColor;
    actionBtn.layer.borderWidth = 1.0f;
    actionBtn.layer.borderColor = [ctaMainColor CGColor];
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
    NSArray *clickableViews = @[mainImageView, titleLbl , actionBtn , socialLbl];
    [nativeAd registerViewForInteraction:nativeAdView withViewController:viewController withClickableViews:clickableViews];

    return nativeAdView;
}

```

### 実装時の注意事項

- ADGManagerViewControllerクラスは1つの広告枠に対して1つのインスタンスを生成してください。

- `[adgManagerViewController addMediationNativeAdView:nativeAdView]`を呼んでいる場合は、代わりに`[adgManagerViewController delegateViewManagement:nativeAdView]`を呼ぶようにしてください。  

  既に導入されているお客様で、`[adgManagerViewController addMediationNativeAdView:nativeAdView]`を呼んでる場合は、ルートのViewControllerのaddChildViewControllerで、ADGManagerViewControllerのインスタンスを渡すようにしてください。  
  `[self addChildViewController: _adg]`  
この指定がない場合、広告クリック時に正しく動作しない場合があります。  

### 制限事項

以下のプロパティ及びメソッドは利用できません。

##### ADGManagerViewController

- adScale
- preventAccidentClick

##### ADGManagerViewControllerDelegate

- ADGManagerViewControllerReceiveFiller:

### 広告サイズについて

バナーとの併用する場合などを踏まえ、配置するViewの大きさを指定してください。
```objective-c
@"adtype" : @(kADG_AdType_Free),
@"w" : @(300),
@"h" :@(250)
```

## 配信条件について

Facebook Audience Networkの広告が配信されるためには以下の様な条件が揃っている必要があります。
 1. Facebookアプリが端末にインストールしてあり、ログインしている
 2. 端末で広告ターゲティングがオプトアウトされていない  
   > オプトアウト設定  
   >「設定」>「プライバシー」>「広告」で「追跡型広告を制限」をオフ

## テストについて

#### テスト用ID

テスト広告の表示に使用するAd Generationの広告枠IDです。   
このIDをセットしたままアプリをリリースしないようご注意ください。   

|ID|説明|
|----|----|
|32781|FacebookAudienceNetworkが設定されています|
|28613|FacebookAudienceNetwork / Zucks(バナー)が設定されています|
|32792|FacebookAudienceNetwork / GunosyAds / Zucks(バナー)が設定されています|

#### テスト広告の表示
##### テスター登録(2017年3月~)
現在Facebookテスト広告を表示するにはテスター登録が必須となりました。  
お手数ではございますが、テスト開始時にはサポートまでご連絡ください。

下記の手順により実機でテスト広告を表示することが可能です。

1. 以下のコードを追加する。

  ```objective-c
  [FBAdSettings setLogLevel:FBAdLogLevelNotification];
  ```

2. Facebook Audience Networkが配信設定された枠IDをセットして広告のリクエストを行う。
3. ログにテスト広告表示のための指示が出力される。（XXXXXXXXXXXXXXXXXXXに入る文字列は環境によってユニークです）

  ```
  2015-11-30 00:00:00.000 SampleApp[99999:9999999]
   [FBAudienceNetworkLog/FBAdSettings:95]
   When testing your app with Facebook's ad units
   you must specify the device hashed ID to ensure the delivery of test ads,
   add the following code before loading an ad:
   [FBAdSettings addTestDevice:@"XXXXXXXXXXXXXXXXXXX"]
  ```

4. 指示の`[FBAdSettings addTestDevice:@"XXXXXXXXXXXXXXXXXXX"]`の箇所をコード上にペーストする。(アプリのリリース時はペーストしたコードを削除してください)

シミュレータの場合は本番広告は表示されません。  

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

## 参考

- [FBNativeAdクラスリファレンス](https://developers.facebook.com/docs/reference/ios/current/class/FBNativeAd/)
- [FacebookAudienceNetwork 実装ガイドライン](https://developers.facebook.com/docs/audience-network/guidelines/native-ads?locale=ja_JP)
- [FacebookAudiecneNetwork NativeAd実装サンプル](https://developers.facebook.com/docs/ios/downloads)
- [オーディエンスネットワークのよくある質問](https://developers.facebook.com/docs/audience-network/faq?locale=ja_JP)
