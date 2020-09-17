## SDK実装について

基本の流れは従来のFIVEとの連携マニュアル([iOS](https://github.com/AdGeneration/SDK/wiki/FIVE_Banner_Interstitial_Ad_iOS), [Android](https://github.com/AdGeneration/SDK/wiki/FIVE_Banner_Interstitial_Ad_Android))をご参考ください。

- LINE広告ネットワーク連携の場合は下記のSDKをプロジェクト内に追加してください。

  - Ad Generation SDK（[iOS v2.18.4~](https://github.com/AdGeneration/ADG-iOS-SDK/releases), [Android v2.18.1~](https://github.com/AdGeneration/ADG-Android-SDK/releases)）
  - 検証済みVer(※1)のLINE広告ネットワーク SDK (FIVE SDK) ([iOS v20200909](https://s3-ap-northeast-1.amazonaws.com/fivecdm-public/release-sdk/ios/20200909/FiveAd.framework-20200909.zip), [Android v20200423](https://s3-ap-northeast-1.amazonaws.com/fivecdm-public/release-sdk/android/20200423/FiveAd-20200423.jar))
  - LINE広告ネットワーク連携アダプター(※2) [iOS](https://github.com/AdGeneration/ADG-iOS-Adapters/raw/master/FIVE/ADGFIVE.framework.zip), [Android](https://github.com/AdGeneration/ADG-Android-Adapters/raw/master/FIVE/adg-fiveadapter-1.0.2.aar.zip)

  ```
  (※1) 弊社では iOS:2020年09月09日 / Android:2020年04月23日 のVersionにて検証しております
  (※2) iOS : ADGFIVE.framework (v1.0.2) / Android : adg-fiveadapter-1.0.2.aar
  ```

## 注意事項 [LINE広告ネットワーク連携(iOS, Android)]

1. [SDK連携時の共通作業](SDK_Mediation_Notes)について必ずご確認ください。

1. Ad Generation SDK(〜v2.18.0)をご利用の場合は、従来のFIVE連携とLINE広告ネットワーク連携との併用をおこなわないでください。

1. 従来のFIVE連携とLINE広告ネットワーク連携を併用したい場合は、下記の組み合わせでご利用をお願いいたします。
- Ad Generation SDK(iOS : v2.18.4以降 / Android : v2.18.1以降)
- LINE広告ネットワーク連携アダプター(v1.0.2以降)

## LINE広告ネットワーク連携用のAdapter以外からもLINE広告ネットワーク連携を呼び出す場合について

下記の5つの中で広告表示をおこなう組み合わせの場合、
Ad Generation SDK(iOS : v2.18.4以降 / Android : v2.18.1以降) + LINE広告ネットワーク連携アダプター(v1.0.2以降) 
をご利用いただくことで全て併用可能となります。

1. 弊社[LINE広告ネットワーク連携用のAdapter (LINE広告ネットワーク カスタムレイアウト)]を実装
1. 弊社[LINE広告ネットワーク連携用のAdapter (LINE広告ネットワーク インタースティシャル)]を実装
1. 弊社[FIVEメディエーション (旧インフィード)]を実装
1. 弊社[FIVEメディエーション (旧インタースティシャル)]を実装
1. 弊社[動画リワードSDK (LINE広告ネットワーク 動画リワード広告)]を実装

上記5つのケースの他に、 **アプリ内で直接[LINE広告ネットワーク SDK（FIVE SDK)]** を直接呼び出す場合は、
事前にアプリ内で[LINE広告ネットワーク SDK (FIVE SDK)]の初期化をしていただくことで併用可能となります。

※ <span style="color: red; ">Ad Generation SDK(〜v2.18.0)およびLINE広告ネットワーク連携アダプター(〜v1.0.1)のいずれかをご利用の場合は内包している従来のFIVEメディエーション機能は併用できませんのでご注意ください。</span>

アプリ内で直接[LINE広告ネットワーク SDK（FIVE SDK)]を併用したい場合は、
[LINE広告ネットワーク SDK (FIVE SDK)]初期化処理をLINE広告ネットワークを実際に呼び出す前に実行してください。

下記に示すサンプルコードではカスタムレイアウトと動画リワードの2つのFIVE広告フォーマットを指定した場合のコードとなります。
実際には、指定するFIVE広告フォーマット(`FiveAdFormat / kFADFormat`)は呼び出したいフォーマットすべてを含んだ形で実行をお願いいたします。

#### Android

```
// FIVEアプリIDを渡してFiveAdConfigを生成する
FiveAdConfig config = new FiveAdConfig(appId);

// FiveAdConfig.formatsに対して複数の広告枠で呼びたいフォーマット全てをsetしておく
config.formats = EnumSet.of(
        FiveAdFormat.CUSTOM_LAYOUT, // カスタムレイアウト
        FiveAdFormat.VIDEO_REWARD   // 動画リワード
);

// FIVEが初期化済みかチェックし、FiveAd.initializeを2度呼びしないようにする
if (!FiveAd.isInitialized()) {
    FiveAd.initialize(
            this, // android.content.Context
            config
    );
}
```

#### iOS

```
// FIVEアプリIDを渡してFADConfigを生成する
FADConfig *config = [[FADConfig alloc] initWithAppId:@"appid"]

// FADConfigに対してsetFiveAdFormatで複数の広告枠で呼びたいフォーマット全てをsetしておく
[config setFiveAdFormat:[NSSet setWithObjects:
  [NSNumber numberWithInt:kFADFormatCustomLayout],       // カスタムレイアウト
  [NSNumber numberWithInt:kFADFormatVideoReward], nil]]; // 動画リワード

// FIVEが初期化済みかチェックし、registerConfigを2度呼びしないようにする
if (![FADSettings isConfigRegistered]) {
    [FADSettings registerConfig:config];
}
```

## 配信設定について

弊社のカスタムタグ機能を用いて行います。
弊社側でしか行えない設定作業となりますので、設定したい広告枠が決まりましたら下記をご用意いただき、
[お問い合わせフォーム](https://docs.google.com/forms/d/e/1FAIpQLScYROjUpoEQGERI5T9Ii9pZ-LHlsqZYKJgsPBZcHHCZIO0S8w/viewform)にお知らせください。

#### 必要情報

①Ad Generation(アドジェネ)の広告枠ID

②任意のADNW名（指定なければLAP）

③FIVE Slot ID

④FIVE App ID

⑤手動CPM（設定値）