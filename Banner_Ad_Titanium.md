# Titanium Module Getting Started / バナー広告

## はじめに

Titanium Mobileでの開発に必要な環境がインストールされていることを前提としています。  

### 対応バージョン

|platform|version|
|----|----|
|Titanium SDK|3.5|
|iOS|7.1+|
|Android|2.3.3+|

### 導入の流れ

1. プロジェクトにモジュールを追加します  
↓  
2. Google Play Servicesの設定を行います    
↓  
3. 例を参考に広告表示の実装を行います  

## 1. プロジェクトにモジュールを追加する

使用するモジュールは個別でお渡ししております。  
サポートまでお問い合わせください。

ADG_AndroidSDKフォルダにあるADG-x.x.x.jarを移動します。  
移動先はADG_TitaniumPluginフォルダ内のlibフォルダとなります（フォルダ作成位置は下記参照）。  
※ x.x.xにはAndroidSDKのバージョン番号が入ります（例：1.1.0）

```
・modules
└・Android
  └・com.socdm.d.adgeneration.plugin.ti.adgni
    └・X.X.X
      └・lib
```

※ X.X.XにはTitaniumモジュールのバージョンを示す数値が入ります（例：1.1.0）。

Titanium用モジュールをプロジェクトに配置します。  
modulesフォルダ内の構成は以下のようになります。

```
・modules
├・android
│ └・com.socdm.d.adgeneration.plugin.ti.adgni
│   └・X.X.X
│     ├ androidmodule.jar
│     ├・documentation
│     │ └ index.html
│     ├・example
│     │ └ app.js
│     ├・lib
│     │ └ ADG-x.x.x.jar
│     ├・libs
│     │ ├・x86
│     │ │ └ libcom.socdm.d.adgeneration.plugin.ti.adgni.so
│     │ ├・armeabi
│     │ │ └ libcom.socdm.d.adgeneration.plugin.ti.adgni.so
│     │ └・armeabi-v7a
│     │   └ libcom.socdm.d.adgeneration.plugin.ti.adgni.so
│     ├ LICENSE
│     ├ manifest
│     ├・platform
│     └ timodule.xml
└・iphone
　└・com.socdm.d.adgeneration.plugin.ti.adgni
　　└・X.X.X
          ├ libcom.socdm.d.adgeneration.plugin.ti.adgni.a
          ├ manifest
          ├ module.xcconfig
          ├ LICENSE
          ├・assets
          │  └ ADG-Resources.bundle
          ├・platform
          │  └ ADG.framework
          └・documentation
             └ index.html
```

次に、iphoneとandroidの二つのフォルダの配下にある  
com.socdm.d.adgeneration.plugin.ti.adgniフォルダを移動します。  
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


## 2. Google Play Servicesを設定する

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

## 3. 広告表示を実装する

**モジュールの読み込み**

```js
var adgni = require('com.socdm.d.adgeneration.plugin.ti.adgni');
```

**createViewメソッドの呼び出し**

戻りとして生成されたViewをWindowにaddすれば、広告が表示されます。

```js
var adgview = adgni.createView({
    iosLocationId:"10723",
    aosLocationId:"10724",
    width:320,
    height:50,
    top:0,
    left:0,
    adtype:"SP"
});
```

パラメータは以下の通りです。

* iosLocationId

  管理画面から発行されたiOSアプリ向けの枠IDを設定します。  
  "10723"を設定すると掲載イメージが確認できます。  
  iOS向けに書き出さない場合は指定無しで問題ありません。  

* aosLocationId

  管理画面から発行されたAndroidアプリ向けの枠IDを設定します。  
  "10724"を設定すると掲載イメージが確認できます。  
  Android向けに書き出さない場合は指定無しで問題ありません。  

* width

  広告の横幅を指定します。

* height

  広告の縦幅を指定します。

* top

  上端基準で見た広告のy座標です。

* bottom

  下端基準で見た広告のy座標です。  
  広告をページの最下部に設置したい場合はtopを指定せず、bottomに0を指定します。

* left

  広告のx座標です。

* adtype

  広告のサイズを指定します。  
  管理画面での広告枠の設定に合わせて下さい。  
  SP、LARGE、RECT、TABLET、FREEのいずれかの値となります。  
  （SP:320x50、LARGE：320x100、RECT：300x250、TABLET:728×90）

  FREEを指定した場合はwidthとheightを設定してください。

  Android（iOS非対応）のアイコン型広告で個数指定した場合  

  - テキストあり：width 80 × 個数 ／ height 80
  - テキストなし：width 57 × 個数 ／ height 57

**画面切り替え時の広告動作再開**

```js
win.addEventListener('focus',function(e){
  adgview.resumeADG();
});
```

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
    iosLocationId:"10723",
    aosLocationId:"10724",
    width:320,
    height:0,
    top:200,
    left:0,
    adtype:"SP"
});

win.addEventListener('focus',function(e){
  adgview.resumeADG();
});

win.add(adgview);
```

### 広告Viewに用意されたメソッド

以下のメソッドが用意されています。

* finishADG

  広告の終了時に呼び出す。

* pauseADG

  広告の更新を一時停止する。

* resumeADG

  広告の更新の一時停止を解除する。

* hideADG

  広告を非表示とする。

* showADG

  広告の非表示を解除する。

### イベントの受け取り

以下のイベントの受け取りが可能です。

* ADGReceiveAd

  広告の受信イベント

* ADGFailedToReceiveAd

  広告の受信失敗時メソッド

* ADGBrowserShow

  アプリ内プラウザ表示時

* ADGBrowserClose

  アプリ内ブラウザ表示終了時

* ADGVideoShow

  アプリ内ビデオ画面表示時

* ADGVideoDisappear

  アプリ内ビデオ画面非表示時

### イベント受け取りコード例

```js
adgview.addEventListener('ADGReceiveAd', function(e){
    Ti.API.info(e.message);
});
adgview.addEventListener('ADGFailedToReceiveAd', function(e){
    Ti.API.info(e.message);
});
adgview.addEventListener('ADGBrowserShow', function(e){
    Ti.API.info(e.message);
});
adgview.addEventListener('ADGBrowserClose', function(e){
    Ti.API.info(e.message);
});
adgview.addEventListener('ADGVideoShow', function(e){
    Ti.API.info(e.message);
});
adgview.addEventListener('ADGVideoDisappear', function(e){
    Ti.API.info(e.message);
});
```
