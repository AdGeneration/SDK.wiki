## はじめに

本ページでは、弊社Ad Generation SDKのカスタムタグ配信機能を用いて、
弊社SDKを経由してLINE広告ネットワークSDKと連携する方法をご案内いたします。

弊社SDKを経由してLINE広告ネットワークSDKの広告リクエスト動作をおこなう機構ですので、
下記につきましては、事前にメディアさまでご用意いただく必要がございます。

- LINE広告ネットワークのPublisher向けアカウント開設
- LINE広告ネットワークのAppID/SlotID発行
- カスタムタグ機能で連携したい弊社Ad GenerationのPageID(広告枠ID)発行

## SDK実装について

弊社SDKとLINE広告ネットワークSDKを連携する際に実装の追加は必要ございませんが、下記の3点が必須となりますのでご確認ください。

- LINE広告ネットワークSDKをプロジェクト内にインストールしてください。 ※インストール方法につきましては[公式マニュアル](https://partner.fivecdm.com/help/integration)をご参照ください。
- LINE広告ネットワークSDKとAd Generation SDKが連携するためのアダプターをプロジェクト内に追加してください。
- 弊社のカスタムタグ機能を用いて配信設定をおこなう必要がございますので、[お問い合わせフォーム](https://docs.google.com/forms/d/e/1FAIpQLScYROjUpoEQGERI5T9Ii9pZ-LHlsqZYKJgsPBZcHHCZIO0S8w/viewform)に、PageIDとカスタムタグ機能にてLINE広告ネットワークを配信したい旨をお知らせください。

### 推奨環境

### Android

- Ad Generation SDK : [v2.20.0~](https://github.com/AdGeneration/ADG-Android-SDK/releases)
- 弊社検証済みVerのLINE広告ネットワークSDK : [v20220216](https://s3-ap-northeast-1.amazonaws.com/fivecdm-public/release-sdk/android/20220216/FiveAd-20220216.aar)
- LINE広告ネットワークSDK連携アダプター : [adg-fiveadapter-1.1.0.aar](https://github.com/AdGeneration/ADG-Android-Adapters/raw/master/FIVE/adg-fiveadapter-1.1.0.aar.zip)

### iOS

- Ad Generation SDK : [v2.20.3~](https://github.com/AdGeneration/ADG-iOS-SDK/releases)
- 弊社検証済みVerのLINE広告ネットワークSDK : [v20220225](https://s3-ap-northeast-1.amazonaws.com/fivecdm-public/release-sdk/ios/20220225/FiveAd.framework-20220225.zip)
- LINE広告ネットワークSDK連携アダプター : [ADGFIVE.framework (v1.1.0)](https://github.com/AdGeneration/ADG-iOS-Adapters/raw/master/FIVE/ADGFIVE.framework.zip)

## 注意事項 [LINE広告ネットワーク連携（iOS, Android）]

1. [SDK連携時の共通作業](SDK_Mediation_Notes)について必ずご確認ください。

2. 従来の `FIVE連携` は弊社SDKでのサポートを終了しておりますため、 本ページでご案内している `LINE広告ネットワーク連携` との併用は原則おこなわないでください。

## 配信設定について

弊社のカスタムタグ機能を用いて行います。
弊社側でしか行えない設定作業となりますので、設定したい広告枠が決まりましたら下記をご用意いただき、
[お問い合わせフォーム](https://docs.google.com/forms/d/e/1FAIpQLScYROjUpoEQGERI5T9Ii9pZ-LHlsqZYKJgsPBZcHHCZIO0S8w/viewform)にお知らせください。

### 必要情報

①Ad Generation（アドジェネ）の広告枠ID

②任意のADNW名（指定なければLAP）

③FIVE Slot ID

④FIVE App ID

⑤手動CPM（設定値）
