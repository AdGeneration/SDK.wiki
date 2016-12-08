[最新ReleaseNote](https://github.com/AdGeneration/sdk/wiki/UnityPlugin_ReleaseNote)

Unityでの開発に必要な環境がインストールされていることを前提としています。  

- 対象Unityバージョン：3.5〜
- 対象iOSバージョン：6.0〜（iOS9については "iOS9対応":https://github.com/AdGeneration/sdk/wiki/iOSSDK導入ガイド#5ios9対応 をご参照ください）
  対象Androidバージョン：2.2〜

## 導入手順

### Packageファイルのインポート

広告表示の対象とするプロジェクトに必要なファイルをインポートします。

下記URLにてファイルをダウンロードする。  
[https://github.com/AdGeneration/sdk/archive/master.zip](https://github.com/AdGeneration/sdk/archive/master.zip)

ADG_UnityPluginフォルダの中のadg_for_unity.unitypackageをUnityでインポートする。

Assets配下に以下の構成でファイルが格納されます。

```
・plugins
├ ADGUnitySDK.cs
├ ADGMonoBehaviour.cs
├・Android
│├adgni.jar
│└AndroidManifest.xml
└・iOS
　└ADGNI.mm
```

※ 同名のファイルが存在する場合は上書きされます。

### AndroidSDK設置

ダウンロードしたADG_AndroidSDKフォルダの中に入っているADG-x.x.x.jarを、UnityプロジェクトのAndroidフォルダ（adgni.jarと同階層）に置いてください。

※x.x.xにはAndroid向けSDKのバージョン番号が含まれます。
※ファイルは最新版のみ置いてください。

### パラメータ設定

ADGUnitySDKクラスに各パラメータを設定してください。

```csharp
ADGUnitySDK.IOSLocationID = "10723";
ADGUnitySDK.AndroidLocationID = "10724";
ADGUnitySDK.AdType = "SP";
ADGUnitySDK.X = 0;
ADGUnitySDK.Y = 0;
ADGUnitySDK.Horizontal = "CENTER";
ADGUnitySDK.Vertical = "TOP";
ADGUnitySDK.Margin = new int[]{0,10,0,0};
ADGUnitySDK.MessageObjName = "MainCamera";
```

* IOSLocationID

  管理画面から発行されたiOSアプリ向けのIDを設定します。  
  "10723"を設定すると掲載イメージが確認できます。

* AndroidLocationID

  管理画面から発行されたAndroidアプリ向けのIDを設定します。  
  "10724"を設定すると掲載イメージが確認できます。

* AdType

  広告のサイズを指定します。  
  管理画面での広告枠の設定に合わせて下さい。  
  SP、LARGE、RECT、TABLET、FREEのいずれかの値となります。  
  （SP:320x50、LARGE：320x100、RECT：300x250、TABLET：728×90）

  Android（iOS非対応）のアイコン型広告で個数を指定する場合はFREEとし、WidthとHeightの指定が必要となります。

* X

  広告のx座標です。iOSのみ有効です。  
  単位はiOSにおける座標系に従います。

* Y

  広告のy座標です。iOSのみ有効です。  
  単位はiOSにおける座標系に従います。

* IsIOSEasyPosition

  iOSにおいてHorizontal、Verticalでの位置指定を行う場合はこれにtrueを設定してください。  
  ※iOSのHorizontal、Verticalによる位置指定は「現在の画面向き」での指定のため、回転の際に自動で調整はされません。

* Horizontal

  広告の横位置です。  
  LEFT、CENTER、RIGHTのいずれかの値となります。  
  IsIOSEasyPositionを設定しない場合はAndroidのみ有効です。

* Vertical

  広告の縦位置です。  
  AndroidではTOP、BOTTOMのいずれかの値となります。iOSではCENTERも設定可能です。  
  IsIOSEasyPositionを設定しない場合はAndroidのみ有効です。

* Scale

  広告の表示倍率です（1.0：等倍）。  
  表示領域自体はAdTypeで指定した値となります。

* MessageObjName

  イベント発生時にメッセージを受け取るGameObject名を指定します。  
  メッセージを受け取らない場合は空のままにしておいてください。

* Margin

  広告に余白をpx値で指定します。Androidのみ有効です。  
  配列に左、上、右、下の順で格納してください。

  ※縦横ともに「広告幅＋余白」が画面幅よりも大きいと表示の崩れが発生します。ご注意ください。

* Width/Height

  AdTypeにFREEを指定した場合は設定してください。

  Android（iOS非対応）のアイコン型広告で個数指定した場合  
  ・テキストあり：Width 80 × 個数 ／ Height 80  
  ・テキストなし：Width 57 × 個数 ／ Height 57  

### iOS固有の設定

iOSアプリでは書き出し後、Xcodeにて以下が必要です。

ダウンロードしたADG_iOSSDKフォルダの中に入っているADG.frameworkをXcodeにて追加してください。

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

※ Unityでの開発の場合はGoogle Play Games plugin for Unityを用いる方法でも可能です。
[Google Play Games plugin for Unity](https://github.com/playgameservices/play-games-plugin-for-unity)

### 広告の表示と終了

ADGUnitySDKクラスのinitADGメソッドを呼び出すと広告の表示が行われます。
本メソッドを一回呼べば全画面に広告が表示されます。
本メソッドは一度しか呼ばないようにしてください。

```csharp
ADGUnitySDK.initADG();
```

アプリの終了時にはfinishADGメソッドを呼ぶ必要があります。
アプリ終了時以外には呼び出さないでください。

```csharp
ADGUnitySDK.finishADG();
```

広告の表示確認は必ず実機で行ってください。

### その他メソッド

* canCallADG

  init処理が正常に完了しているかどうかをtrue/falseで返します。  
  falseの場合、ADGUnitySDKクラスへのメソッド呼び出しは無効となります。

  ```csharp
  ADGUnitySDK.canCallADG();
  ```

* loadADG

  広告のロードを行います。

  ```csharp
  ADGUnitySDK.loadADG();
  ```

* pauseADG

  広告の更新を一時停止する。

  ```csharp
  ADGUnitySDK.pauseADG();
  ```

* resumeADG

  広告の更新の一時停止を解除する。

  ```csharp
  ADGUnitySDK.resumeADG();
  ```

* hideADG

  広告を非表示とする。

  ```csharp
  ADGUnitySDK.hideADG();
  ```

* showADG

  広告の非表示を解除する。

    ```csharp
    ADGUnitySDK.showADG();
    ```

* changeLocationADG

  広告の位置を変更する。  
  引数の一つ目が横位置、二つ目が縦位置となります。  
  iOSの場合は座標の数値、Androidの場合は文字列での指定です。

  ```csharp
  if(Application.platform == RuntimePlatform.IPhonePlayer){//iOS
  	ADGUnitySDK.changeLocationADG( 10 , 300);
  }
  else if(Application.platform == RuntimePlatform.Android){//Android
  	ADGUnitySDK.changeLocationADG("RIGHT" , "BOTTOM");
  }
  ```

* setDefaultLocationADG

  広告を初期位置に戻す。

  ```csharp
  ADGUnitySDK.setDefaultLocationADG();
  ```

### メッセージの受け取り

MESSAGEOBJNAMEにGameObject名を指定した場合、イベント発生時に以下のメソッドが呼び出されます。

* 広告受信時

  ```csharp
  void ADGReceiveAd(string msg){
  	//広告受信時の処理を記述する
  }
  ```

* 広告レスポンス取得失敗

  SDK連携で在庫切れが多いアドネットワークを接続する場合はこの中で広告のリロードを実装してください。

  ```csharp
  void ADGFailedToReceiveAd(string msg){
  	ADGUnitySDK.loadADG();
  }
  ```

* エラー多発

  エラーが多発した場合に発生します。  
  表示可能なアドネットワークがない状況のため、本エラーから一定間隔おいて再度広告の取得をしてください。

  ```csharp
  void ADGExceedErrorLimit(string msg){
    //エラー時の処理を記述する
  }
  ```

* ネットワーク不通

  機内モード等でネットワーク接続されていないときに発生します。  
  本エラーから一定間隔おいて再度広告の取得をしてください。

  ```csharp
  void ADGNeedConnection(string msg){
    //エラー時の処理を記述する
  }
  ```

### 同一アプリ内での複数広告の表示

現在のSDKには複数広告を同時に表示するメソッドは用意されていません。

1アプリ内で複数広告の表示をする場合はお手数ですが以下の手順を踏んでください。

* ADGUnitySDK.csを同一フォルダ内で複製し、適当な名前をつける。
* 複製したファイルを開いてクラス名をファイル名と合わせる。
たとえば新しいファイル名がADGUnitySDK2.csの場合は「ADGUnitySDK」を「ADGUnitySDK2」に一括置換する。
* 新しいクラス名で通常通りに呼び出す。

  ```csharp
  //パラメータ設定省略

  ADGUnitySDK2.initADG();
  ```

### テストモード

以下のように設定することでテストモードで動作します。FIVEなどのテスト広告表示ではこの設定が必要です。
```csharp
ADGUnitySDK.IsEnableTest = true;
```

### Facebook Audience Networkについて

実機でFacebook Audience Networkのテスト広告の表示確認は、ログに出力されるハッシュ値の設定が必要です。

iPhoneの場合(Xcodeのコンソール)
```
[FBAudienceNetworkLog/FBAdSettings:95] When testing your app with Facebook's ad units you must specify the device hashed ID to ensure the delivery of test ads, add the following code before loading an ad: [FBAdSettings addTestDevice:@"<ios-device-hash>"]
```

Andridの場合(Logcat)
```
 When testing your app with Facebook's ad units you must specify the device hashed ID to ensure the delivery of test ads, add the following code before loading an ad: AdSettings.addTestDevice("<android-device-hash>");
```

以下のように設定してください。
```csharp
#if UNITY_IPHONE
ADGUnitySDK.addFANTestDevice ("<ios-device-hash>");
#elif UNITY_ANDROID
ADGUnitySDK.addFANTestDevice ("<android-device-hash>");
#endif
```

`<ios-device-hash>`および`<android-device-hash>`は実際はランダムな英数字が入ります。
