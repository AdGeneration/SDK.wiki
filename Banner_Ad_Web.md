# Web Getting Started / バナー広告

## 1. 配置方法

表示されたアドタグをページ内の広告を表示したい位置に貼り付けて下さい。

```html
<script src="//i.socdm.com/sdk/js/adg-script-loader.js?id={広告枠ID}&targetID=targetID&displayid=1&adType=SP&async=false&tagver=2.0.0"></script>
```

※"{広告枠ID}"は管理画面で発行されたIDに置き換えてからご使用ください。  
※審査完了前に広告の掲載イメージをご確認頂く際は、"広告枠ID"を"10722"としてご使用下さい。  

## 2. パラメータについて

scriptタグのパラメータに設定可能な値は以下のようになります。  

**targetID**  

こちらで設定頂いたIDが広告枠のコンテナ(divタグ)のIDになります。  
同じ広告枠IDを使用して複数の広告を設置したい場合や、広告枠コンテナのIDをCSS等でご利用になられたい場合にご利用下さい。  

targetIDが指定されていない場合、広告枠のIDはSDK内で自動的に設定されます。  

## 3. ネイティブアプリでのターゲティング方法

iOSアプリケーション / AndroidアプリケーションのWebViewでの実装時にも各種パラメータを付与することでターゲティング広告の配信が可能です。  

iOSの場合はIDFAとBundle ID、Androidの場合はGoogle Advertising IDとパッケージ名を付与することで、収益の向上が見込まれます。

### タグ仕様

**{〜}が置換部分となります。**

#### 管理画面から取得できる通常のタグ

```html
<script src="//i.socdm.com/sdk/js/adg-script-loader.js?id={広告枠ID}&targetID=adg_{広告枠ID}&displayid=1&adType=SP&async=false&tagver=2.0.0"></script>
```

#### iOSでIDFA / Bundle IDを付与するタグ

**idfaとappbundleというパラメータが追加されます。**

```html
<script src="//i.socdm.com/sdk/js/adg-script-loader.js?id={広告枠ID}&targetID=adg_{広告枠ID}&displayid=1&adType=SP&async=false&tagver=2.0.0&idfa={URLエンコード済みのIDFA}&appbundle={URLエンコード済みのBundle ID}"></script>
```

#### AndroidでAdvertising ID / パッケージ名を付与するタグ

```html
<script src="//i.socdm.com/sdk/js/adg-script-loader.js?id={広告枠ID}&targetID=adg_{広告枠ID}&displayid=1&adType=SP&async=false&tagver=2.0.0&advertising_id={URLエンコード済みのAdvertising ID}&appbundle={URLエンコード済みのパッケージ名}"></script>
```

### 参考

各種パラメータの取得については公式リファレンスなどをご参照ください。

- iOS
	- IDFA取得
		- [https://developer.apple.com/reference/adsupport/asidentifiermanager](https://developer.apple.com/reference/adsupport/asidentifiermanager)
	- Bundle ID取得
		- [https://developer.apple.com/reference/foundation/nsbundle/1418023-bundleidentifier?language=objc](https://developer.apple.com/reference/foundation/nsbundle/1418023-bundleidentifier?language=objc)
- Android
	- Google Advertising ID
		- [https://developers.google.com/android/reference/com/google/android/gms/ads/identifier/AdvertisingIdClient](https://developers.google.com/android/reference/com/google/android/gms/ads/identifier/AdvertisingIdClient)
	- パッケージ名
		- [https://developer.android.com/reference/android/content/Context.html#getPackageName()](https://developer.android.com/reference/android/content/Context.html#getPackageName())
