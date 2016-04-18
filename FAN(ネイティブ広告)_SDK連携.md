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
@"w" : @(320),
@"h" :@(50)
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

#### AdGeneration枠生成

```
// 基本的にAdGenerationの通常広告と同様ですが、addChildViewControllerのみNativeAd固有です。
NSDictionary *adgparam = @{
                       @"locationid" : @"広告枠ID", // AdGeneration広告枠ID
                       @"adtype" : @(kADG_AdType_Free),
                       @"originx" : @(0),
                       @"originy" : @(20),
                       @"w":@(300),//横幅
                       @"h":@(250)//縦幅
                       };
_adg = [[ADGManagerViewController alloc] initWithAdParams:adgparam adView:self.view];
[_adg setBackGround:[UIColor whiteColor] opaque:YES];
_adg.delegate = self;
_adg.rootViewController = self;

// FANの広告はタップ時に親のViewControllerを基準として処理を行う。
// その処理を正常に動作させるため、addChildViewControllerによって画面を親のViewControllerに指定する。
[self addChildViewController:self.adg];

[_adg setFillerRetry:NO];
```

#### 破棄とローテーション停止、再開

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
- (void)viewDidAppear:(BOOL)animated{
    [super viewDidAppear:animated];
    
    // ローテーション再開
    if(_adg)
    {
        [_adg resumeRefresh];
    }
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
// native adのreceiveで呼ばれるDelegateです
- (void)ADGManagerViewControllerReceiveAd:(ADGManagerViewController *)adgManagerViewController
                        mediationNativeAd:(id)mediationNativeAd {
    // FBNativeAdクラスか確認
    if ([mediationNativeAd isKindOfClass:[FBNativeAd class]]) {
        if (self.nativeAd) {
            [self.nativeAd unregisterView];
        }
        
        FBNativeAd *nativeAd = (FBNativeAd *) mediationNativeAd;
        self.nativeAd = nativeAd;
        
        //アイコン
        NSData *iconImageData = [NSData dataWithContentsOfURL:nativeAd.icon.url];
        UIImage *iconImage = [UIImage imageWithData:iconImageData];
        UIImageView *iconImageView = [[UIImageView alloc] init];
        iconImageView.frame = CGRectMake(4, 4, 30 ,30);
        iconImageView.image = iconImage;
        
        //タイトル
        UILabel *titleLbl = [[UILabel alloc] initWithFrame:CGRectMake(38, 4, 180, 15)];
        [titleLbl setNumberOfLines:1];
        [titleLbl setFont:[titleLbl.font fontWithSize:15]];
        [titleLbl setText: nativeAd.title];
        
        //広告マーク
        UILabel *adTextLabel = [[UILabel alloc] initWithFrame:CGRectMake(38, 20, 28, 14)];
        adTextLabel.layer.cornerRadius =5;
        adTextLabel.clipsToBounds = true;
        adTextLabel.baselineAdjustment = UIBaselineAdjustmentAlignCenters;
        adTextLabel.textAlignment = NSTextAlignmentCenter;
        adTextLabel.textColor = [UIColor whiteColor];
        [adTextLabel setFont:[adTextLabel.font fontWithSize:10]];
        [adTextLabel setText:@"広告"];
        [adTextLabel setBackgroundColor:[UIColor colorWithRed:0.827 green:0.827 blue:0.827 alpha:1.0]];

        
        
        //カバーイメージ
        //動画/静止画兼用のときはFBMediaViewを使用する
        //FBMediaViewはFANのSDKが提供している動画/静止画の出し分けを行うクラスとなります。
        FBMediaView *coverImageView = [[FBMediaView alloc] initWithFrame:CGRectMake(4, 40 , 292 , 156)];
        [coverImageView setNativeAd:nativeAd];
        
        //静止画のみのコードイメージ
        //静止画のみのときはnativeAd.coverImage.urlを元にUIImageを生成する
        /*NSData *coverImageData = [NSData dataWithContentsOfURL:nativeAd.coverImage.url];
         UIImage *coverImage = [UIImage imageWithData:coverImageData];
         UIImageView *coverImageView = [[UIImageView alloc] init];
         coverImageView.frame = CGRectMake(0, 0 , 300 , 156);
         coverImageView.image = coverImage;*/
        
        //adBody
        UILabel *description = [[UILabel alloc] initWithFrame:CGRectMake(4, 198, 172, 40)];
        [description setNumberOfLines:2];
        [description setFont: [description.font fontWithSize:14]];
        [description setText:nativeAd.body];
        description.textColor = [UIColor lightGrayColor];
        
        //social
        UILabel *socialLbl = [[UILabel alloc] initWithFrame:CGRectMake(4, 232, 150, 20)];
        [socialLbl setNumberOfLines:1];
        UIFont *socialFont = socialLbl.font;
        socialFont = [socialFont fontWithSize:12];
        [socialLbl setFont:socialFont];
        [socialLbl setTextColor:[UIColor colorWithRed:0.7 green:0.7 blue:0.7 alpha:1.0]];
        [socialLbl setText:nativeAd.socialContext];
        
        //ボタン
        UIButton *actionBtn = [[UIButton alloc] initWithFrame:CGRectMake(178 , 216 , 114 , 25)];
        [actionBtn setTitle:nativeAd.callToAction forState:UIControlStateNormal];
        [actionBtn setTitleColor:[UIColor colorWithRed:0.12 green:0.56 blue:1.00 alpha:1.0] forState:UIControlStateNormal];
        [actionBtn setBackgroundColor:[UIColor whiteColor]];
        [actionBtn.titleLabel setFont: [UIFont boldSystemFontOfSize:14]];
        actionBtn.layer.borderWidth = 1.0f;
        actionBtn.layer.borderColor = [[UIColor colorWithRed:0.12 green:0.56 blue:1.00 alpha:1.0] CGColor];
        actionBtn.layer.cornerRadius = 5.0f;
        actionBtn.titleEdgeInsets = UIEdgeInsetsMake(1.0f, 1.0f, 1.0f, 1.0f);
        
        //AdChoices（FANの広告オプトアウトへの導線です）
        FBAdChoicesView *adChoices = [[FBAdChoicesView alloc] initWithNativeAd:nativeAd];
        [adChoices setBackgroundShown:YES];
        
        UIView *nativeAdView = [[UIView alloc] initWithFrame:CGRectMake(0,0,300,250)];
        [nativeAdView addSubview:iconImageView];
        [nativeAdView addSubview:coverImageView];
        [nativeAdView addSubview:titleLbl];
        [nativeAdView addSubview:adTextLabel];
        [nativeAdView addSubview:actionBtn];
        [nativeAdView addSubview:socialLbl];
        [nativeAdView addSubview:description];
        [nativeAdView addSubview:adChoices];
        [adChoices updateFrameFromSuperview:UIRectCornerTopRight];// AdChoices位置指定
        
        // クリック領域の指定。詳細はリファレンスのregisterViewForInteractionを参照。
        // https://developers.facebook.com/docs/reference/ios/current/class/FBNativeAd/
        NSArray *clickableViews = @[coverImageView, titleLbl , actionBtn , socialLbl];
        [nativeAd registerViewForInteraction:nativeAdView withViewController:self withClickableViews:clickableViews];
        
        // ViewのADGManagerViewControllerクラスインスタンスへのセット（ローテーション時等の破棄制御並びに表示のため）
        [adgManagerViewController addMediationNativeAdView:nativeAdView];
    }
}
```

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
-keepclasseswithmembers class com.facebook.ads.** { *; }
```

### 実装方法

#### レイアウト設定例

##### .xml

動画を表示せず静止画のみを表示する場合はcom.facebook.ads.MediaViewではなくImageViewを指定してください。

```
<?xml version="1.0" encoding="utf-8"?>
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
             android:layout_width="match_parent"
             android:layout_height="match_parent"
             android:background="@android:color/white">

    <LinearLayout
        android:id="@+id/native_ad_container"
        android:layout_height="250dp"
        android:layout_width="300dp"
        android:orientation="vertical">

        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:orientation="vertical"
            >
            <LinearLayout
                android:layout_width="fill_parent"
                android:layout_height="wrap_content"
                android:paddingLeft="5dp"
                android:paddingRight="5dp"
                android:gravity="center_vertical"
                android:orientation="horizontal">

                <ImageView
                    android:id="@+id/native_icon"
                    android:layout_width="30dp"
                    android:layout_height="wrap_content"/>​
                <LinearLayout
                    android:layout_marginLeft="5dp"
                    android:layout_width="match_parent"
                    android:layout_height="match_parent"
                    android:orientation="vertical">

                    <TextView
                        android:id="@+id/native_title"
                        android:layout_width="wrap_content"
                        android:layout_height="17dp"
                        android:textColor="#000"
                        android:textSize="14sp"
                        />
                    <TextView
                        android:text="広告"
                        android:textSize="10dp"
                        android:textColor="#fff"
                        android:layout_marginTop="1dp"
                        android:padding="2dp"
                        android:gravity="center_vertical"
                        android:layout_width="wrap_content"
                        android:layout_height="wrap_content"/>
                </LinearLayout>

            </LinearLayout>
            <com.facebook.ads.MediaView
                android:id="@+id/native_ad_cover_image"
                android:layout_width="fill_parent"
                android:layout_height="wrap_content"/>

            <LinearLayout
                android:layout_width="match_parent"
                android:layout_height="match_parent"
                android:baselineAligned="false"
                android:orientation="horizontal"
                android:weightSum="7">
                ​
                <LinearLayout
                    android:layout_width="match_parent"
                    android:layout_height="match_parent"
                    android:layout_weight="4"
                    android:layout_marginTop="3dp"
                    android:orientation="horizontal">
                    <LinearLayout
                        android:layout_width="180dp"
                        android:layout_height="wrap_content"
                        android:orientation="vertical">
                        <TextView
                            android:id="@+id/native_ad_body"
                            android:layout_width="wrap_content"
                            android:layout_height="28dp"
                            android:textColor="#aaa"
                            android:textSize="12sp"/>
                        <TextView
                            android:id="@+id/native_social_context"
                            android:textSize="12sp"
                            android:layout_width="wrap_content"
                            android:layout_height="15dp"/>
                    </LinearLayout>
                    <LinearLayout
                        android:layout_width="120dp"
                        android:layout_height="match_parent"
                        android:gravity="right">
                        <Button
                            android:id="@+id/native_action_btn"
                            android:layout_width="wrap_content"
                            android:layout_height="28dp"
                            android:padding="6dp"
                            android:layout_marginTop="4dp"
                            android:layout_marginRight="4dp"
                            android:layout_gravity="center"
                            android:textColor="#128aff"
                            android:textSize="12sp"
                            android:gravity="center"/>
                    </LinearLayout>
                </LinearLayout>
            </LinearLayout>
        </LinearLayout>​
    </LinearLayout>
    ​<RelativeLayout
            android:id="@+id/native_ad_choice_container"
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:gravity="right|top"/>
    ​
</FrameLayout>

```

#### .java

サンプルのMainActivity.javaをご参照ください。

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
public void onReceiveAd(Object mediationNativeAd) {
    if (adg != null && mediationNativeAd instanceof NativeAd) {
        LayoutInflater inflater = getLayoutInflater();
        LinearLayout container = new LinearLayout(getBaseContext());
        LinearLayout layout = (LinearLayout) inflater.inflate(R.layout.native_ad, container);

        NativeAd nativeAd = (NativeAd) mediationNativeAd;

        // 動画/静止画兼用のときはMediaViewを使用する
        // MediaViewはFANのSDKが提供している動画/静止画の出し分けを行うクラスとなります。
        MediaView mediaView = (MediaView) layout.findViewById(R.id.native_ad_cover_image);

        // 静止画のみのときはMediaViewではなくImageViewを使用する（XMLも要変更）
        // ImageView adCoverView = (ImageView) layout.findViewById(R.id.native_ad_cover_image);


        ImageView nativeIcon = (ImageView)layout.findViewById(R.id.native_icon);
        TextView titleView = (TextView) layout.findViewById(R.id.native_title);
        TextView nativeAdBody = (TextView) layout.findViewById(R.id.native_ad_body);
        TextView socialContext = (TextView) layout.findViewById(R.id.native_social_context);
        Button actionBtn = (Button) layout.findViewById(R.id.native_action_btn);
        RelativeLayout adChoiceContainer = (RelativeLayout) layout.findViewById(R.id.native_ad_choice_container);

        NativeAd.Image icon = nativeAd.getAdIcon();
        NativeAd.downloadAndDisplayImage(icon, nativeIcon);

        // Setting the TitleText
        String title = nativeAd.getAdTitle();
        title = title.length() > 14 ? title.substring(0, 14) + "..." : title;
        titleView.setText(title);

        //広告の説明文本文セット
        String description = nativeAd.getAdBody();
        //文字の長さを最大文字数で切る
        int MAX_LENGTH = 30;
        description = description.length() < MAX_LENGTH ? description : description.substring(0, MAX_LENGTH) + "...";

        nativeAdBody.setText(description);
        //〇〇人が利用中ですorドメインが表示される
        String socialText = nativeAd.getAdSocialContext() != null ? nativeAd.getAdSocialContext() : "";
        socialContext.setText(socialText);

        //インストールする などの文字をセット
        actionBtn.setText(nativeAd.getAdCallToAction());
        actionBtn.setVisibility(View.VISIBLE);

        // Downloading and setting the ad cover image.
        // 動画/静止画兼用のとき
        mediaView.setLayoutParams(new LinearLayout.LayoutParams(
                DisplayUtils.getPixels(getResources(), 300),
                DisplayUtils.getPixels(getResources(), 157)));
        mediaView.setNativeAd(nativeAd);

        // 静止画のみのとき
        /* NativeAd.Image adCoverImage = nativeAd.getAdCoverImage();
        adCoverView.setLayoutParams(new LinearLayout.LayoutParams(
                DisplayUtils.getPixels(getResources(), 300),
                DisplayUtils.getPixels(getResources(), 157)));
        NativeAd.downloadAndDisplayImage(adCoverImage, adCoverView); */

        // Set AdChoices View（FANの広告オプトアウトへの導線です）
        AdChoicesView adChoicesView = new AdChoicesView(MainActivity.this, nativeAd, true);
        adChoiceContainer.addView(adChoicesView);

        // クリック領域の指定。詳細はリファレンスのregisterViewForInteractionを参照。
        // https://developers.facebook.com/docs/reference/android/current/class/NativeAd/
        nativeAd.registerViewForInteraction(layout.findViewById(R.id.native_ad_container));

        // ViewのADGクラスインスタンスへのセット（ローテーション時等の破棄制御並びに表示のため）
        adg.addMediationNativeAdView(container);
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
	- 公式ページからSDKをダウンロードし、AudienceNetwork/samples/NativeAdSample
	- [https://developers.facebook.com/docs/android/downloads](https://developers.facebook.com/docs/android/downloads)