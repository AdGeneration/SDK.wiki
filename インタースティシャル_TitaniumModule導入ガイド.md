[最新ReleaseNote](https://github.com/AdGeneration/sdk/wiki/TitaniumModule_ReleaseNote)

Titanium Mobileでの開発に必要な環境がインストールされていることを前提としています。

- 対象Titanium SDKバージョン：3.5〜
- 対象iOSバージョン 7.1〜 （iOS9については [iOS9対応](https://github.com/AdGeneration/sdk/wiki/iOSSDK導入ガイド#5ios9対応) をご参照ください）
- 対象Androidバージョン：2.3.3〜

※ 画面を回転する場合はinitInterADGが必要となります。

## 導入手順

使用するモジュールは個別でお渡ししております。  
サポートまでお問い合わせください。

### モジュールの用意

広告表示に必要なモジュールのダウンロードと配置を行います。

ADG_AndroidSDKフォルダにあるADG-x.x.x.jarを移動します。  
移動先はADG_TitaniumPluginフォルダ内のlibフォルダとなります（フォルダ作成位置は下記参照）。  
※ x.x.xにはAndroidSDKのバージョン番号が入ります（例：2.0.0）

```
・modules
└・Android
  └・com.socdm.d.adgeneration.plugin.ti.adgni
    └・X.X.X
      └・lib
```

※ X.X.XにはTitaniumモジュールのバージョンを示す数値が入ります（例：2.0.0）。

下記のフォルダにあるADG-Resources.bundleをプロジェクトのResources/iphoneフォルダに置いてください。

```
・modules
└・iphone
  └・com.socdm.d.adgeneration.plugin.ti.adgni
    └・X.X.X
      └・assets
```

※ X.X.XにはTitaniumモジュールのバージョンを示す数値が入ります（例：2.0.0）。

次に、iphoneとandroidの二つのフォルダの配下にある  com.socdm.d.adgeneration.plugin.ti.adgniフォルダを移動します。  
移動先は、Titaniumのモジュールインストール用フォルダのiphoneとandroidフォルダです。  
Titaniumのモジュールインストール用フォルダはデフォルト環境であれば以下の通りです。

**Windows**

```
c:\Users\username\AppData\Roaming\Titanium\modules
```

**Mac**

```
/Users/username/Library/Application Support/Titanium/modules
```

※ androidフォルダ／iphoneフォルダがmodulesの配下にない場合は新規作成してください。

### モジュールのプロジェクトへの取り込み

取り込むモジュールを導入先プロジェクトのtiapp.xmlに指定します（&lt;modules&gt;〜&lt;/modules&gt;）。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ti:app xmlns:ti="http://ti.appcelerator.org">
    <modules>
        <module platform="iphone">com.socdm.d.adgeneration.plugin.ti.adgni</module>
        <module platform="android">com.socdm.d.adgeneration.plugin.ti.adgni</module>
    </modules>
</ti:app>
```

※最新のTitanium Studioを使っている場合、tiapp.xmlをダブルクリックするとGUI上で追加できます。

また、Androidを対象とする場合、機種による表示の崩れを防ぐために以下もtiapp.xmlに追加して下さい。

```xml
<android xmlns:android="http://schemas.android.com/apk/res/android">
    <manifest>
       <supports-screens android:anyDensity="false" />
    </manifest>
</android>
```

※こちらは自分で記述（コピーアンドペースト）する必要があります。

### 広告表示の実装

**モジュールの読み込み**

```js
var adgni = require('com.socdm.d.adgeneration.plugin.ti.adgni');
```

**createViewメソッドの呼び出し**

```js
var adgview = adgni.createView({
  iosInterLocationId:"18031",
  aosInterLocationId:"18031",
  backgroundType:2,
  closeButtonType:2,
  span:0,
  isPercentage:0,
  isPreventAccidentClick:0
});
```

パラメータは以下の通りです。

* iosLocationId

  管理画面から発行されたiOSアプリ向けのIDを設定します。  
  "18031"を設定すると掲載イメージが確認できます。（テストIDですのでそのままリリースしないようにしてください）

* aosLocationId

  管理画面から発行されたAndroidアプリ向けのIDを設定します。  
  "18031"を設定すると掲載イメージが確認できます。（テストIDですのでそのままリリースしないようにしてください）

* backgroundType

  背景を切り替える場合、この番号を指定します。  
  [デザイン一覧](https://github.com/AdGeneration/sdk/wiki/インタースティシャル_デフォルトパーツ)

* closeButtonType

  閉じるボタンを切り替える場合、この番号を指定します。
  [デザイン一覧（背景と同ページ）](https://github.com/AdGeneration/sdk/wiki/インタースティシャル_デフォルトパーツ)

* span

  表示間隔です。  
  たとえば2を指定した場合、広告の表示は3回に1回（表示間隔が2）となります。

* isPercentage

  この値に1を指定した場合、Spanがパーセンテージとして扱われます。  
  （デフォルトは0：無効）

  たとえば、IsPercentageを1にしてSpanを50にした場合、50%の確率で広告の表示が行われます。

* isPreventAccidentClick

  1を指定した場合、広告をタップした際にブラウザへ遷移するかどうかの確認アラートを表示します。
  （デフォルトは0：無効）

### 広告表示サンプルコード

* Windowの生成〜広告のaddまで。
* Titanium Classicでの開発を前提としたコード例です。  
  Alloyで開発する場合も広告表示の手順そのものに変更はありません。

```js
var win = Ti.UI.createWindow({
    title:'Window',
    backgroundColor:'white'
});
win.open();

var adgni = require('com.socdm.d.adgeneration.plugin.ti.adgni');

var adgview = adgni.createView({
  iosInterLocationId:"18031",
  aosInterLocationId:"18031",
  backgroundType:2,
  closeButtonType:2,
  span:0,
  isPercentage:0,
  isPreventAccidentClick:0
});

win.add(adgview);

adgview.initInterADG();
adgview.showInterADG();
```

### 用意されたメソッド

以下のメソッドが用意されています。

* initInterADG

  広告の生成時に呼び出します。

* finishInterADG

  広告の終了時に呼び出します。

* showInterADG

  広告の表示を行います。
  loadInterADGが呼ばれていないときは合わせてロードも行います。

* loadInterADG

  広告のロードのみを行います。
  表示のためにはshowInterADGの呼び出しが必要です。

* dismissInterADG

  表示されている広告を閉じます。

### イベントの受け取り

  以下のイベントの受け取りが可能です。

* ADGReceiveAd

  広告を受信したとき

* ADGFailedToReceiveAd

  広告の受信に失敗したとき

* ADGInterstitialClose

  広告を閉じたとき

### イベント受け取りコード例

```js
adgview.addEventListener('ADGReceiveAd', function(e){
    Ti.API.info(e.message);
});
adgview.addEventListener('ADGFailedToReceiveAd', function(e){
    Ti.API.info(e.message);
});
adgview.addEventListener('ADGInterstitialClose', function(e){
    Ti.API.info(e.message);
});
```

### Google Play Servicesの設定

Google Advertising IDを利用することにより収益の向上が見込まれます。  
Google Advertising IDを利用するにはAndroid Studio上でのGoogle Play Servicesの導入が必須となります。

1. Android SDK ManagerにてGoogle Play Servicesをinstallする。  
  SDK Managerの起動方法は以下の通りです。  
　　Android Studio：「Tools」→「Android」→「SDK Manager」  
　　Windows：AndroidSDKのディレクトリ配下のSDKManager.exe  
　　Mac：ターミナルにてAndroidSDKディレクトリ/tools配下に行き、android sdkを実行

2. 以下のファイルを、ADGモジュールのlibフォルダに置く（ADG-x.x.x.jarと同じ場所）。

  ```
  <android-sdk-home>/extras/google/google_play_services/libproject/google-play-services_lib/libs/google-play-services.jar
  ```

3. アプリのプロジェクトに、以下の階層でフォルダを作る。

  ```
  platform/android/res/values
  ```

4. 上記valuesフォルダに、以下のファイルを置く。

  ```
  <android-sdk-home>/extras/google/google_play_services/libproject/google-play-services_lib/res/values/version.xml
  ```

5. ADGモジュールフォルダのtimodule.xmlの&lt;application&gt;〜&lt;/application&gt;の間に以下を追加する。

  ```xml
  <meta-data android:name="com.google.android.gms.version" android:value="@integer/google_play_services_version" />
  ```
