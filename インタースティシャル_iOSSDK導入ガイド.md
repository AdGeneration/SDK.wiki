* [最新ReleaseNote](https://github.com/AdGeneration/sdk/wiki/iOSSDK_ReleaseNote)
* 対象OSバージョン：iOS6〜
* 対象Xcodeバージョン：Xcode6〜

## SDKインストール手順

開発環境としてXcodeを利用し、iOSアプリケーション開発に必要な環境がインストールされていることを前提としています。

### 1. frameworkのインストール

最新のSDKをGitコマンドでダウンロードするか[こちら](https://github.com/AdGeneration/sdk/archive/master.zip)からダウンロードしてください。

解凍し、ADG_iOSSDKのフォルダにあるADG.frameworkをXcodeより追加してください。

また、その他、下記frameworkの追加も行ってください。

* SystemConfiguration.framework
* CoreTelephony.framework
* MediaPlayer.framework
* Security.framework
* QuartzCore.framework
* AdSupport.framework
* CoreGraphics.framework

※ AdSupport.frameworkはOptionalで追加

### 2. bundleの追加の設定

ADG_iOSSDKのフォルダにあるADG-Resources.bundleをXcodeより追加してください。

ADG-Resources.bundleはADG.framework/Resourcesにあります。

インタースティシャル表示用の画像素材です。

### 3. ヘッダーファイル

```
#import <ADG/ADGInterstitial.h> // 必要なファイルのインポート

@interface ViewController : UIViewController<ADGInterstitialDelegate> // デリゲートの設定

@property(nonatomic , retain) ADGInterstitial *interstitial; // プロパティの宣言

@end
```

### 4. 実装ファイル

```
#import "ViewController.h"

@interface ViewController ()
@end

@implementation ViewController

- (void)viewDidLoad
{
    [super viewDidLoad];
    // Do any additional setup after loading the view, typically from a nib.

    _interstitial = [[ADGInterstitial alloc] init]; // インスタンスの生成
    _interstitial.delegate = self; // デリゲートの代入
    [_interstitial setLocationId:@"広告枠ID"]; //枠IDの設定
    [_interstitial show]; //広告表示
}


- (void) dealloc
{
	// 画面を離れるより前のタイミングで必ず破棄すること
	[_interstitial dismiss]; // 動作中の処理のキャンセル
	[_interstitial setDelegate:nil];
	[_interstitial release];
	_interstitial = nil;
	[super dealloc];
}

// デリゲート
- (void)ADGInterstitialClose
{
    NSLog(@"%@", @"ADGInterstitialClose");
}

- (void)ADGManagerViewControllerReceiveAd:(ADGManagerViewController *)adgManagerViewController
{
    NSLog(@"%@", @"ADGManagerViewControllerReceiveAd");
}

- (void)ADGManagerViewControllerFailedToReceiveAd:(ADGManagerViewController *)adgManagerViewController
                                             code:(kADGErrorCode)code {
    NSLog(@"%@", @"ADGManagerViewControllerFailedToReceiveAd");
}

- (void)ADGManagerViewControllerOpenUrl:(ADGManagerViewController *)adgManagerViewController{
    NSLog(@"%@", @"ADGManagerViewControllerOpenUrl");
}

@end
```

#### **表示**

```
BOOL res = [_interstitial show];
```

showで広告のロードと表示が行われます。  
表示が行われたときはYESを、行われなかったときはNOを返します。  
※ 広告のロードに失敗しても広告枠が表示されればYESとなります。

```
[_interstitial preload];
```

広告のロードを先行して行う場合はpreloadを呼び、その後にshowを呼んでください。

広告のロード完了時にはADGManagerViewControllerReceiveAdが通知されます。

#### **キャンセル**

```
[_interstitial dismiss];
```

viewWillDisappearやdealloc等、広告をキャンセルすべきタイミングで呼び出してください。

#### **設定項目**

**広告枠ID**

```
[_interstitial setLocationId:@"広告枠ID"];
```

アドジェネレーションの管理画面から取得してください。

**表示間隔（回数指定）**

```
[_interstitial setSpan:2];
```

たとえば上記指定をした場合、広告のロードは3回に1回（ロード間隔が2）となります。

**表示間隔（パーセント指定）**

```
[_interstitial setSpan:50 isPercentage:YES];
```

たとえば上記指定をした場合、広告のロードは50%の確率で行われます。

**デザインパーツ**

```
// 背景の変更
[_interstitial setBackgroundType:3];
// ボタンの変更
[_interstitial setCloseButtonType:3];
```

背景やボタンを切り替える場合、その番号を指定します。

[カスタムパーツについて](#5. カスタムパーツ)  
[デフォルトパーツについて](#6. デフォルトパーツ)

**誤タップ防止**

```
[_interstitial setPreventAccidentClick:YES];
```

trueを指定した場合、広告をタップした際にブラウザへ遷移するかどうかの確認アラートを表示します。

#### **デリゲート**

**- (void)ADGManagerViewControllerReceiveAd:(ADGManagerViewController *)adgManagerViewController**

広告のロードが成功したタイミングで呼び出されます。

ローテーションによる広告取得成功の際にも呼び出されます。

**- (void)ADGManagerViewControllerFailedToReceiveAd:(ADGManagerViewController *)adgManagerViewController
                                             code:(kADGErrorCode)code**

広告のロードに失敗したタイミングで呼び出されます。

- kADGErrorCodeUnknown……不明なエラーが発生しました。
- kADGErrorCodeCommunicationError……アドサーバー間通信/連携しているアドネットワークSDKとの接続等でエラーが発生しました。
- kADGErrorCodeReceivedFiller……白板検知されました。
- kADGErrorCodeNoAd……接続先アドネットワーク全て広告在庫切れが返却されました。
- kADGErrorCodeNeedConnection……デバイスがネットワークに接続されていません。
- kADGErrorCodeExceedLimit……エラー回数が上限に達しました。

**- (void)ADGInterstitialClose**

広告を閉じたタイミングで呼び出されます。

アプリ内で複数のUIWindowインスタンスが解放されず残っている場合、このタイミングで表示を整理する必要があります。

**- (void)ADGManagerViewControllerOpenUrl:(ADGManagerViewController *)adgManagerViewController**

広告がタップされた際に呼び出されます。  
（ブラウザやストア起動の成否は問いません）

##### **非推奨のDelegate**

下記のDelegateは非推奨であり、現在は呼び出されますが将来的に停止予定となっております。

- - (void)ADGManagerViewControllerFailedToReceiveAd:(ADGManagerViewController *)adgManagerViewController;
	- kADGErrorCodeを引数としないもののみです
- - (void)ADGManagerViewControllerReceiveFiller:(ADGManagerViewController *)adgManagerViewController;
- - (void)ADGManagerViewControllerNeedConnection:(ADGManagerViewController *)adgManagerViewController;

### 5. カスタムパーツ

オリジナルの画像を適用する場合は下記のルールに従ってください。

**サイズ**

* 閉じるボタン：横300px/縦30px
* 背景：横315px/縦300px

縦横比率固定であれば高解像度でも問題ありません。

**ファイル名**

* 閉じるボタン：adg_interstitial_close_button_XXX.png
* 背景：adg_interstitial_background_XXX.png

XXXには100以降の3桁の数を入れてください。  
この数がパーツ番号となります。

**デザインの適用**

```
[_interstitial setBackgroundType:XXX];
[_interstitial setCloseButtonType:XXX];
```

XXXにはパーツ番号を記入してください。

### 6. デフォルトパーツ

今後追加予定です。

* _0_  
![](https://ad-generation.jp/files/sdk_img/inter_ss_ios_0.png)

* _1_  
![](https://ad-generation.jp/files/sdk_img/inter_ss_ios_1.png)

* _2_  
![](https://ad-generation.jp/files/sdk_img/inter_ss_ios_2.png)

* _3_  
![](https://ad-generation.jp/files/sdk_img/inter_ss_ios_3.png)

* _4_  
![](https://ad-generation.jp/files/sdk_img/inter_ss_ios_4.png)

### 7. Swiftでの実装

Swiftでの実装方法について説明します。

1.プロジェクト直下に以下の一行を書いたhファイルを作成する（ここでは名前をHeader.hとする）。

<pre>
#import &lt;ADG/ADGinterstitial.h&gt;
</pre>

2.Build Settingsの「SwiftCompiler-Code Generation」内の「Objective-C Bridging Header」にHeader.hと書く。

3.ADG.frameworkをプロジェクトに追加する。

4.下記のフレームワークもプロジェクトに追加する。

* SystemConfiguration.framework
* CoreTelephony.framework
* MediaPlayer.framework
* Security.framework
* QuartzCore.framework
* AdSupport.framework
* CoreGraphics.framework

※ AdSupport.frameworkはOptionalで追加

5.広告の呼び出しを記述する。
以下コード例です。

<pre>
import UIKit

class ViewController: UIViewController , ADGInterstitialDelegate {
  var adgInter:ADGInterstitial? = nil
  let locationID:NSString = "18031" // 広告枠ID

  override func viewDidLoad() {
    super.viewDidLoad()
    adgInter = ADGInterstitial()
    adgInter?.setLocationId(locationID)
    adgInter?.delegate = self
    adgInter?.show()
  }

  override func didReceiveMemoryWarning() {
    super.didReceiveMemoryWarning()
  }

  // デリゲート
  func ADGManagerViewControllerReceiveAd(adgManagerViewController:ADGManagerViewController ){
    NSLog("ADGManagerViewControllerReceiveAd")
  }

  func ADGManagerViewControllerFailedToReceiveAd(adgManagerViewController:ADGManagerViewController){
    NSLog("ADGManagerViewControllerReceiveAd")
  }

  func ADGInterstitialClose(){
    NSLog("ADGInterstitialClose")

    // 画面を離れるより前のタイミングで必ず破棄すること
    adgInter?.dismiss()
    adgInter?.delegate = nil
  }
}
</pre>
