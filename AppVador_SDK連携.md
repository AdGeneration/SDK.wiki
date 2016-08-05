## SDK連携にあたっての共通作業
アドネットワークのSDKと連携するための注意事項や共通して行って頂く必要がある作業がございます。各アドネットワークのSDKを導入する前に以下をご確認ください。

[アドネットワークのSDKと連携する際の注意事項及び共通手順](./アドネットワークのSDKと連携する際の注意事項及び共通手順.md)

## SDKの追加

「AppVador（動画広告) SDK」　以下よりダウンロードしてください。

 - iOS版　
  - [AppVadorSDK.framework ver3.0.8](https://github.com/appvador/AppVadorSample-3.0-iOS/blob/master/SDK/AppVadorSDK.framework.3.08.zip?raw=true)
 - Android版
  - [AppVadorSDK-x.x.jar ver3.0.5](https://github.com/appvador/AppVadorSample-3.0-Android/blob/4ff4da1d12f57f0b7e6b05e3e87c13322d4093c4/SDK/AppVadorSDK-3.05.jar?raw=true)

## AppVador詳細

## iOS

### 対応iOSバージョン

- 6.1〜

### 必要なframework

- CoreTelephony
- AdSupport
- AvFoundation
- CoreMedia

### 無効なプロパティ

-  adScale
-  preventAccidentClick

### 無効なdelegate

- ADGManagerViewControllerOpenUrl

### テスト用ID

- 横300 x 縦250：26812
- インタースティシャル：26811

テスト広告の表示に使用するAdGenrationの広告枠IDです。  
このIDをセットしたままアプリをリリースしないようご注意ください。

## Android

### 対応AndroidOSバージョン

- 4.0〜

### 必要な設定

ハードウェアアクセラレーションが有効になっている必要があります。

### 必要なpermission

```
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
```
### 必要なActivity

```
<activity android:name="com.appvador.ads.FullscreenActivity" android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize" />
```
### 必要なProguard設定

```
-keepclassmembers class com.appvador.** { public *; }
-keep public class com.appvador.**
```

### 無効なプロパティ

-  adScale
-  preventAccidentClick

### テスト用ID

- 横300 x 縦250：26805
- インタースティシャル：26803

テスト広告の表示に使用するAdGenrationの広告枠IDです。  
このIDをセットしたままアプリをリリースしないようご注意ください。
