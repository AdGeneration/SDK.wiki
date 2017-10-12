# iOS SDK インタースティシャル広告

## はじめに

開発環境にXcodeを使用することを前提とします。

### 対応バージョン

iOS 7.0以降

### 導入の流れ

1. SDKをダウンロードします  
↓  
2. リソースファイルをプロジェクトに追加します  
↓  
3. 例を参考に広告表示の実装を行います  

## 1. SDKをダウンロードする

[iOS SDK Getting Started / バナー広告](./Banner_Ad_iOS)からご確認ください。

## 2. リソースファイルをプロジェクトに追加する

> CocoaPodsを使用している場合は、この手順は不要です。

`ADG.framework/Resources`にある`ADG-Resources.bundle`をXcodeのプロジェクトナビゲータの任意の場所にドラッグ&ドロップするか、`右クリック > Add Files to ...` を選択し、"Copy items if needed"にチェックがついていることを確認して、Finishを押します。

![img](./img/sdk_ios_img005.png)

![img](./img/sdk_ios_img006.png)

## 3. 広告表示を実装する

1. 広告を表示するViewやViewController等のヘッダーファイル内で`ADG/ADGInterstitial.h`をインポートします。
1. ADGInterstitialクラスのインスタンスを生成します。  
1. delegateメソッドを実装します。
1. 任意のタイミングで広告リクエスト`preload`を行います。
1. `ADGManagerViewControllerReceiveAd`にて広告取得に成功したら広告表示 `show`を行います。
1. ViewControllerのdeallocで、インスタンスの破棄をします。  
   delegateへのnilセットを忘れないようご注意ください。  

```objc
#import "InterstitialAdsObjCViewController.h"
#import <ADG/ADGInterstitial.h>

@interface InterstitialAdsObjCViewController () <ADGInterstitialDelegate>

@property (nonatomic) ADGInterstitial *interstitial;

@end

@implementation InterstitialAdsObjCViewController

- (void)viewDidLoad {
    [super viewDidLoad];

    self.interstitial = [[ADGInterstitial alloc] init];
    [self.interstitial setLocationId:@"48549"]; // 管理画面から払い出された広告枠ID
    self.interstitial.delegate = self;
}

- (IBAction)didTapPreloadButton:(id)sender {
    // 広告リクエスト
    [self.interstitial preload];
}

- (IBAction)didTapShowButton:(id)sender {
    // 広告表示
    [self.interstitial show];
}

- (void)viewDidDisappear:(BOOL)animated {
    [super viewDidDisappear:animated];
    // 広告非表示
    [self.interstitial dismiss];
}

- (void)dealloc {
    self.interstitial.delegate = nil;
    self.interstitial = nil;
}

- (void)ADGManagerViewControllerReceiveAd:(ADGManagerViewController *)adgManagerViewController {
    NSLog(@"Received an ad.");
}

- (void)ADGManagerViewControllerFailedToReceiveAd:(ADGManagerViewController *)adgManagerViewController
                                             code:(kADGErrorCode)code {
    NSLog(@"Failed to receive an ad.");
    // エラー時のリトライは特段の理由がない限り必ず記述するようにしてください。
    switch (code) {
        case kADGErrorCodeNeedConnection:   // ネットワーク不通
        case kADGErrorCodeExceedLimit:      // エラー多発
        case kADGErrorCodeNoAd:             // 広告レスポンスなし
            break;
        default:
            [adgManagerViewController loadRequest];
            break;
    }
}

- (void)ADGManagerViewControllerDidTapAd:(ADGManagerViewController *)adgManagerViewController {
    NSLog(@"Did tap ad.");
}

- (void)ADGInterstitialClose {
    NSLog(@"Closed interstitial ads.");
}

@end
```

### 各メソッドの仕様やオプションについて
[iOSリファレンス](./Reference_iOS)をご参照ください。


### Delegateについて

##### 広告受信

```objective-c
- (void)ADGManagerViewControllerReceiveAd:(ADGManagerViewController *)adgManagerViewController
```

広告のロードが成功したタイミングで呼び出されます。  
ローテーションによる広告取得成功の際にも呼び出されます。

##### 広告受信失敗

```objective-c
- (void)ADGManagerViewControllerFailedToReceiveAd:(ADGManagerViewController *)adgManagerViewController code:(kADGErrorCode)code
```

広告のロードに失敗したタイミングで呼び出されます。

- kADGErrorCodeUnknown……不明なエラーが発生しました。
- kADGErrorCodeCommunicationError……アドサーバー間通信/連携しているアドネットワークSDKとの接続等でエラーが発生しました。
- kADGErrorCodeReceivedFiller……白板検知されました。
- kADGErrorCodeNoAd……接続先アドネットワーク全て広告在庫切れが返却されました。
- kADGErrorCodeNeedConnection……デバイスがネットワークに接続されていません。
- kADGErrorCodeExceedLimit……エラー回数が上限に達しました。

##### 広告タップ

```objective-c
- (void)ADGManagerViewControllerDidTapAd:(ADGManagerViewController *)adgManagerViewController
```

広告がタップされた際に呼び出されます。  
（ブラウザやストア起動の成否は問いません）  

##### 広告表示終了

```objective-c
- (void)ADGInterstitialClose
```

広告を閉じたタイミングで呼び出されます。

アプリ内で複数のUIWindowインスタンスが解放されず残っている場合、このタイミングで表示を整理する必要があります。


### デフォルトデザイン

`setBackgroundType`および`setCloseButtonType`で指定できるデフォルトのデザインは以下の通りです。

- BackgroundType:0 CloseButtonType:0  
  ![](./img/sdk_ios_img_inter0.png)

- BackgroundType:1 CloseButtonType:1  
  ![](./img/sdk_ios_img_inter1.png)

- BackgroundType:2 CloseButtonType:2  
  ![](./img/sdk_ios_img_inter2.png)

- BackgroundType:3 CloseButtonType:3  
  ![](./img/sdk_ios_img_inter3.png)

- BackgroundType:4 CloseButtonType:4  
  ![](./img/sdk_ios_img_inter4.png)


### カスタムデザイン

オリジナルの画像を適用する場合は下記のルールに従ってください。

#### サイズ

- 閉じるボタン：横300px/縦30px
- 背景：横315px/縦300px

縦横比率固定であれば高解像度でも問題ありません。

#### ファイル名

- 閉じるボタン：adg_interstitial_close_button_XXX.png
- 背景：adg_interstitial_background_XXX.png

XXXには100以降の3桁の数を入れてください。  
この数がパーツ番号となります。

#### デザインの適用

```objective-c
[_interstitial setBackgroundType:XXX];
[_interstitial setCloseButtonType:XXX];
```

XXXにはパーツ番号を記入してください。

## Swiftでの実装

"4. リソースファイルをプロジェクトに追加する"まで行ってください。

広告の呼び出しを実装します。

```swift
import UIKit
import ADG

class InterstitialAdsSwiftViewController: UIViewController {

    private var interstitial: ADGInterstitial?

    override func viewDidLoad() {
        super.viewDidLoad()

        interstitial = ADGInterstitial()
        interstitial?.setLocationId("48549")    // 管理画面から払い出された広告枠ID
        interstitial?.delegate = self
    }

    override func didReceiveMemoryWarning() {
        super.didReceiveMemoryWarning()
        // Dispose of any resources that can be recreated.
    }

    @IBAction func didTapPreloadButton(_ sender: Any) {
        // 広告リクエスト
        interstitial?.preload()
    }

    @IBAction func didTapShowButton(_ sender: Any) {
        // 広告表示
        interstitial?.show()
    }

    override func viewDidDisappear(_ animated: Bool) {
        super.viewDidDisappear(animated)
        // 広告非表示
        interstitial?.dismiss()
    }

}

extension InterstitialAdsSwiftViewController: ADGInterstitialDelegate {

    func adgManagerViewControllerReceiveAd(_ adgManagerViewController: ADGManagerViewController!) {
        print("Received an ad.")
    }

    func adgManagerViewControllerFailed(toReceiveAd adgManagerViewController: ADGManagerViewController!, code: kADGErrorCode) {
        print("Failed to receive an ad.")
        // エラー時のリトライは特段の理由がない限り必ず記述するようにしてください。
        switch code {
        case .adgErrorCodeNeedConnection, // ネットワーク不通
            .adgErrorCodeExceedLimit, // エラー多発
            .adgErrorCodeNoAd: // 広告レスポンスなし
            break
        default:
            adgManagerViewController.loadRequest()
        }
    }

    func adgManagerViewControllerDidTapAd(_ adgManagerViewController: ADGManagerViewController!) {
        print("Did tap ad.")
    }

    func adgInterstitialClose() {
        print("Closed interstitial ads")
    }

}
```
