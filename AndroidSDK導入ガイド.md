## 目次

### I. SDKインストール手順

1. [JARファイルのインストール](./AndroidSDK導入ガイド#1-jarファイルのインストール)
2. [AndroidManifest.xmlの設定](./AndroidSDK導入ガイド#2-androidmanifestxmlの設定)
3. [ADGクラスの実装](./AndroidSDK導入ガイド#3-adgクラスの実装)
4. [proguardの設定](./AndroidSDK導入ガイド#4-proguardの設定)

### II. リスナーの実装

1. [利用可能なリスナー](./AndroidSDK導入ガイド#1-利用可能なリスナー)
2. [リスナーの実装](./AndroidSDK導入ガイド#2-リスナーの実装)

## I. SDKインストール手順

開発環境としてEclipseを利用し、androidアプリケーション開発に必要なライブラリが準備されていることを前提とした手順となります。

### 1. JARファイルのインストール

以下の手順でSDKがプロジェクトのビルドパスに追加されます。

1. libsディレクトリをプロジェクト内に作成 [^1]
2. libsディレクトリにダウンロードした`ADG-x.x.x.jar`をコピーする
3. `ADG-x.x.x.jar`がAndroid Private Librariesに追加されるのを確認する[^2]

[^1]:Google社が提供するAndroidSDKはADT r17よりjarのインストール手順が変更になっておりますのでご注意下さい。  
[^2]:ADT r22以前ではAndroid Private LibrariesではなくAndroid Dependenciesにパスが追加されます。

### 2. AndroidManifest.xmlの設定

以下の設定をAndroidManifest.xmlに追加します。

#### permissionの設定

```
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```

#### Activityの設定

```
<activity android:name="com.socdm.d.adgeneration.ADGClickWebView" >
<activity android:name="com.socdm.d.adgeneration.ADGVideoView" >
```

### 3. ADGクラスの実装

#### シンプルな設定

最も簡単に広告を表示する為のプログラムは以下の様になります。

1. ADGクラスのインスタンスを生成
2. LocationIDをセット
3. AdFrameSizeをセット
4. startメソッドを呼び出す

##### コード例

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
		adg.setLocationId("9005");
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
adg.setLocationId("9005")
```

**adListener**  
詳細は後述のリスナーの実装を御覧ください。

```
adg.setAdListener(new AdListener());
```

**adBackGroundColor**  
Colorクラスを使用し任意の色を指定することが出来ます。

```
adg.setAdBackGroundColor(Color.BLACK);
```

**adFrameSize**

広告のサイズを指定します。  
AdFrameSizeの定数(SP/TABLET/BIG/RECT/FREE)のいずれかを指定頂けます。
 
```
adg.setAdFrameSize(AdFrameSize.SP)
```

FREEを指定した場合のみ以下の方法で自由なサイズを指定することが出来ます。

```
adg.setAdFrameSize(AdFrameSize.FREE.setSize(320, 50));
```

### 4. proguardの設定

## II. リスナーの実装

### 1. 利用可能なリスナー

### 2. リスナーの実装