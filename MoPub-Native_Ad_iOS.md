# MoPub ネイティブ広告 SDK連携 iOS

## はじめに

MoPubのSDKと連携し、MoPubで配信されている広告を表示することができます。
開発環境にXcodeを使用することを前提とします。

### 対応バージョン

iOS 10.0以降

### 導入の流れ

1. プロジェクトにSDKを追加します
2. SDK連携時の共通作業を行います
3. 例を参考に広告表示の実装を行います

## 1. プロジェクトにSDKを追加する

#### Ad Generation SDKの追加

[Getting Started / バナー広告](./Banner_Ad_iOS)をご確認ください。

#### MoPub Adapterの追加
[MoPub Adapter ダウンロード](https://s3-ap-northeast-1.amazonaws.com/ad-generation-adg/files/sdk/ADGMoPubAdapter.zip)  

ダウンロード後プロジェクトに追加してください。

#### MoPub iOS SDKの追加

##### CocoaPodsを使用する

```
pod 'mopub-ios-sdk', '~> 5.13.1'
```

##### 手動でインストールする

[MoPub iOS SDK ダウンロード (5.13.1) ](https://github.com/mopub/mopub-ios-sdk/releases/download/5.13.1/mopub-base-5.13.1.zip)

MoPub iOS SDKをダウンロードして解凍し作成された`MoPubSDK`フォルダーをXcode アプリケーショングループにドラッグドロップしてください。

※ "Copy items into destination group's folder"にオプションにチェックが入っているか確認してください。

以下のframeworkをプロジェクトに追加してください。

- AdSupport.framework( * )
- CoreGraphics.framework
- CoreLocation.framework( * )
- CoreTelephony.framework( * )
- SystemConfiguration.framework( * )
- MediaPlayer.framework( * )
- QuartzCore.framework( * )
- EventKit.framework
- EventKitUI.framework
- StoreKit.framework

( * ) Ad Generationでも参照しています。AdSupportはOptionalで指定してください。

> `Include of non-modular header inside framework module ...'`  
> というエラーが発生する場合は、  
> `Build Settings > Apple LLVM x.x - Language - Modules > Allow Non-moduler Inclueds In Framework Modules` を`YES`に設定してください。

## 2. SDK連携時の共通作業を行う

こちらをご参照ください。
[アドネットワークのSDKと連携する際の注意事項及び共通手順](./SDK_Mediation_Notes)

## 3. 広告表示の実装を行う

`ADGManagerViewController#loadRequest` で広告リクエストを行います。
MoPubのネイティブ広告ではリクエスト前に広告のレイアウトを設定するため以下を実装してください。

```objc
- (void)ADGManagerViewControllerReadyMediation:(ADGManagerViewController *)adgManagerViewController
                                     mediation:(id)mediation {
    if ([mediation isKindOfClass:[MoPubNativeMediation class]]) {
        MoPubNativeMediation *moPubNativeMediation = (MoPubNativeMediation*)mediation;
        MPStaticNativeAdRendererSettings *settings = [[MPStaticNativeAdRendererSettings alloc] init];
        // 広告レイアウトを指定する
        settings.renderingViewClass = [MPStaticNativeAdView class];

        MPNativeAdRendererConfiguration *config =
          (MPNativeAdRendererConfiguration *)[MPStaticNativeAdRenderer rendererConfigurationWithRendererSettings:settings];
        moPubNativeMediation.config = config;
        [moPubNativeMediation startRequestProcess];
    }
}
```

MoPubのネイティブ広告では広告のタップを有効にするにはMPNativeAdDelegateを継承し以下を実装してください。

```objc
- (UIViewController *)viewControllerForPresentingModalView {
    return self;
}
```

ネイティブ広告オブジェクトが取得できた場合、delegateメソッドの以下が呼び出されます。

```objc
- (void)ADGManagerViewControllerReceiveAd:(ADGManagerViewController *)adgManagerViewController
                        mediationNativeAd:(id)mediationNativeAd
```
mediationNativeAdからMoPubネイティブ広告オブジェクトが取得できます。
ネイティブ広告オブジェクトはMPNativeAdクラスです。
参照するために、該当クラスにimportを追加してください。

ネイティブ広告オブジェクト取得後、お客様側でレイアウトを構築していただき、
AD Generation SDKに対して構築したネイティブ広告のViewを登録するために `[ADGManagerViewController getNativeMediationView:]` を実行してください。

その後、画面へのaddなど表示処理を適宜おこなってください。

### 実装例

```objc
- (void)ADGManagerViewControllerReceiveAd:(ADGManagerViewController *)adgManagerViewController
                        mediationNativeAd:(id)mediationNativeAd {
    UIView *nativeAdView;
    if ([mediationNativeAd isKindOfClass: [MPNativeAd class]]) {
        MPNativeAd *mpNativeAd = (MPNativeAd *)mediationNativeAd;
        self.mpNativeAd = mpNativeAd;
        self.mpNativeAd.delegate = self;
        nativeAdView = [self.mpNativeAd retrieveAdViewWithError:nil];
        nativeAdView.frame = CGRectMake(0, 0, 320, 320);
    }
    if (nativeAdView) {
        // AD Generation SDKにViewをセットして登録する
        nativeAdView = [self.adg getNativeMediationView:nativeAdView];
        [self.view addSubview:nativeAdView];
        // ローテーション時に自動的にViewを削除します
        [adgManagerViewController setAutomaticallyRemoveOnReload:nativeAdView];
    }
}
```
ネイティブ広告デザイン例

- アプリに応じてカスタマイズください（画像ロード処理の非同期化など）。
- MPNativeAdRenderingを継承したクラスを作成してください。

```objc
#import <UIKit/UIKit.h>
#import "MPNativeAdRendering.h"

@interface MPStaticNativeAdView : UIView <MPNativeAdRendering>

@property (strong, nonatomic) UILabel *titleLabel;
@property (strong, nonatomic) UILabel *mainTextLabel;
@property (strong, nonatomic) UIImageView *iconImageView;
@property (strong, nonatomic) UIImageView *mainImageView;
@property (strong, nonatomic) UIImageView *privacyInformationIconImageView;
@property (strong, nonatomic) UILabel *ctaLabel;

@end
```

```objc
#import "MPStaticNativeAdView.h"
#import "MPNativeAdRenderingImageLoader.h"

@implementation MPStaticNativeAdView

- (id)initWithFrame:(CGRect)frame {
    self = [super initWithFrame:frame];
    if (self) {
        // タイトル
        self.titleLabel = [[UILabel alloc] init];
        [self.titleLabel setFont:[UIFont boldSystemFontOfSize:17.0f]];
        [self.titleLabel setText:@"Title"];
        [self addSubview:self.titleLabel];
        // メインテキスト
        self.mainTextLabel = [[UILabel alloc] init];
        [self.mainTextLabel setFont:[UIFont systemFontOfSize:14.0f]];
        [self.mainTextLabel setText:@"Text"];
        [self.mainTextLabel setNumberOfLines:2];
        [self addSubview:self.mainTextLabel];
        // アイコン
        self.iconImageView = [[UIImageView alloc] init];
        [self addSubview:self.iconImageView];
        // メインイメージ
        self.mainImageView = [[UIImageView alloc] init];
        [self.mainImageView setClipsToBounds:YES];
        [self.mainImageView setContentMode:UIViewContentModeScaleAspectFill];
        [self addSubview:self.mainImageView];
        // CTA
        self.ctaLabel = [[UILabel alloc] init];
        [self.ctaLabel setFont:[UIFont systemFontOfSize:14.0f]];
        [self.ctaLabel setText:@"CTA Text"];
        [self.ctaLabel setTextColor:[UIColor greenColor]];
        [self.ctaLabel setTextAlignment:NSTextAlignmentRight];
        [self addSubview:self.ctaLabel];
        // インフォメーションアイコン
        self.privacyInformationIconImageView = [[UIImageView alloc] init];
        [self addSubview:self.privacyInformationIconImageView];
        // 背景色
        self.backgroundColor = [UIColor colorWithWhite:0.21 alpha:1.0f];
        // タイトル文字色
        self.titleLabel.textColor = [UIColor colorWithWhite:0.86 alpha:1.0f];
        // メインテキスト文字色
        self.mainTextLabel.textColor = [UIColor colorWithWhite:0.86 alpha:1.0f];

        self.clipsToBounds = YES;
    }
    return self;
}

- (void)layoutSubviews {
    CGFloat width = self.bounds.size.width;
    self.titleLabel.frame = CGRectMake(75, 10, 212, 60);
    self.iconImageView.frame = CGRectMake(10, 10, 60, 60);
    self.privacyInformationIconImageView.frame = CGRectMake(width - 30, 10, 20, 20);
    self.ctaLabel.frame = CGRectMake(width - 100, 270, 90, 48);
    self.mainTextLabel.frame = CGRectMake(width / 2 - 150, 68, 300, 50);
    self.mainImageView.frame = CGRectMake(width / 2 - 150, 119, 300, 156);
}

#pragma mark - <MPNativeAdRendering>

- (UILabel *)nativeMainTextLabel {
    return self.mainTextLabel;
}

- (UILabel *)nativeTitleTextLabel {
    return self.titleLabel;
}

- (UILabel *)nativeCallToActionTextLabel {
    return self.ctaLabel;
}

- (UIImageView *)nativeIconImageView {
    return self.iconImageView;
}

- (UIImageView *)nativeMainImageView {
    return self.mainImageView;
}

- (UIImageView *)nativePrivacyInformationIconImageView {
    return self.privacyInformationIconImageView;
}

@end
```

### 制限事項

以下のプロパティ及びメソッドは利用できません。

##### ADGManagerViewController

- adScale
- preventAccidentClick

##### ADGManagerViewControllerDelegate

- ADGManagerViewControllerReceiveFiller:

### 広告サイズについて

バナーとの併用する場合などを踏まえ、配置するViewの大きさを指定してください。

```objc
@"adtype" : @(kADG_AdType_Free),
@"w" : @(300),
@"h" :@(250)
```

## テスト用ID

テスト広告の表示に使用するAd Genrationの広告枠IDです。   
このIDをセットしたままアプリをリリースしないようご注意ください。   

| サイズ | テストID | 配信広告1 | 配信広告2 |
|:------|:------:|:-------:|------:|
| ネイティブ | 66923 | MoPub | テスト広告 |
