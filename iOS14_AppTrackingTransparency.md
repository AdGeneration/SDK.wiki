# iOS SDKのAppTrackingTransparency対応について

## 概要

SDKでは、IDFAというApple社から提供されているIDを取得し、各広告事業者はターゲティングやコンバージョンの計測に利用しているケースがございます。
iOS14.5以降でIDFAを取得したい場合は、[AppTrackingTransparency](https://developer.apple.com/documentation/apptrackingtransparency)を用いて、ユーザー様にIDFAを取得するためのパーミッション要求が必須となります。

iOS14.5以降にてIDFA取得率低下の影響を緩和するために、必要に応じてIDFAを取得するためのパーミッション要求をご実装お願いいたします。

## 対応SDK Ver

Ad GenerationのiOS SDKはv2.18.4(2020年9月15日リリース)以降をご利用ください。(*1)

> (*1)後述のSKAdNetworkも対応する場合はv2.20.0以降をご利用ください。

## 対応内容

1. Ad Generation SDK v2.18.4〜以降をCocoaPodsまたは[DLページ](https://github.com/AdGeneration/ADG-iOS-SDK/releases)から導入してご利用ください。
1. AppTrackingTransparency.framework(*2) および、AdSupport.framework(*3) をアプリプロジェクトの参照に追加してください。
1. アプリ内のInfo.plistに `Privacy - Tracking Usage Description` Keyを追加いただき、Valueに権限リクエスト時に表示されるダイアログの文言を設定してください。
1. 適切なタイミングで[requestTrackingAuthorizationWithCompletionHandler:](https://developer.apple.com/documentation/apptrackingtransparency/attrackingmanager/3547037-requesttrackingauthorizationwith?language=objc)を実行し権限のリクエストをおこなってください。(*4)
1. あわせて、IDFAを利用せずにプライバシーに配慮してコンバージョン計測ができるよう、Apple社によって提供されている[SKAdNetwork対応について](./iOS14_SKAdNetwork)もご参照のうえ、ご対応をお願いいたします。

> (*2)iOS14以降で有効なIDFAが取得可能であるか判定するために必要です。

> (*3)IDFAの取得のために必要です。

> (*4)弊社で2020年にご案内させていただいております、[iOS14対応について](https://ad-generation.jp/support/adg-help/more/ios14)内にある `iOS14 に関して、対応と対策` 資料を参考にしていただき、権限の許諾率を加味して権限リクエスト前にユーザー様が理解しやすい説明文を記述したダイアログを実装するなどをおこなっていただくことをおすすめしております。

## 参照

- [AppTrackingTransparency](https://developer.apple.com/documentation/apptrackingtransparency)
- [ASIdentifierManager](https://developer.apple.com/reference/adsupport/asidentifiermanager)
- [ユーザーのプライバシーとデータの使用](https://developer.apple.com/jp/app-store/user-privacy-and-data-use/)
- [Details for app privacy questions now available](https://developer.apple.com/news/?id=hx9s63c5)