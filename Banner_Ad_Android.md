# Android SDK Getting Started / バナー広告

## はじめに

開発環境としてAndroid Studioを利用し、インストール後の各種設定は準備されていることを前提とした手順となります。

### 対応バージョン

Android 4.0以降

### 導入の流れ

1. SDKをダウンロードします  
↓  
2. プロジェクトにSDKを追加します  
↓  
3. AndroidManifest.xmlの設定を行います  
↓  
4. Google Play Servicesの設定を行います  
↓  
5. 例を参考に広告表示の実装を行います  
↓  
6. proguardの設定を行います  

## 1. SDKをダウンロードする

こちらからダウンロードしてください。  
[ダウンロード](https://github.com/AdGeneration/ADG-Android-SDK/releases)  
(Downloads > `ADG-x.x.x.jar` )

## 2. プロジェクトにSDKを追加する

ダウンロードしたZIPファイルを解凍し、ADG_AndroidSDKフォルダの中に入っている`ADG-x.x.x.jar`をAndroid Studioのプロジェクトツールウィンドウ（Projectビュー）のlibsディレクトリにコピー&ペーストしてください（libsディレクトリがない場合は作成してください）。

![img](./img/sdk_android_img004.png)

Androidアプリケーションモジュール(app)配下のbuild.gradleのdependenciesに以下を追加してください。

- libsディレクトリのjarファイルを全て依存関係に含める場合

  ```
  compile fileTree(dir: 'libs', include: ['*.jar'])
  ```

- 明示的に依存ライブラリを指定する場合(x.x.xはバージョンを指定)

  ```
  compile files('libs/ADG-x.x.x.jar')
  ```

## 3. AndroidManifest.xmlを修正する

#### Permissionの設定
以下の設定をAndroidManifest.xmlにpermissionの設定を追加します。

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

#### ハードウェアアクセラレーションを有効にしてください。

ハードウェアアクセラレーションを有効にするには、AndroidManifest.xmlで”android:hardwareAccelerated“属性の値をtrueに設定します。 以下設定例です。
```xml
<application
  android:hardwareAccelerated="true">
    (省略)
</application>
```


## 4. Google Play Servicesを設定する

本SDKでは提携DSPの追跡型広告を表示するためGoogle Advertising IDを使用します。
Google Advertising IDを利用するにはGoogle Play Servicesの導入が必須となります。

Google Advertising IDを利用することにより収益の向上が見込まれます。

導入方法は以下の通りです。

#### 共通設定

本手順は開発環境共通で適用されるため、一度行えば以降は必要ありません。  
（Google Play Servicesのアップデートは適宜行ってください）

1. SDK Managerを起動する。  

  起動するには「Tools」→「Android」→ 「SDK Manager」を選択してください。  
  もしくは、SDK Managerのボタンをクリックしてください。  
  <img src="./img/sdk_android_img001.png" width="50%" height="50%"></img>

2. 「SDK Tools」タブを選択し、Google Play servicesにチェックをつけ、インストールします。  

  ![img](./img/sdk_android_img002.png)


#### アプリ毎の設定

本手順はアプリ毎に実施する必要があります。

Androidアプリケーションモジュール(app)配下にあるbuild.gradleのdependenciesに以下を追加します。
(Google Play Services 8+)
```xml
compile 'com.google.android.gms:play-services-base:+'
```

## 5. 広告表示を実装する

広告を配置するViewを作成します。以下の例では下部中央を指定しています。  
レイアウトサイズは広告のサイズに合わせて設定してください。

![img](./img/sdk_android_img006.png)

```xml
<FrameLayout
  android:layout_width="320dp"
  android:layout_height="50dp"
  android:layout_alignParentBottom="true"
  android:layout_centerHorizontal="true"
  android:id="@+id/ad_container">
</FrameLayout>
```

1. ADGクラスのインスタンスを生成します
2. LocationIDをセットします
3. サイズを指定します
4. 広告表示をリクエストします
5. ローテーションの停止と再開を指定します
6. Listenerの設定をします

```java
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
    FrameLayout ad_container = (FrameLayout) findViewById(R.id.ad_container);
    adg = new ADG(this); // インスタンス生成
    adg.setLocationId("48547"); // LocationIDセット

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
  class AdListener extends ADGListener {
    private static final String _TAG = "ADGListener";
    @Override
    public void onReceiveAd() {
      Log.d(_TAG, "onReceiveAd");
    }
    @Override
    public void onFailedToReceiveAd(ADGErrorCode code) {
      Log.d(_TAG, "onFailedToReceiveAd");
      // ネットワーク不通/エラー多発/広告レスポンスなし 以外はリトライしてください
      // エラー時のリトライは特段の理由がない限り必ず記述するようにしてください。
      switch (code) {
        case EXCEED_LIMIT:
        case NEED_CONNECTION:
        case NO_AD:
          break;
        default:
          if (adg != null) {
            adg.start();
          }
          break;
      }
    }
    @Override
    public void onClickAd() {
      Log.d(_TAG, "onClickAd");
    }
  }
}
```

### 各メソッドの仕様やオプションについて
[Androidリファレンス](./Reference_Android)をご参照ください。

### Listenerについて

##### 広告受信

```java
public void onReceiveAd()
```

SDKからの広告リクエストが成功したタイミングで呼び出されます。  
また、ローテーションによる広告取得成功の際にも呼び出されます。

##### 広告受信失敗

```java
public void onFailedToReceiveAd(ADGErrorCode code)
```

SDKからの広告リクエストが失敗した場合に呼び出されます。  

エラーコードは下記の通りです。

- UNKNOWN……不明なエラーが発生しました。
- COMMUNICATION_ERROR……アドサーバー間通信/連携しているアドネットワークSDKとの接続等でエラーが発生しました。
- RECEIVED_FILLER……白板検知されました。
- NO_AD……接続先アドネットワーク全て広告在庫切れが返却されました。
- NEED_CONNECTION……デバイスがネットワークに接続されていません。
- EXCEED_LIMIT……エラー回数が上限に達しました。

##### 広告タップ

```java
public void onClickAd()
```

広告がタップされた際に呼び出されます。  
（ブラウザやストア起動の成否は問いません）

## 6. proguardの設定をする
SDKを導入したアプリを難読化する際は以下の設定値をproguardの設定ファイルに追加して下さい。

```
-keep public class com.socdm.d.adgeneration.** { *; }
-keep public interface com.socdm.d.adgeneration.** { *; }
```
