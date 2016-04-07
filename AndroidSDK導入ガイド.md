- [最新ReleaseNote](https://github.com/AdGeneration/sdk/wiki/AndroidSDK_ReleaseNote)  
- 対象OS: Android 2.1以降
- 本マニュアルはADT r17以降での導入を前提としています。

## 目次

**I. SDKインストール手順**

1. [JARファイルのインストール](./AndroidSDK導入ガイド#1-jarファイルのインストール)
2. [AndroidManifest.xmlの設定](./AndroidSDK導入ガイド#2-androidmanifestxmlの設定)
3. [ADGクラスの実装](./AndroidSDK導入ガイド#3-adgクラスの実装)
4. [Google Play Serivicesの設定](./AndroidSDK導入ガイド#4-google-play-serivicesの設定)
5. [proguardの設定](./AndroidSDK導入ガイド#5-proguardの設定)

## I. SDKインストール手順

開発環境としてEclipseを利用し、androidアプリケーション開発に必要なライブラリが準備されていることを前提とした手順となります。

### 1. JARファイルのインストール

以下の手順でSDKがプロジェクトのビルドパスに追加されます。

1. GithubからSDKをダウンロードする（ [https://github.com/AdGeneration/sdk/archive/master.zip](https://github.com/AdGeneration/sdk/archive/master.zip) ）
2. libsディレクトリをプロジェクト内に作成   
Google社が提供するAndroidSDKはADT r17よりjarのインストール手順が変更になっておりますのでご注意下さい。  
3. libsディレクトリにダウンロードしたSDKをコピーする
4. SDKがAndroid Private Librariesに追加されるのを確認する  
ADT r22以前ではAndroid Private LibrariesではなくAndroid Dependenciesにパスが追加されます

### 2. AndroidManifest.xmlの設定

以下の設定をAndroidManifest.xmlに追加します。

**permissionの設定**

```
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

### 3. ADGクラスの実装

1. ADGクラスのインスタンスを生成
2. LocationIDをセット
3. サイズ指定
4. 表示
5. ローテーションの停止と再開
6. Listenerの定義

**コード例**

```
import com.socdm.d.adgeneration.ADG;
import com.socdm.d.adgeneration.ADG.AdFrameSize;
import com.socdm.d.adgeneration.ADGListener;
import com.socdm.d.adgeneration.ADGConsts.ADGErrorCode;

public class AdDemo extends Activity {

	private ADG adg;
	
	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		setContentView(R.layout.activity_ad_demo);
		LinearLayout ad_container = (LinearLayout) findViewById(R.id.ad_container);
		adg = new ADG(this); // インスタンス生成
		adg.setLocationId("10724"); // LocationIDセット
						
		adg.setAdFrameSize(AdFrameSize.SP); // サイズ指定
		adg.setAdListener(new AdListener()); // Listener定義
		
		// 推奨の設定
		adg.setReloadWithVisibilityChanged(false);
		adg.setFillerRetry(false);
		
		// 表示
		ad_container.addView(adg);
	}
	
	@Override
	protected void onResume() {
		super.onResume();
		// 広告表示/ローテーション再開
		if (adg != null) {
			adg.start();
		}
	}
	
	@Override
	protected void onPause() {
		super.onPause();
		// ローテーション停止
		if (adg != null) {
			adg.pause();
		}
	}
	
	// Listener定義
	// エラー時のリトライは特段の理由がない限り必ず記述するようにしてください。
	class AdListener extends ADGListener {
		private static final String _TAG = "ADGListener";
		@Override
		public void onReceiveAd() {
			Log.d(_TAG, "onReceiveAd");
		}
		@Override
		public void onFailedToReceiveAd(ADGErrorCode code) {
			Log.d(_TAG, "onFailedToReceiveAd");
			// 不通とエラー過多のとき以外はリトライ
			// エラー時のリトライは特段の理由がない限り必ず記述するようにしてください。
			switch (code) {
   				case EXCEED_LIMIT:
    			case NEED_CONNECTION:
        			break;
    			default:
        			if (adg != null) {
        				adg.start();
        			}
        			break;
			}
		}
		@Override
		public void onOpenUrl() {
			Log.d(_TAG, "onOpenUrl");
		}
	}
}
```

#### 設定項目

SDKに設定可能な値は以下のようになります。 

**locationId**  
管理画面から発行されたIDを設定します。

```
adg.setLocationId("10724");
```

※審査完了前に広告の掲載イメージをご確認頂く際は、locationIdに"10724"を設定してください。

**adListener**  
詳細は後述の「Listenerについて」を御覧ください。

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
adg.setAdFrameSize(AdFrameSize.SP);
```

`FREE`を指定することで上記以外のサイズにすることも可能です。  
その場合はサイズ指定(横幅,縦幅)が必要となります。

```
adg.setAdFrameSize(AdFrameSize.FREE.setSize(57, 57));
```

個数指定アイコンの場合のサイズは下記の通りです。

・テキストあり：横幅 80 × 個数 ／ 縦幅 80  
・テキストなし：横幅 57 × 個数 ／ 縦幅 57

**adScale**

広告の表示倍率を指定します。  
adFrameSizeとセットでご使用ください。  
adFrameSizeは表示領域、adScaleは広告自体のサイズの指定となります。
 
```
//例：横320×縦50の広告を2.0倍に拡大
adg.setAdFrameSize(AdFrameSize.FREE.setSize(640, 100));
adg.setAdScale(2.0);
```

**setReloadWithVisibilityChanged**

画面切り替え時のstopとstartを自動で行うかをtrue/falseで指定します。  
これをfalseにした場合は適切なタイミング（通常は`onResume`/`onPause`）での`adg.start()`/`adg.pause()`の実装が必須となります。

また、生成時の`adg.start()`も必要になります。

```
adg.setReloadWithVisibilityChanged(false);
```

**setPreLoad**

先読みのtrue/falseの指定です。

```
adg.setPreLoad(false);
```

**setFillerRetry**

表示した広告がフィラー（白板）だった場合に自動でリトライを行うかどうかのtrue/falseの指定です。

falseを指定した場合、自動リトライは行われず、onFailedToReceiveAdでRECEIVED_FILLERを渡して処理を停止します。
リトライを行う必要があります。

```
adg.setFillerRetry(false);
```

#### Listnerについて

**onReceiveAd**  

SDKからの広告リクエストが成功したタイミングで呼び出されます。  
また、ローテーションによる広告取得成功の際にも呼び出されます。
  
**onFailedToReceiveAd**  

SDKからの広告リクエストが失敗した場合に呼び出されます。  

エラーコードは下記の通りです。

- NEED_CONNECTION：ネットワーク接続不通
- NO_AD：レスポンス無し
- RECEIVED_FILLER：白板検知
- COMMUNICATION_ERROR：サーバ間通信エラー
- EXCEED_LIMIT：エラー多発
- UNKNOWN：不明なエラー

**onOpenUrl**

広告がタップされた際に呼び出されます。  
（ブラウザやストア起動の成否は問いません）

#### 非推奨のListenerについて

下記のListenerは非推奨であり、現在は呼び出されますが将来的に停止予定となっております。

- onFailedReceiveAd
   - ADGErrorCodeを引数としないもののみです
- onNeedConnection
- onReceiveFiller


#### XMLレイアウトの記述例

広告の位置をXML上で指定する場合の記述例です。  
例では下部中央を指定しています。

```
<LinearLayout 
	android:id="@+id/ad_container"  
	android:layout_width="wrap_content" 
	android:layout_height="wrap_content" 
	android:layout_alignParentBottom="true" 
	android:layout_centerHorizontal="true">
</LinearLayout>
```

### 4. Google Play Serivicesの設定

本SDKでは提携DSPの追跡型広告を表示するためGoogle Advertising IDを使用します。
Google Advertising IDを利用するにはGoogle Play Servicesの導入が必須となります。

Google Advertising IDを利用することにより収益の向上が見込まれます。

導入方法は以下の通りです。

※ Unityでの開発の場合はGoogle Play Games plugin for Unityを用いる方法でも可能です。その場合はEclipse用の書き出しが不要となります。  
[Google Play Games plugin for Unity](https://github.com/playgameservices/play-games-plugin-for-unity) 

#### 共通設定

本手順は開発環境共通で適用されるため、一度行えば以降は必要ありません。  
（Google Play Servicesのアップデートは適宜行ってください）

1. Android SDK Managerを起動する。  
起動するには「Window」→「Android SDK Manager」を選択してください。  
もしくは、Android SDK Managerのボタンをクリックしてください。  
![](https://ad-generation.jp/files/sdk_img/play_img1.png)
1. Android SDK ManagerにてExtrasカテゴリのGoogle Play Servicesをインストールする。  
![](https://ad-generation.jp/files/sdk_img/play_img2.png)
1. 「File」→「Import」→「Android」→「Existing Android Code into Workspace」の順番に選択し、Google Play Serivicesのプロジェクトをインポートする。  
Google Play Serivicesのプロジェクトは以下のフォルダです。  
`
<android-sdk-home>/extras/google/google_play_services/libproject/google-play-services_lib
`  
※ \<android-sdk-home\>には各開発環境でのAndroid SDKのフォルダ位置が入ります。  
![](https://ad-generation.jp/files/sdk_img/play_img3.png)
1. インポートしたgoogle-play-services_libのプロパティを表示し「is Library」にチェックが入っていることを確認する。  
入っていなければチェックを入れる。  
![](https://ad-generation.jp/files/sdk_img/play_img4.png)

#### アプリ毎の設定

本手順はアプリ毎に実施する必要があります。

1. AdGenerationのSDKを導入するアプリのプロパティを表示し、Addを押してLibraryに「google-play-services_lib」を追加する。  
※ 追加した場合は次手順のAndroidManifest.xmlへの追加も必ず行ってください。行わないとアプリがクラッシュします。
![](https://ad-generation.jp/files/sdk_img/play_img5.png)
1. AndroidManifest.xmlの\<application\>〜\</application\>の間に以下を追加する。
```
<meta-data android:name="com.google.android.gms.version" android:value="@integer/google_play_services_version" />
```

### 5. proguardの設定

SDKを導入したアプリを難読化する際は以下の設定値をproguardの設定ファイルに追加して下さい。

```
-keepclasseswithmembers class com.socdm.d.adgeneration.** { *; }
-keepclasseswithmembers class com.mediba.jp.** { *; }
```

AppVador等のSDK連携での配信時は連携先SDKに合わせた設定も必要となりますのでご注意ください。  
詳細は[SDK連携導入ガイド](https://github.com/AdGeneration/sdk/wiki/SDK連携導入ガイド)をご参照ください。