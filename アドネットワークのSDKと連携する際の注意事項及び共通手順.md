# 実装の流れ

1. AdGeneraitonのSDKを組み込みます  
　↓  
2. SDK連携にあたっての共通作業を行います  
　↓  
3. 連携対象アドネットワークのSDKを追加します

# 1. AdGenerationSDK実装

下記の該当するマニュアルにてAdGeneration SDKを組み込み、広告表示の実装を行います。

- バナー広告
> [iOS](./iOSSDK導入ガイド.md) / [Android](./AndroidSDK導入ガイド.md)

- インタースティシャル広告
> [iOS](./インタースティシャル_iOSSDK導入ガイド.md)
/ [Android](./インタースティシャル_AndroidSDK導入ガイド.md)

- ネイティブ広告
> [iOS / Android](./ネイティブ広告レイアウト.md)

※ Unity、Cocos2d-x、Titaniumの対応はお問い合わせください。
​

# 2. SDK連携にあたっての共通作業

## iOS実装

Xcodeのプロジェクトナビゲータからプロジェクトファイルを選択し、  
"TARGETS" > アプリケーションスキーマ > "Build Settings"タブ > "Linking" > "Other Linker Flags"に"-ObjC"を追加してください。
![IMG](./img/sdk_ios_img001.png)

<br />
広告のロードに失敗した場合は再リクエストや非表示等の処理を必ず実装してください。
```objective-c
//iOS(Objective-C)エラー時再リクエストコード例
- (void)ADGManagerViewControllerFailedToReceiveAd:(ADGManagerViewController *)adgManagerViewController
                                             code:(kADGErrorCode)code {
    switch (code) {
        case kADGErrorCodeExceedLimit:
        case kADGErrorCodeNeedConnection:
        case kADGErrorCodeNoAd:
            break;
        default:
            [adgManagerViewController loadRequest];
            break;
    }
}
```

<br />
「広告タップ時のアプリ内ブラウザ起動」「動画のインビュー判定」のため、最前面にあるUIRootViewControllerをセットしてください。
```objective-c
_adg.rootViewController = self;
```

<br />
合わせて広告破棄のタイミングでnilをセットしてください。
```objective-c
- (void) dealloc {
    _adg.rootViewController = nil;
```


## Android実装

広告のロードに失敗した場合は再リクエストや非表示等の処理を必ず実装してください。
```java
//Android(Java)エラー時再リクエストコード例
class AdListener extends ADGListener {
    @Override
    public void onFailedToReceiveAd(ADGErrorCode code) {
        // 不通とエラー過多のとき以外はリトライ
        switch (code) {
        case EXCEED_LIMIT:
        case NEED_CONNECTION:
        case NO_AD:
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

# 3.連携先アドネットワークSDKの追加
以降は、各連携アドネットワークのマニュアルを参照してください。

## iOS
- 連携先SDKをプロジェクトに追加します。  
  対象外バージョンで動作するアプリの場合、追加の際はoptionalを指定してください。  
- 連携先SDKで必要なframeworkをプロジェクトに追加します。  
  AdSupport.frameworkはoptionalを指定してください。
- `ADGManagerViewControllerFailedToReceiveAd`にて、在庫切れエラー時の再リクエストが行われることをご確認ください。

## Android
- 連携に必要なファイルをプロジェクトに追加します。
- 連携に必要なpermissionをAndroidManifestに記述します。
- 連携に必要なActivityをAndroidManifestに記述します。
- Proguardを使う場合は設定をproguard-project.txtに記述します。
- `onFailedToReceiveAd`にて、在庫切れエラー時の再リクエストが行われることをご確認ください。

## 注意事項

- 対応のOSバージョンはアドネットワーク毎に異なります。
- 連携先によっては在庫切れが多いものもございます。
- 連携先SDKを抜いた状態で動作させるとエラーを起こすことが可能です。
- テスト用IDをセットしたままリリースしないようにしてください。
- 動画SDKの場合、ローテーション時間は動画の再生完了を基準とします。
