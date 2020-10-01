# Web Getting Started / バナー広告

## 配置方法

Ad Generationの広告タグ取得ページにて表示されたscriptタグをページ内の広告を表示したい位置に貼り付けて下さい。

```html
<script src="//i.socdm.com/sdk/js/adg-script-loader.js?id={広告枠ID}&targetID=targetID&displayid=1&adType=SP&async=false&tagver=2.0.0"></script>
```

※ "{広告枠ID}"は管理画面で発行されたIDに置き換えてからご使用ください。  
※ 審査完了前に広告の掲載イメージをご確認頂く際は、"広告枠ID"を以下のIDに置き換えご確認ください。  

| サイズ | テストID | 配信広告 |
|:------|:------:|------:|
| 320×50 | 48547 | テスト広告 |
| 320×100 | 48548 | テスト広告 |
| 300×250 | 48549 | テスト広告 |
| 728×90 | 48550 | テスト広告 |

## パラメータについて

scriptタグのパラメータに設定可能な値は以下のようになります。  

|key|説明|
|----|----|
|targetID|広告枠のコンテナ(divタグ)のIDになります。同じ広告枠IDを使用して複数の広告を設置したい場合や、広告枠コンテナのIDをCSS等でご利用になられたい場合にご利用下さい。 |


## ネイティブアプリでのターゲティング方法

iOS / AndroidアプリケーションのWebViewでの実装時には、ターゲティング広告の配信を行うことで収益の向上が見込まれます。  
iOSの場合はIDFA(Identification For Advertisers)とBundle ID、Androidの場合はAdvertising IDとパッケージ名を使用します。  
管理画面から取得できるscriptタグのURL部分にターゲティングに各パラメータを追加したものを生成します。  

### iOS

`idfa`と`appbundle`というパラメータが追加します。

|key|内容|
|----|----|
|idfa|IDFA|
|appbundle|Bundle ID|

```html
<script src="//i.socdm.com/sdk/js/adg-script-loader.js?id={広告枠ID}&targetID=adg_{広告枠ID}&displayid=1&adType=SP&async=false&tagver=2.0.0&idfa={URLエンコード済みのIDFA}&appbundle={URLエンコード済みのBundle ID}"></script>
```

{〜}が置換部分となります。  
value部分はURLエンコードを行って下さい。  
**IDFAは、端末側でオプトアウトされている場合は付与しないようにご注意ください。**

### Android

`advertising_id`と`appbundle`というパラメータを追加します。

|key|内容|
|----|----|
|advertising_id|Advertising ID|
|appbundle|Package Name|

```html
<script src="//i.socdm.com/sdk/js/adg-script-loader.js?id={広告枠ID}&targetID=adg_{広告枠ID}&displayid=1&adType=SP&async=false&tagver=2.0.0&advertising_id={URLエンコード済みのAdvertising ID}&appbundle={URLエンコード済みのパッケージ名}"></script>
```

{〜}が置換部分となります。  
value部分はURLエンコードを行って下さい。  
**AdvertisingIDについては、端末側でオプトアウトされている場合は付与しないようにご注意ください。**

### ネイティブアプリとWebページ間での実装例

生成したタグを含むHTMLを表示します。

#### Webサイト側

各ネイティブアプリからパラメータを受け取り、広告タグを生成する関数を定義します。

```js
window.setParamsForiOSApp = function(idfa , bundleid) {
	// iOSApp用タグ埋め込みを行う
}
window.setParamsForAndroidApp = function(aaid , package) {
	// AndroidApp用タグ埋め込みを行う
}
```

#### iOSアプリ側

- IDFAはidfaとして、Bundle IDはbundleとして取得済みとします
- オプトアウト時はidfaとして空文字をセットすることとします

```objective-c
NSString *js =
    [NSString stringWithFormat:@"setParamsForiOSApp('%@', '%@');", idfa, bundle];
[webView stringByEvaluatingJavaScriptFromString:js];
```

#### Androidアプリ側

- Advertisig IDはaaidとして、Package NameはpackageNameとして取得済みとする
- ページの読み込みが終わったタイミングでjavascriptを呼び出して下さい
- オプトアウト時はaaidとして空文字をセットすることとする

```java
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.KITKAT) {
    webView.evaluateJavascript("window.setParamsForAndroidApp('" + aaid + "','" + packageName + "');", null);
} else {
    webView.loadUrl("javascript: window.setParamsForAndroidApp('" + aaid + "','" + packageName + "');");
}
```

#### タグの埋め込み例

```html
<div id="adg_area"></div>
<script>
/*
idfa : iOSの場合この変数にidfaがセットされているとする（オプトアウト時除く）
aaid : Androidの場合この変数にAdvertising IDがセットされているとする（オプトアウト時除く）
appbundle : 実際にはこの変数にBundle IDかPackage Nameがセットされているとする。
*/
(function() {
    var div = document.getElementById("adg_area");
    var script = document.createElement('script');
    script.type = 'text/javascript';

    // scriptのsrcにセットするテキストは実際に管理画面から取得されるタグのsrcと合わせてください。ただし、asyncは必ずtrueにしてください。
    var srcText ='https://i.socdm.com/sdk/js/adg-script-loader.js?id=48547&targetID=adg_48547&displayid=1&adType=SP&async=true&tagver=2.0.0';
    if(idfa.length > 0){
        srcText += '&idfa=' + idfa;
    }
    else if(aaid.length > 0){
        srcText += '&advertising_id=' + aaid;
    }
    if(appbundle.length > 0){
        srcText += '&appbundle=' + appbundle;
    }
    script.src =srcText;
    if(div != null){
        div.appendChild(script);
    }
})();
</script>
```

### 各種パラメータの取得

各種パラメータの取得については公式リファレンスなどをご参照ください。

#### iOS

##### IDFA取得

AppTrackingTransparency.framework(*1) および、AdSupport.framework(*2) を追加する必要があります。

> (*1)iOS14以降で有効なIDFAが取得可能であるか判定するために必要です。
> (*2)IDFAの取得のために必要です。

iOS14以降ではIDFAに関する仕様変更がおこなわれております。
仕様に関する概要につきましては、Apple社から [ユーザーのプライバシーとデータの使用](https://developer.apple.com/jp/app-store/user-privacy-and-data-use/) にてご案内があります。

また、下記で後述しているサンプルコードでは、
`ATTrackingManagerAuthorizationStatusAuthorized` および `ATTrackingManagerAuthorizationStatusNotDetermined` のステータスにて、IDFAを取得するように記述しております。
iOS14の本来の仕様では、 `ATTrackingManagerAuthorizationStatusAuthorized` でのみ有効なIDFAが取得可能ですが、
IDFAの取得に関する条件の緩和措置が2020年の期間はおこなわれており、
`ATTrackingManagerAuthorizationStatusNotDetermined` のステータスでも2020年中はIDFAの取得が可能となっているため、その緩和措置の考慮した実装にしております。

IDFA取得に関する延期措置については [Details for app privacy questions now available](https://developer.apple.com/news/?id=hx9s63c5) をご参照ください。

```objective-c
// IDFAを取得するためのサンプルコード
#import <AppTrackingTransparency/ATTrackingManager.h>
#import <AdSupport/AdSupport.h>

~~省略~~

NSString *idfa = @"";
if (@available(iOS 14, *)) {
    // iOS14以降ではAppTrackingTransparencyを利用してIDFA取得に関する判定をする
    switch (ATTrackingManager.trackingAuthorizationStatus) {
        case ATTrackingManagerAuthorizationStatusAuthorized:
            // IDFAの取得がユーザーにより許可されている
            idfa = [ASIdentifierManager sharedManager].advertisingIdentifier.UUIDString;
            break;
        case ATTrackingManagerAuthorizationStatusDenied:
            // IDFAの取得がユーザーにより拒否されている
            break;
        case ATTrackingManagerAuthorizationStatusRestricted:
            // IDFAの取得がユーザーの設定により制限されている
            break;
        case ATTrackingManagerAuthorizationStatusNotDetermined:
            // IDFAの取得に関するリクエストをまだユーザーが受け取っていない
            idfa = [ASIdentifierManager sharedManager].advertisingIdentifier.UUIDString;
            /**
             このステータスで有効なIDFAが取得できるのは2020年中までの想定です
             2021年以降は無効なIDFAが含まれてしまう可能性があることをご了承ください
             */
            break;
        default:
            break;
    }
} else {
    // iOS13以前ではAppTrackingTransparencyを利用せずIDFA取得に関する判定をする
    if ([ASIdentifierManager sharedManager].isAdvertisingTrackingEnabled) {
        idfa = [ASIdentifierManager sharedManager].advertisingIdentifier.UUIDString;
    }
}
```

- [AppTrackingTransparency](https://developer.apple.com/documentation/apptrackingtransparency)
- [ASIdentifierManager](https://developer.apple.com/reference/adsupport/asidentifiermanager)

##### Bundle ID取得

```objective-c
// Bundle IDを取得するためのサンプルコード
NSString *app_bundle = [NSBundle mainBundle].bundleIdentifier;
```

- [NSBundle bundleIdentifier](https://developer.apple.com/reference/foundation/nsbundle/1418023-bundleidentifier?language=objc)

#### Android

##### Google Advertising ID取得

Google Play Servicesを追加する必要があります。

```java
// Google Advertising IDを取得するためのサンプルコード
(new Thread(new Runnable() {
    @Override
    public void run() {
        try {
            Info adInfo = AdvertisingIdClient.getAdvertisingIdInfo(ct);
            if (!adInfo.isLimitAdTrackingEnabled() && adInfo.getId().length() > 0) {
                String adID = adInfo.getId();
            }
	} catch (IOException | IllegalStateException | NullPointerException | GooglePlayServicesRepairableException | GooglePlayServicesNotAvailableException e) {
	         //Error occurred            
        }
    }
})).start();
```

- [AdvertisingIdClient](https://developers.google.com/android/reference/com/google/android/gms/ads/identifier/AdvertisingIdClient)

##### パッケージ名取得

```java
// パッケージ名を取得するためのサンプルコード
String packageName = context.getPackageName();
```

- [getPackageName](https://developer.android.com/reference/android/content/Context.html#getPackageName())
