[最新ReleaseNote](https://github.com/AdGeneration/sdk/wiki/iOSSDK_ReleaseNote)

※ 開発環境としてXcodeを利用し、iOSアプリケーション開発に必要な環境がインストールされていることを前提としています。  

- 対象OSバージョン：iOS6.0〜  
iOS9については[iOS9対応](https://github.com/AdGeneration/sdk/wiki/iOSSDK導入ガイド#5ios9対応)をご参照ください

## SDKインストール方法

### 1.SDKインストール

Xcodeメニューのファイルから、「ファイルを追加」でダウンロードしたSDKをフォルダ毎選択し、ファイルを追加
最新のSDKはGitコマンドでダウンロードするか
[https://github.com/AdGeneration/sdk/archive/master.zip](https://github.com/AdGeneration/sdk/archive/master.zip)
からダウンロードしてください。

ADG_iOSSDKフォルダの中に入っているADG.frameworkが使用されます。

### 2.frameworkを追加

以下のframeworkをプロジェクトに追加

* SystemConfiguration.framework
* CoreTelephony.framework
* MediaPlayer.framework
* Security.framework
* QuartzCore.framework
* AdSupport.framework
* CoreGraphics.framework

※ AdSupport.frameworkはOptionalで追加

### 3.広告枠の設定

#### ヘッダーファイル

1. 広告を表示するViewやViewController等のヘッダーファイル内でADGManagerViewController.hをインポート
2. プロパティの宣言

```
#import <UIKit/UIKit.h>
#import <ADG/ADGManagerViewController.h> //手順１

@interface TestViewController : UIViewController<ADGManagerViewControllerDelegate>

@property (nonatomic, retain) ADGManagerViewController *adg; //手順2
@end
```

#### クラスファイル

1. 広告枠の用意
2. 広告リクエスト
3. viewDidAppearで広告のローテーション再開を行う。  
画面切り替えで本処理を走らせたくない場合はバックグラウンドからの復帰時に行ってください。
4. インスタンスのメモリ解放  
delegateへのnilセットを忘れないようご注意ください。
5. delegateの実装

```
@implementation TestViewController

- (void)viewDidLoad
{
    //手順1
     NSDictionary *adgparam = @{
                                 @"locationid" : @"10723", //管理画面から払い出された広告枠ID
                                 @"adtype" : @(kADG_AdType_Sp), //枠サイズ(kADG_AdType_Sp：320x50, kADG_AdType_Large:320x100, kADG_AdType_Rect:300x250, kADG_AdType_Tablet:728x90, kADG_AdType_Free:自由設定)
                                 @"originx" : @(0), //広告枠設置起点のx座標
                                 @"originy" : @(0), //広告枠設置起点のy座標
                                 @"w" : @(0), //広告枠横幅（kADG_AdType_Freeのとき有効）
                                 @"h" : @(0)  //広告枠高さ（kADG_AdType_Freeのとき有効）
                             };
    ADGManagerViewController *adgvc = [[ADGManagerViewController alloc] initWithAdParams:adgparam adView:self.view];// adViewには広告を表示する画面のUIViewインスタンスをセットする。
    self.adg = adgvc;
    [adgvc release];
    _adg.delegate = self;
    [_adg setFillerRetry:NO];
    [_adg loadRequest]; // 手順2
}

- (void)viewDidAppear:(BOOL)animated{
    [super viewDidAppear:animated];
    // 手順3
    if(_adg){
        [_adg resumeRefresh];
    }
}

- (void) dealloc {
    // 手順4
    _adg.delegate = nil;
    [_adg release];
    _adg = nil;
    [super dealloc];
}

// 手順5
- (void)ADGManagerViewControllerReceiveAd:(ADGManagerViewController *)adgManagerViewController
{
    NSLog(@"%@", @"ADGManagerViewControllerReceiveAd");
}

// エラー時のリトライは特段の理由がない限り必ず記述するようにしてください。
- (void)ADGManagerViewControllerFailedToReceiveAd:(ADGManagerViewController *)adgManagerViewController code:(kADGErrorCode)code {
    NSLog(@"%@", @"ADGManagerViewControllerFailedToReceiveAd");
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

- (void)ADGManagerViewControllerOpenUrl:(ADGManagerViewController *)adgManagerViewController{
    NSLog(@"%@", @"ADGManagerViewControllerOpenUrl");
}
```

#### メソッド

##### resumeRefresh

 広告ローテーションの再開

```
[_adg resumeRefresh];
```

##### pauseRefresh

広告ローテーションの停止

```
[_adg pauseRefresh];
```

##### setAdScale

広告の拡大縮小  
setAdScaleはloadRequestよりも先に呼ぶようにしてください。

```
//例：横320×縦50の広告を2.0倍に拡大

//・・・省略・・・
@"adtype" : @(kADG_AdType_Free),
@"w" : @(640),
@"h" : @(100)
//・・・省略・・・

[_adg setAdScale:2.0];
```

##### setPreLoad

先読みのON/OFF

```
[_adg setPreLoad:NO];
```

##### setFillerRetry

フィラー検知時自動リロードのON/OFF
表示した広告がフィラー（白板）だった場合に自動リトライを行うかどうかです。

NOを指定した場合、自動リトライは行われず、ADGManagerViewControllerFailedToReceiveAdでkADGErrorCodeReceivedFillerが渡して処理を停止します。
リトライを行う必要があります。

```
[_adg setFillerRetry:NO];
```

#### Delegate

##### 広告受信

SDKからの広告リクエストが成功したタイミングで呼び出されます。  
また、ローテーションによる広告取得成功の際にも呼び出されます。

```
- (void)ADGManagerViewControllerReceiveAd:(ADGManagerViewController *)adgManagerViewController
{
    NSLog(@"%@", @"ADGManagerViewControllerReceiveAd");
}
```

##### 広告受信失敗

広告読込みが失敗した際に呼び出されます。

- kADGErrorCodeNeedConnection：ネットワーク接続不通
- kADGErrorCodeNoAd：レスポンス無し
- kADGErrorCodeReceivedFiller：白板検知
- kADGErrorCodeCommunicationError：サーバ間通信エラー
- kADGErrorCodeExceedLimit：エラー多発
- kADGErrorCodeUnknown：不明なエラー

```
- (void)ADGManagerViewControllerFailedToReceiveAd:(ADGManagerViewController *)adgManagerViewController code:(kADGErrorCode)code {
    NSLog(@"%@", @"ADGManagerViewControllerFailedToReceiveAd");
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

##### 広告タップ

広告がタップされた際に呼び出されます。  
（ブラウザやストア起動の成否は問いません）

```
- (void)ADGManagerViewControllerOpenUrl:(ADGManagerViewController *)adgManagerViewController{
    NSLog(@"%@", @"ADGManagerViewControllerOpenUrl");
}
```

##### 非推奨のDelegate

下記のDelegateは非推奨であり、現在は呼び出されますが将来的に停止予定となっております。

- - (void)ADGManagerViewControllerFailedToReceiveAd:(ADGManagerViewController *)adgManagerViewController;
	- kADGErrorCodeを引数としないもののみです
- - (void)ADGManagerViewControllerReceiveFiller:(ADGManagerViewController *)adgManagerViewController;
- - (void)ADGManagerViewControllerNeedConnection:(ADGManagerViewController *)adgManagerViewController;

#### 注意事項

##### originx / originyについて

originx / oroginyは広告表示領域となるCGRectクラスのx, yに相当します。

##### w / hについて

adtypeにkADG_AdType_Freeを指定した場合のみ有効となります。

##### 審査完了前の稼働確認について

審査完了前に広告の掲載イメージをご確認頂く際は、locationIdに"10723"を設定してください。

##### 広告の拡大縮小について

表示領域はパラメータ指定をする場合のadtype並びにwとhの値で決まります。  
※wとhが有効となるのはadtypeにkADG_AdType_Freeを指定したときのみです。

```
//例：横640×縦100の指定
@"adtype" : @(kADG_AdType_Free),
@"w" : @(640),
@"h" : @(100)
```

表示領域の指定は広告の拡大を意味するものではありません。  

横320×縦50の広告を横640×縦100の領域で表示したとしても、広告自体の大きさに変更はありません。
領域の確保のみが行われます。


### 4.Swiftでの実装

Swiftでの実装方法について説明します。

1.プロジェクト直下に以下の一行を書いたhファイルを作成する（ここでは名前をHeader.hとする）。

```
#import <ADG/ADGManagerViewController.h>
```

2.Build Settingsの「SwiftCompiler-Code Generation」内の「Objective-C Bridging Header」にHeader.hと書く。

3.[SDKをプロジェクトに追加する。](https://github.com/AdGeneration/sdk/wiki/iOSSDK導入ガイド#1sdkインストール)

4.[フレームワークをプロジェクトに追加する](https://github.com/AdGeneration/sdk/wiki/iOSSDK導入ガイド#2frameworkを追加)

5.広告の呼び出しを記述する。

以下コード例です。  
UIViewControllerインスタンスの破棄が行われる際は、広告の破棄やdelegateへのnilセットも必ず行ってください。

```
import UIKit

class ViewController: UIViewController {
    var adg = ADGManagerViewController()

    // パラメータ定義
    // locationid：広告枠ID
    // adtype：広告サイズ　0:320x50, 1:320x100, 2:300x250, 3:728x90
    // originx/originy：x座標並びにy座標
    var params = ["locationid": "10723", "adtype": 0 , "originx":0 , "originy":0] 

    override func viewDidLoad() {
        super.viewDidLoad()

        adg = ADGManagerViewController(adParams:params , adView:self.view) // インスタンス生成

        adg.delegate = self // デリゲート指定
        adg.loadRequest() // 広告リクエスト
    }

    // 画面表示のタイミングでローテーションを再開させる。
    override func viewDidAppear(animated: Bool) {
        super.viewDidAppear(animated)
        adg.resumeRefresh()
    }

    override func didReceiveMemoryWarning() {
        super.didReceiveMemoryWarning()
    }

    // デリゲート
    func ADGManagerViewControllerReceiveAd(adgManagerViewController:ADGManagerViewController ){
        NSLog("ADGManagerViewControllerReceiveAd");
    }

    func ADGManagerViewControllerFailedToReceiveAd(adgManagerViewController:ADGManagerViewController){
        NSLog("ADGManagerViewControllerFailedToReceiveAd");
    }
}
```

### 5.iOS9対応

#### ATS

Xcode7(iOS9SDK)でBuildしたアプリではApp Transport Security（ATS）がデフォルトで有効となります。  
ATSはAppleの推奨条件を満たさないネットワーク接続を許容しない機能であり、http通信はすべて遮断されます。

参考：[App Transport Security Technote](https://developer.apple.com/library/prerelease/ios/technotes/App-Transport-Security-Technote/)

##### 対応

AdGenerationのiOSSDKは2.1.1(2015年8月6日リリース)にてAdGenerationのサーバとの通信に関してはATS対応完了しております。  

ですが、広告配信事業社(アドネットワーク・DSP事業社)につきましては必ずしも対応を完了しておりません。http通信のみの事業社もございます。  
Info.plistでATSを無効化することにより、httpのみの事業社の広告配信も可能となります。

```
<key>NSAppTransportSecurity</key>
<dict>
	<key>NSAllowsArbitraryLoads</key><true/>
</dict>
```

この設定はApple非推奨であるため、各社の対応が完了するまでの暫定対応となります。  
より適正な設定方法が固まり次第、改めてご案内させていただく予定です。

#### Bitcode

AdGenerationSDKは現在Bitcodeに対応しておりません。

XcodeのBuild SettingsでEnable BitcodeにNOを指定する必要があります。