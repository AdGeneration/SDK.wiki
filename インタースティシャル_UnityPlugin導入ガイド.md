[最新ReleaseNote](https://github.com/AdGeneration/sdk/wiki/UnityPlugin_ReleaseNote)

Unityでの開発に必要な環境がインストールされていることを前提としています。  

- 検証Unityバージョン：4.6.2f1
- 対象iOSバージョン：6.0〜（iOS9については [iOS9対応](https://github.com/AdGeneration/sdk/wiki/iOSSDK導入ガイド#5ios9対応) をご参照ください）  
- 対象Androidバージョン：2.3.1〜

## 導入手順

### Packageファイルのインポート

広告表示の対象とするプロジェクトに必要なファイルをインポートします。

* 下記URLにてファイルをダウンロードする。
	[https://github.com/AdGeneration/sdk/archive/master.zip](https://github.com/AdGeneration/sdk/archive/master.zip)
* ADG_UnityPluginフォルダの中のadg_for_unity.unitypackageをUnityでインポートする。

※ 同名のファイルが存在する場合は上書きされます。

### AndroidSDK設置

ダウンロードしたADG_AndroidSDKフォルダの中に入っているADG-x.x.x.jarを、UnityプロジェクトのAndroidフォルダ（adgni.jarと同階層）に置いてください。

※x.x.xにはAndroid向けSDKのバージョン番号が含まれます。  
※ファイルは最新版のみ置いてください。

### パラメータ設定

ADGUnitySDKクラスに各パラメータを設定してください。

```csharp
ADGUnitySDK.IOSInterLocationID = "18031";
ADGUnitySDK.AndroidInterLocationID = "18031";
ADGUnitySDK.BackgroundType = 3;
ADGUnitySDK.CloseButtonType = 3;
ADGUnitySDK.Span = 2;
ADGUnitySDK.IsPercentage = false;
ADGUnitySDK.IsPreventAccidentClick = false;
ADGUnitySDK.MessageObjName = "MainCamera";
```

* IOSInterLocationID

  管理画面から発行されたiOSアプリ向けのIDを設定します。
  "18031"を設定すると掲載イメージが確認できます。（テストIDですのでそのままリリースしないようにしてください）

* AndroidInterLocationID

  管理画面から発行されたAndroidアプリ向けのIDを設定します。
  "18031"を設定すると掲載イメージが確認できます。（テストIDですのでそのままリリースしないようにしてください）

* BackgroundType / CloseButtonType

  背景並びに閉じるボタンを切り替える場合、これらの番号を指定します。

  ・デザイン一覧[https://github.com/AdGeneration/sdk/wiki/インタースティシャル_デフォルトパーツ](https://github.com/AdGeneration/sdk/wiki/インタースティシャル_デフォルトパーツ)

* Span

  表示間隔です。
  たとえば2を指定した場合、広告の表示は3回に1回（表示間隔が2）となります。

* IsPercentage

  この値にtrueを指定した場合、Spanがパーセンテージとして扱われます。
  たとえば、IsPercentageをtrueにしてSpanを50にした場合、50%の確率で広告の表示が行われます。

* IsPreventAccidentClick

  trueを指定した場合、広告をタップした際にブラウザへ遷移するかどうかの確認アラートを表示します。

### iOS固有の設定

iOSアプリでは書き出し後、Xcodeにて以下が必要です。

ダウンロードしたADG_iOSSDKフォルダの中に入っているADG.framework、並びに、ADG.framework/ResourcesにあるADG-Resources.bundleをXcodeにて追加してください。

また、下記のFrameworkを追加もしてください。

* AdSupport.framework
* CoreTelephony.framework
* Security.framework
* SystemConfiguration.framework
* QuartzCore.framework
* CoreGraphics.framework
* MediaPlayer.framework

**AdSupport.frameworkは追加時に必ずoptionalを選択するようにしてください。  
FrameworkによってはUnityからの書き出し時に追加済みのものもあります。**

### Unity5でのARCについて

Unity5でiOS Pluginを導入した場合はXcodeにて下記設定が必要となります（ARCをOFFとするため）。

* TARGETSを選択
* Build Phasesを選択
* Compile Sourcesを選択
* ADGNI.mmを選択しCompiler Flagsに-fno-objc-arcを設定する。

### AndroidManifest.xmlの変更

導入している他のプラグインがAndroidManifest.xmlを含む場合、以下の内容を手動で追記ください。
（以下の内容以外はアプリの設定に合わせて自由にカスタマイズしてください）

```xml
<meta-data android:name="unityplayer.ForwardNativeEventsToDalvik" android:value="true" />
```

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

### Google Play Servicesの設定

Google Advertising IDを利用することにより収益の向上が見込まれます。  
Google Advertising IDを利用するにはAndroid Studio上でのGoogle Play Servicesの導入が必須となります。

導入方法は下記リンク先をご参照ください。  
[Google Play Servicesの設定](https://github.com/AdGeneration/sdk/wiki/AndroidSDK%E5%B0%8E%E5%85%A5%E3%82%AC%E3%82%A4%E3%83%89#4-google-play-services%E3%81%AE%E8%A8%AD%E5%AE%9A)


### メソッド

```csharp
ADGUnitySDK.initInterADG();
```

インタースティシャル広告オブジェクトの作成を行います。

```csharp
ADGUnitySDK.loadInterADG();
```

インタースティシャル広告のロードを行います。

```csharp
ADGUnitySDK.showInterADG();
```

インタースティシャル広告の表示を行います。
loadInterADGを呼ばずに本メソッドを呼んだ場合は同時にロードも行われます。

```csharp
ADGUnitySDK.dismissInterADG();
```

表示されているインタースティシャル広告を閉じます。

```csharp
ADGUnitySDK.canCallADG();
```

init処理が正常に完了しているかどうかをtrue/falseで返します。
falseの場合、ADGUnitySDKクラスへのメソッド呼び出しは無効となります。

### メッセージの受け取り

MESSAGEOBJNAMEにGameObject名を指定した場合、イベント発生時に以下のメソッドが呼び出されます。

* 広告受信時

  ```csharp
  void ADGReceiveAd(string msg){
      //広告受信時の処理を記述する
  }
  ```

* 広告受信失敗時

  ```csharp
  void ADGFailedToReceiveAd(string msg){
      //広告受信失敗時の処理を記述する
  }
  ```

* 広告を閉じたとき（広告が開かれなかったとき）

  ```csharp
  void ADGInterstitialClose(string msg){
      //広告が閉じられたときの処理を記述する
  }
  ```
