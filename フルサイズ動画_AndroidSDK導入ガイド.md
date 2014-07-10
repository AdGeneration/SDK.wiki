* [最新ReleaseNote](https://github.com/AdGeneration/sdk/wiki/AndroidSDK_ReleaseNote)  
* 対象OS: Millenial Media SDK の対象OSに準拠（ver5.1.0はAndroid 2.3.3以降）

## 目次

**I. SDKインストール手順**

1. [JARファイルのインストール](./フルサイズ動画_AndroidSDK導入ガイド#1-jarファイルのインストール)
2. [AndroidManifest.xmlの設定](./フルサイズ動画_AndroidSDK導入ガイド#2-androidmanifestxmlの設定)
3. [Google Play Serivicesの設定](./フルサイズ動画_AndroidSDK導入ガイド#3-google-play-serivicesの設定)
4. [ADGInterstitialクラスの実装](./フルサイズ動画_AndroidSDK導入ガイド#4-adginterstitialクラスの実装)

**II. 位置情報の利用**

1. [AndroidManifest.xmlの設定](./フルサイズ動画_AndroidSDK導入ガイド#1-androidmanifest.xmlの設定)
2. [onPauseとonResumeの実装](./フルサイズ動画_AndroidSDK導入ガイド#2-onpauseとonresumeの実装)

## I. SDKインストール手順

1. 開発環境としてEclipseを利用し、androidアプリケーション開発に必要なライブラリが準備されていることを前提とした手順となります。
2. SDKをダウンロード済みとします。（ https://github.com/AdGeneration/sdk/archive/master.zip ）

### 1. JARファイルのインストール

以下の手順でSDKがプロジェクトのビルドパスに追加されます。

1. プロジェクトのlibsフォルダにADGMillennialWrapper.jarとMMSDK.jarを追加します。  
MMSDK.jarは  
https://ad-generation.jp/files/MMAndroidSDK.zip  
よりダウンロードしたファイルの以下フォルダに格納されています。
<pre>
MMAndroidSDK > libs > MMSDK.jar
</pre>

2. プロジェクトのlibsフォルダには以下の三つのファイルが置かれることになります。  
・ ADG-x.x.x.jar  
・ ADGMillennialWrapper.jar  
・ MMSDK.jar  

3. SDKがAndroid Private Librariesに追加されるのを確認する[^2]

[^1]:Google社が提供するAndroidSDKはADT r17よりjarのインストール手順が変更になっておりますのでご注意下さい。  
[^2]:ADT r22以前ではAndroid Private LibrariesではなくAndroid Dependenciesにパスが追加されます。

### 2. AndroidManifest.xmlの設定

**Activityの設定**

```
<activity android:name="com.millennialmedia.android.MMActivity"
          android:theme="@android:style/Theme.Translucent.NoTitleBar" 
          android:configChanges="keyboardHidden|orientation|keyboard" ></activity>
```

**permissionの設定**

以下を追加します。
INTERNET並びにACCESS_NETWORK_STATEはバナー広告を実装していれば追加済みです。

```
<uses-permission android:name="android.permission.INTERNET" />  
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```

### 3. Google Play Serivicesの設定

[こちらを参考にGoogle Play Servicesの設定を行ってください。](https://github.com/AdGeneration/sdk/wiki/AndroidSDK%E5%B0%8E%E5%85%A5%E3%82%AC%E3%82%A4%E3%83%89#4-google-play-serivices%E3%81%AE%E8%A8%AD%E5%AE%9A)

### 4. ADGInterstitialクラスの実装

#### シンプルな設定

最も簡単に広告を表示する為のプログラムは以下の様になります。

1. ADGInterstitialクラスのインスタンスを生成
2. IDをセット
3. loadMillennialRequestメソッドを呼び出す

**コード例**

```
import java.util.HashMap;
import com.socdm.d.adgeneration.ADGInterstitial;
import com.socdm.d.adgeneration.ADGInterstitialListener;
import com.socdm.d.adgeneration.ADGConsts.ADGInterstitialADNWID;
import java.util.HashMap;
import android.os.Bundle;
import android.app.Activity;

public class MainActivity extends Activity {
	
	private ADGInterstitial interadg = null;

	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);

		if(interadg == null){
			interadg = new ADGInterstitial(this);
			HashMap <String, String> settings = new HashMap <String, String>();
			settings.put("millennialapid", "YOUR_ID");
			interadg.setSettings(settings);
			
			interadg.setListener(new ADGInterstitialListener() {
				@Override
				public void onReceiveInterstitialAd(){
					//広告表示成功
				}
				@Override
				public void onFailedToReceiveInterstitialAd(String msg , ADGInterstitialADNWID adnwid){
					//広告表示失敗
				}
			});
			//interadg.startGettingLocation();
			
			interadg.loadMillennialRequest();
		}
	}
}
```

#### 設定項目

SDKに設定可能な値は以下のようになります。 

**ID**  
ADGInterstitialクラスのインスタンスを生成し、管理画面から発行されたIDを設定します。

```
interadg = new ADGInterstitial(this);
HashMap <String, String> settings = new HashMap <String, String>();
settings.put("millenialapid", "YOUR_ID");//YOUR_IDはユーザー毎に指定
interadg.setSettings(settings);
```

**Listenerの実装**  
広告の表示完了を検知するためには、ADGInterstitialListenerクラスのインスタンスをsetListenerで指定します。

```
interadg.setListener(new ADGInterstitialListener() {
	@Override
	public void onReceiveInterstitialAd(){
		//広告表示成功
	}
	@Override
	public void onFailedToReceiveInterstitialAd(String msg , int adnwid){
		//広告表示失敗
	}
});
```

**startGettingLocation**

広告は位置情報を使用することにより、精度を向上が期待されます。
位置情報を使用する場合はloadMillennialRequestより先にstartGettingLocation()を呼び出してください。

<pre>
interadg.startGettingLocation();
</pre>

位置情報を取得するにはAndroidManifest.xmlへの追記等が必要となります。
詳細は後述の「[II. 位置情報の利用](./AndroidSDK導入ガイド#ii-位置情報の利用)」を御覧ください。

**loadMillennialRequest**  

広告の表示にはloadMillennialRequestメソッドを呼び出します。

```
loadMillennialRequest();
```

loadMillennialRequestは以下のようにパラメータを指定して呼び出すことも可能です。

```
loadMillennialRequest("EventName", 3);
```

```
loadMillennialRequest("EventName", 3 , false);
```

* 第1引数：枠名称(String)
任意の文字列。
* 第2引数：表示間隔(int)
たとえば3を指定すると、1度広告を表示してから3回はloadMillennialRequestメソッドが無効となります。
この数値は枠名称毎で扱われます。
* 第3引数：カウント維持(boolean)
表示間隔のカウントを正確にとるかどうかの指定です。
falseにするとアプリの終了を挟んだ際に表示間隔がクリアされます。

## II. 位置情報の利用

### 1. AndroidManifest.xmlの設定

権限を追加してください。
一権限でも動作しますが、二つ追加することで正確性が増します。

**GPS Based Location**  

```
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/> 
```

**Network Based Location**  

```
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
```

### 2. onPauseとonResumeの実装

アプリが動作していないときには位置情報取得を停止するため、onPause()/onResume()の際にpauseLocation()/resumeLocation()を呼び出します。

```
@Override
public void onPause() {
	super.onPause();
	if (interadg != null) {
		interadg.pauseLocation();
	}
}
```

```
@Override
public void onResume() {
	super.onResume();
	if (interadg != null) {
		interadg.resumeLocation();
	}
}
```