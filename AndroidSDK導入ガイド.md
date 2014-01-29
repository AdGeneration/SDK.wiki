* [最新ReleaseNote](https://github.com/AdGeneration/sdk/wiki/AndroidSDK_ReleaseNote)  
* 対象OS: Android 2.1以降

## 目次

**I. SDKインストール手順**

1. [JARファイルのインストール](./AndroidSDK導入ガイド#1-jarファイルのインストール)
2. [AndroidManifest.xmlの設定](./AndroidSDK導入ガイド#2-androidmanifestxmlの設定)
3. [ADGクラスの実装](./AndroidSDK導入ガイド#3-adgクラスの実装)
4. [proguardの設定](./AndroidSDK導入ガイド#4-proguardの設定)

**II. リスナーの実装**

1. [利用可能なリスナー](./AndroidSDK導入ガイド#1-利用可能なリスナー)
2. [リスナーの実装](./AndroidSDK導入ガイド#2-リスナーの実装)

## I. SDKインストール手順

開発環境としてEclipseを利用し、androidアプリケーション開発に必要なライブラリが準備されていることを前提とした手順となります。

### 1. JARファイルのインストール

以下の手順でSDKがプロジェクトのビルドパスに追加されます。

1. GithubからSDKをダウンロードする（ https://github.com/AdGeneration/sdk/archive/master.zip ）
2. libsディレクトリをプロジェクト内に作成 [^1]
3. libsディレクトリにダウンロードしたSDKをコピーする
4. libsディレクトリ以下の構成は以下のようになります。
```
・libs
├ ・armeabi
│ └ lib0x000005-KSL-0x01.so
├ 0x000005-KSL-0x01.jar
└ ADG-x.x.x.jar
```

4. SDKがAndroid Private Librariesに追加されるのを確認する[^2]

[^1]:Google社が提供するAndroidSDKはADT r17よりjarのインストール手順が変更になっておりますのでご注意下さい。  
[^2]:ADT r22以前ではAndroid Private LibrariesではなくAndroid Dependenciesにパスが追加されます。

### 2. AndroidManifest.xmlの設定

以下の設定をAndroidManifest.xmlに追加します。

**permissionの設定**

```
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```

**Activityの設定**

```
<activity android:name="com.socdm.d.adgeneration.ADGClickWebView"
          android:configChanges="orientation|keyboardHidden" />
<activity android:name="com.socdm.d.adgeneration.ADGVideoView"
          android:configChanges="orientation|keyboardHidden" />
```

### 3. ADGクラスの実装

#### シンプルな設定

最も簡単に広告を表示する為のプログラムは以下の様になります。

1. ADGクラスのインスタンスを生成
2. LocationIDをセット
3. AdFrameSizeをセット
4. startメソッドを呼び出す

**コード例**

```
import com.socdm.d.adgeneration.ADG;
import com.socdm.d.adgeneration.ADG.AdFrameSize;

public class AdDemo extends Activity {

	private ADG adg;
	
	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		setContentView(R.layout.activity_ad_demo);
		LinearLayout ad_container = (LinearLayout) findViewById(R.id.ad_container);
		adg = new ADG(this);
		adg.setLocationId("10724");
		adg.setAdFrameSize(AdFrameSize.SP);
		ad_container.addView(adg);
	}

	@Override
	protected void onResume() {
		adg.start();
		super.onResume();
	}

	@Override
	protected void onPause() {
		adg.stop();
		super.onPause();
	}
}
```

上記の例では`onResume()`内で`adg.start()`を、`onPause()`内で`adg.stop()`を呼び出しています。  
オフフォーカス状態の不要な広告リクエストを減らすことで広告効果の向上に繋がりますので必ず実装下さい。

#### 設定項目

SDKに設定可能な値は以下のようになります。 

**locationId**  
管理画面から発行されたIDを設定します。

```
adg.setLocationId("10724")
```

※審査完了前に広告の掲載イメージをご確認頂く際は、locationIdに"10724"を設定してください。

**adListener**  
詳細は後述の「[II. リスナーの実装](./AndroidSDK導入ガイド#ii-リスナーの実装)」を御覧ください。

```
adg.setAdListener(new AdListener());
```

**adBackGroundColor**  
`Color`クラスを使用し任意の色を指定することが出来ます。

```
adg.setAdBackGroundColor(Color.BLACK);
```

**adFrameSize**

広告のサイズを指定します。  
`AdFrameSize`の定数(`SP`/`TABLET`/`LARGE`/`RECT`)のいずれかを指定頂けます。  
管理画面で設定した広告枠の設定に合わせてご選択下さい。
 
```
adg.setAdFrameSize(AdFrameSize.SP)
```

### 4. proguardの設定

SDKを導入したアプリを難読化する際は以下の設定値をproguardの設定ファイルに追加して下さい。

```
-keepclasseswithmembers class com.socdm.d.adgeneration.** { *; }
-keepclasseswithmembers class com.mediba.jp.** { *; }
```

## II. リスナーの実装

### 1. 利用可能なリスナー

**onReceiveAd**  

SDKからの広告リクエストが成功したタイミングで`onReceiveAd`が呼び出されます。  
また、ローテーションによる広告取得成功の際にも`onReceiveAd`が呼び出されます。
  
**onFailedToReceiveAd**  

SDKからの広告リクエストが失敗した場合に、`onFailedToReceiveAd`が呼び出されます。  
フィラー広告が取得された場合には`onFailedToReceiveAd`は呼び出されませんのでご注意下さい。

**onInternalBrowserOpen**  

アプリ内ブラウザが表示されるときに`onInternalBrowserOpen`が呼び出されます。

**onInternalBrowserClose**  

アプリ内ブラウザが閉じるときに`onInternalBrowserClose`が呼び出されます。

**onVideoPlayerStart**  

アプリ内動画プレーヤーが表示されるときに`onVideoPlayerStart`が呼び出されます。

**onVideoPlayerEnd**  

アプリ内動画プレーヤーが閉じるときに`onVideoPlayerEnd`が呼び出されます。

### 2. リスナーの実装

**コード例**

`ADGListener`を継承した`AdListener`を宣言し、各リスナーを`@Override`して実装します。

```
class AdListener extends ADGListener {
	private static final String _TAG = "ADGListener";
	@Override
	public void onReceiveAd() {
		Log.d(_TAG, "onReceiveAd");
	}
	@Override
	public void onFailedToReceiveAd() {
		Log.d(_TAG, "onFailedToReceiveAd");
	}
	@Override
	public void onInternalBrowserOpen() {
		Log.d(_TAG, "onInternalBrowserOpen");
	}
	@Override
	public void onInternalBrowserClose() {
		Log.d(_TAG, "onInternalBrowserClose");
	}
	@Override
	public void onVideoPlayerStart() {
		Log.d(_TAG, "onVideoPlayerStart");
	}
	@Override
	public void onVideoPlayerEnd() {
		Log.d(_TAG, "onVideoPlayerEnd");
	}
}
```

作成したクラスのインスタンスを`ADG`クラスのインスタンスの`setAdListener`の引数に渡します。

```
adg.setAdListener(new AdListener());
```