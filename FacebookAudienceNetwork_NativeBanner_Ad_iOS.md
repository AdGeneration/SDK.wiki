# Facebook Audience Network ネイティブ広告 SDK連携 iOS

## はじめに

Facebook Audience NetworkのSDKと連携し、Facebook Audience Networkで配信されている広告を表示することができます。
開発環境にXcodeを使用することを前提とします。  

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

```objc
@interface NativeAdsObjCViewController () <ADGManagerViewControllerDelegate>

@property (weak, nonatomic) IBOutlet UIView *adView;
@property (nonatomic) ADGManagerViewController *adg;

@end

@implementation NativeAdsObjCViewController

- (void)viewDidLoad {
    [super viewDidLoad];

    /*
     locationID:  管理画面から払い出された広告枠ID
     adType:      枠サイズ kADG_AdType_Free:自由設定
     rootViewController: 広告を配置するViewController
     */
    self.adg = [[ADGManagerViewController alloc] initWithLocationID:@"28613"
                                                             adType:kADG_AdType_Free
                                                 rootViewController:self];
    
    self.adg.delegate = self;
    
    // ネイティブ広告パーツ取得を有効
    self.adg.usePartsResponse = YES;

}
```

ネイティブ広告オブジェクトが取得できた場合、delegateメソッドの以下が呼び出されます。

```objective-c
- (void)ADGManagerViewControllerReceiveAd:(ADGManagerViewController *)adgManagerViewController
                        mediationNativeAd:(id)mediationNativeAd
```

`mediationNativeAd`からFacebook Audience Networkネイティブ広告オブジェクトが取得できます。  
ネイティブ広告オブジェクトは`FBNativeAd`クラスです。  
参照するために、該当クラスにimportを追加してください。

ネイティブ広告オブジェクト取得後、お客様側でレイアウトを構築していただき、
AD Generation SDKに対して構築したネイティブ広告のViewを登録するために `[ADGManagerViewController getNativeMediationView:]` を実行してください。

その後、画面へのaddなど表示処理を適宜おこなってください。

### 実装例

```objc
- (void)ADGManagerViewControllerReceiveAd:(ADGManagerViewController *)adgManagerViewController
                        mediationNativeAd:(id)mediationNativeAd {
    NSLog(@"Received an ad.");

    UIView *nativeAdView;
    if ([mediationNativeAd isKindOfClass: [ADGNativeAd class]]) {
        ADGNativeAdView *adgNativeAdView = [ADGNativeAdView view];
        [adgNativeAdView apply:(ADGNativeAd *)mediationNativeAd];
        nativeAdView = adgNativeAdView;
    } else if ([mediationNativeAd isKindOfClass: [FBNativeAd class]]) {
        FBNativeAdCustomView *fbNativeAdView = [FBNativeAdCustomView view];
        [fbNativeAdView apply:(FBNativeAd *)mediationNativeAd
               viewController:self];
        nativeAdView = fbNativeAdView;
    }

    if (nativeAdView) {
        // AD Generation SDKにViewをセットして登録する
        nativeAdView = [self.adg getNativeMediationView:nativeAdView];
        // ローテーション時に自動的にViewを削除します
        [adgManagerViewController setAutomaticallyRemoveOnReload:nativeAdView];

        [self.adView addSubview:nativeAdView];
    }
}
```

ネイティブ広告デザイン例
- 作成される広告イメージ  
  <img src="./img/sdk_ios_img007.png" width="320px" style="border: 1px solid #dddddd"></img>
- アプリに応じてカスタマイズください（画像ロード処理の非同期化など）。  
- XIBはサンプルを参考にしてください。
  https://github.com/AdGeneration/ADG-iOS-SDK/tree/master/Samples

<details>
<summary>Facebook Audience Network SDK version 4.28以前</summary>

```objc
#import "FBNativeAdCustomView.h"
#import <FBAudienceNetwork/FBNativeAd.h>

@interface FBNativeAdCustomView()

@property (weak, nonatomic) IBOutlet UIImageView *iconImageView;
@property (weak, nonatomic) IBOutlet UILabel *titleLabel;
@property (weak, nonatomic) IBOutlet UIView *mediaViewContainer;
@property (weak, nonatomic) IBOutlet UILabel *bodyLabel;
@property (weak, nonatomic) IBOutlet UILabel *adLabel;
@property (weak, nonatomic) IBOutlet UILabel *socialLabel;
@property (weak, nonatomic) IBOutlet UILabel *ctaLabel;

@end

@implementation FBNativeAdCustomView

+ (instancetype)view {
    NSString *className = NSStringFromClass([self class]);
    return [[[NSBundle mainBundle] loadNibNamed:className
                                          owner:nil
                                        options:0] firstObject];
}

- (void)awakeFromNib {
    [super awakeFromNib];
    self.layer.borderWidth = 1.0f;
    self.layer.borderColor = UIColor.lightGrayColor.CGColor;

    self.iconImageView.contentMode = UIViewContentModeScaleAspectFit;
    self.iconImageView.clipsToBounds = YES;

    self.mediaViewContainer.clipsToBounds = YES;

    self.ctaLabel.layer.cornerRadius = 5.0f;
}

- (void)apply:(FBNativeAd *)nativeAd viewController:(UIViewController *)viewController {
    if (!nativeAd) {
        return;
    }

    // アイコン
    if (nativeAd.icon) {
        NSData *data = [NSData dataWithContentsOfURL:nativeAd.icon.url];
        self.iconImageView.image = [UIImage imageWithData:data];
    }

    // タイトル
    self.titleLabel.text = nativeAd.title;

    // FBMediaView
    FBMediaView *mediaView = [[FBMediaView alloc] initWithFrame:CGRectMake(0, 0, self.mediaViewContainer.frame.size.width, self.mediaViewContainer.frame.size.height)];
    mediaView.nativeAd = nativeAd;
    [self.mediaViewContainer addSubview:mediaView];

    // AdChoices（AudienceNetworkの広告オプトアウトへの導線です）
    FBAdChoicesView *adChoices = [[FBAdChoicesView alloc] initWithNativeAd:nativeAd expandable:YES];
    adChoices.backgroundShown = NO;
    [self.mediaViewContainer addSubview:adChoices];
    [adChoices updateFrameFromSuperview:UIRectCornerTopRight];

    // 本文
    self.bodyLabel.text = nativeAd.body;

    // socialContext
    self.socialLabel.text = nativeAd.socialContext;

    // CTA
    self.ctaLabel.text = nativeAd.callToAction;

    // クリック領域
    NSArray *clickableViews = @[self.titleLabel, self.mediaViewContainer, self.socialLabel, self.ctaLabel];
    [nativeAd registerViewForInteraction:self
                      withViewController:viewController
                      withClickableViews:clickableViews];
}

@end
```
</details>

<details open>
 <summary>Facebook Audience Network SDK version 4.99以降</summary>

```objc
#import "FBNativeAdCustomView.h"
#import <FBAudienceNetwork/FBNativeAd.h>

@interface FBNativeAdCustomView()

@property (weak, nonatomic) IBOutlet FBAdIconView *iconImageView;
@property (weak, nonatomic) IBOutlet UILabel *titleLabel;
@property (weak, nonatomic) IBOutlet UIView *mediaViewContainer;
@property (weak, nonatomic) IBOutlet UILabel *bodyLabel;
@property (weak, nonatomic) IBOutlet UILabel *adLabel;
@property (weak, nonatomic) IBOutlet UILabel *socialLabel;
@property (weak, nonatomic) IBOutlet UILabel *ctaLabel;

@end

@implementation FBNativeAdCustomView

+ (instancetype)view {
    NSString *className = NSStringFromClass([self class]);
    return [[[NSBundle mainBundle] loadNibNamed:className
                                          owner:nil
                                        options:0] firstObject];
}

- (void)awakeFromNib {
    [super awakeFromNib];
    self.layer.borderWidth = 1.0f;
    self.layer.borderColor = UIColor.lightGrayColor.CGColor;
    
    self.iconImageView.contentMode = UIViewContentModeScaleAspectFit;
    self.iconImageView.clipsToBounds = YES;
    
    self.mediaViewContainer.clipsToBounds = YES;
    
    self.ctaLabel.layer.cornerRadius = 5.0f;
}

- (void)apply:(FBNativeAd *)nativeAd viewController:(UIViewController *)viewController {
    if (!nativeAd) {
        return;
    }
    
    // タイトル
    self.titleLabel.text = nativeAd.headline;
    
    // FBMediaView
    FBMediaView *mediaView = [[FBMediaView alloc] initWithFrame:CGRectMake(0, 0, self.mediaViewContainer.frame.size.width, self.mediaViewContainer.frame.size.height)];
    [self.mediaViewContainer addSubview:mediaView];

    // AdChoices（AudienceNetworkの広告オプトアウトへの導線です）
    FBAdChoicesView *adChoices = [[FBAdChoicesView alloc] initWithNativeAd:nativeAd expandable:YES];
    adChoices.backgroundShown = NO;
    [self.mediaViewContainer addSubview:adChoices];
    [adChoices updateFrameFromSuperview:UIRectCornerTopRight];
    
    // 本文
    self.bodyLabel.text = nativeAd.bodyText;
    
    // socialContext
    self.socialLabel.text = nativeAd.socialContext;
    
    // CTA
    self.ctaLabel.text = nativeAd.callToAction;
    
    // クリック領域
    NSArray *clickableViews = @[self.titleLabel, self.mediaViewContainer, self.socialLabel, self.ctaLabel];
    [nativeAd registerViewForInteraction:self
                               mediaView:mediaView
                                iconView:self.iconImageView
                          viewController:viewController
                          clickableViews:clickableViews];
}
@end
```

</details>

### 実装時の注意事項

> v2.8.0から `ADGManagerViewController#delegateViewManagement:`は非推奨となりました。
> 代わりに `ADGManagerViewController#setAutomaticallyRemoveOnReload` を使用してください。

- ADGManagerViewControllerクラスは1つの広告枠に対して1つのインスタンスを生成してください。

- 既に導入されているお客様で、`[adgManagerViewController addMediationNativeAdView:nativeAdView]`を呼んでる場合は、ルートのViewControllerのaddChildViewControllerで、ADGManagerViewControllerのインスタンスを渡すようにしてください。  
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

| サイズ | テストID | 配信広告1 | 配信広告2 |
|:------|:------:|:------:|------:|
| 300×250 ネイティブ広告 | 28613 | FAN |  テスト広告 |
| ネイティブ | 32792 | FAN | テスト広告 |

#### テスト広告の表示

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

- [FBNativeAdクラスリファレンス](https://developers.facebook.com/docs/audience-network/reference/ios/classes/fbnativead.html?version=v5.0.1)
- [FacebookAudienceNetwork 実装ガイドライン](https://developers.facebook.com/docs/audience-network/guidelines/native-ads#native)
- [FacebookAudiecneNetwork NativeAd実装サンプル](https://developers.facebook.com/docs/audience-network/ios-native)
- [オーディエンスネットワークのよくある質問](https://developers.facebook.com/docs/audience-network/faq)
