* [最新ReleaseNote](https://github.com/AdGeneration/sdk/wiki/AndroidSDK_ReleaseNote)
* 対象OS: Android 2.1以降

## SDKインストール手順

* 開発環境としてAndroid Studioを利用し、インストール後の各種設定は準備されていることを前提とした手順となります。

### 1. JARファイルのインストール

以下の手順でSDKがプロジェクトのビルドパスに追加されます。

* GithubからSDKをダウンロードする（[https://github.com/AdGeneration/sdk/archive/master.zip](https://github.com/AdGeneration/sdk/archive/master.zip)）
* libsディレクトリにダウンロードしたSDKをコピー&ペーストする（libsディレクトリがない場合は作成してください）
* Androidアプリケーションモジュール(app)配下のbuild.gradleのdependenciesに以下を追加する
	- libsディレクトリのjarファイルを全て依存関係に含める場合

		```compile fileTree(dir: 'libs', include: ['*.jar'])```
	- 明示的に依存ライブラリを指定する場合

	  ```compile files('libs/ADG-x.x.x.jar')```(x.x.xはバージョンを指定)

### 2. AndroidManifest.xmlの設定

以下の設定をAndroidManifest.xmlに追加します。

**permissionの設定**

```
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

### 3. ADGクラスの実装

#### **実装例**

```
import com.socdm.d.adgeneration.interstitial.ADGInterstitial;
import com.socdm.d.adgeneration.interstitial.ADGInterstitialListener;
import com.socdm.d.adgeneration.ADGConsts.ADGErrorCode;

public class AdDemo extends Activity {

  // インスタンス定義
  private ADGInterstitial adgInterstitial = null;

  @Override
  protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_ad_demo);
    if(adgInterstitial == null){
      // インスタンス生成
      adgInterstitial = new ADGInterstitial(this);

      // 広告枠ID設定
      adgInterstitial.setLocationId("広告枠ID");

      // Listner設定
      adgInterstitial.setAdListener(new ADGInterstitialListener() {
        @Override
        public void onReceiveAd() {
          adgInterstitial.show(); //表示
          Log.d("ADG", "onReceiveAd");
        }
        @Override
        public void onFailedToReceiveAd(ADGErrorCode code) {
          Log.d("ADG", "onFailedToReceiveAd");
        }
        @Override
        public void onCloseInterstitial() {
          Log.d("ADG", "onCloseInterstitial");
        }
        @Override
        public void onOpenUrl() {
        	Log.d(_TAG, "onOpenUrl");
        }
      });

      // ロード
      adgInterstitial.preload();
    }
  }

  @Override
  public void onStop(){
    //キャンセル
    adgInterstitial.dismiss();
    super.onStop();
  }
}
```

#### **表示**

```
boolean res = adgInterstitial.show();
```

showで広告のロードと表示が行われます。  
表示が行われたときはtrueを、行われなかったときはfalseを返します。  
※ 広告のロードに失敗しても広告枠が表示されればtrueとなります。

```
adgInterstitial.preload();
```

広告のロードを先行して行う場合はpreloadを呼び、その後にshowを呼んでください。

広告のロード完了時にはListenerのonReceiveAdが通知されます。

#### **キャンセル**

```
adgInterstitial.dismiss();
```

onStop等、広告をキャンセルすべきタイミングで呼び出してください。

#### **設定項目**

**広告枠ID**

```
adgInterstitial.setLocationId("広告枠ID");
```

アドジェネレーションの管理画面から取得してください。

**表示間隔（回数指定）**

```
adgInterstitial.setSpan(2);
```

たとえば上記指定をした場合、広告のロードは3回に1回（ロード間隔が2）となります。

**表示間隔（パーセント指定）**

```
adgInterstitial.setSpan(50 , true);
```

たとえば上記指定をした場合、広告のロードは50%の確率で行われます。

**デザインパーツ**

```
// 背景の変更
adgInterstitial.setBackgroundType(3);
// ボタンの変更
adgInterstitial.setCloseButtonType(3);
```

背景やボタンを切り替える場合、その番号を指定します。

[カスタムパーツについて](#5. カスタムパーツ)  
[デフォルトパーツについて](#6. デフォルトパーツ)

**誤タップ防止**

```
adgInterstitial.setPreventAccidentalClick(true);
```

trueを指定した場合、広告をタップした際にブラウザへ遷移するかどうかの確認アラートを表示します。

#### **Listener**

**onReceiveAd**

広告のロードが成功したタイミングで呼び出されます。

**onFailedToReceiveAd**

SDKからの広告リクエストが失敗した場合に、`onFailedToReceiveAd`が呼び出されます。  

エラーコードは下記の通りです。

- UNKNOWN……不明なエラーが発生しました。
- COMMUNICATION_ERROR……アドサーバー間通信/連携しているアドネットワークSDKとの接続等でエラーが発生しました。
- RECEIVED_FILLER……白板検知されました。
- NO_AD……接続先アドネットワーク全て広告在庫切れが返却されました。
- NEED_CONNECTION……デバイスがネットワークに接続されていません。
- EXCEED_LIMIT……エラー回数が上限に達しました。

**onCloseInterstitial**

インタースティシャル広告を閉じたタイミングで呼び出されます。

**onOpenUrl**

広告がタップされた際に呼び出されます。  
（ブラウザやストア起動の成否は問いません）

#### **非推奨のListener**

下記のListenerは非推奨であり、現在は呼び出されますが将来的に停止予定となっております。

- onFailedReceiveAd
   - ADGErrorCodeを引数としないもののみです
- onNeedConnection
- onReceiveFiller

#### 4. Google Play Servicesの設定

Google Advertising IDを利用することにより収益の向上が見込まれます。  
Google Advertising IDを利用するにはAndroid Studio上でのGoogle Play Servicesの導入が必須となります。

導入方法は下記リンク先をご参照ください。  
[Google Play Servicesの設定](https://github.com/AdGeneration/sdk/wiki/AndroidSDK%E5%B0%8E%E5%85%A5%E3%82%AC%E3%82%A4%E3%83%89#4-google-play-services%E3%81%AE%E8%A8%AD%E5%AE%9A)

### 5. カスタムパーツ

オリジナルの画像を適用する場合は下記のルールに従ってください。

**サイズ**

* 閉じるボタン：横300px/縦30px
* 背景：横315px/縦300px

縦横比率固定であれば高解像度でも問題ありません。

**ファイル名**

* 閉じるボタン：adg_interstitial_close_button_XXX.png
* 背景：adg_interstitial_background_XXX.png

XXXには100以降の3桁の数を入れてください。  
この数がパーツ番号となります。

**ファイルの格納場所**

assetsフォルダに格納してください。

**デザインの適用**

```
adgInterstitial.setBackgroundType(XXX);
adgInterstitial.setCloseButtonType(XXX);
```

XXXにはパーツ番号を記入してください。

### 6. デフォルトパーツ

今後追加予定です。

* _0_  
![](https://ad-generation.jp/files/sdk_img/inter_ss_and_0.png)

* _1_  
![](https://ad-generation.jp/files/sdk_img/inter_ss_and_1.png)

* _2_  
![](https://ad-generation.jp/files/sdk_img/inter_ss_and_2.png)

* _3_  
![](https://ad-generation.jp/files/sdk_img/inter_ss_and_3.png)

* _4_  
![](https://ad-generation.jp/files/sdk_img/inter_ss_and_4.png)

### 7. proguardの設定

SDKを導入したアプリを難読化する際は以下の設定値をproguardの設定ファイルに追加して下さい。

```
-keepclasseswithmembers class com.socdm.d.adgeneration.** { *; }
```

AppVador等のSDK連携での配信時は連携先SDKに合わせた設定も必要となりますのでご注意ください。  
詳細は[SDK連携導入ガイド](https://github.com/AdGeneration/sdk/wiki/SDK連携導入ガイド)をご参照ください。
