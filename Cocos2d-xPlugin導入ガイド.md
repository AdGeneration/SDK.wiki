[最新ReleaseNote](https://github.com/AdGeneration/sdk/wiki/Cocos2d-xPlugin_ReleaseNote)

本マニュアルはcocos2d-xでの開発に必要な環境がインストールされていることを前提としています。

* 動作確認済みCocos2d-xバージョン：3.2/3.0/2.2.1
* 対象iOSバージョン：6.0〜（iOS9については [iOS9対応](https://github.com/AdGeneration/sdk/wiki/iOSSDK)導入ガイド#5ios9対応 をご参照ください）
* 対象Androidバージョン：2.2〜

## 導入手順

### SDKダウンロード

* 下記URLにてファイルをダウンロードする。
[https://github.com/AdGeneration/sdk/archive/master.zip](https://github.com/AdGeneration/sdk/archive/master.zip)

### 前提

アプリケーションのプロジェクトフォルダをAPPと略します。

```
cocos2d-xのルート/projects/アプリ名
```

### iOSSDK設置

#### ファイルの配置

SDKのADG_Cocos2dxPlugin/ios/Classesフォルダ内の二つのファイルをApp/Classesフォルダに移動する。

* ADGConnectionForIOS.h
* ADGConnectionForIOS.mm

SDKのios/wrapperフォルダをAPP/proj.ios（3.0以降ではAPP/proj.ios_mac）配下に移動する。  
下記3ファイルがあります。

* ADGConnectionObjC.h
* ADGMessage.h
* libADGCocos2d-xX.X.X.a (X.X.Xはバージョン番号）

SDKのADG_iOSSDKフォルダ内のADG.frameworkをAPP/proj.ios（3.0以降ではAPP/proj.ios_macフォルダ）配下に置く。

すべてXcode上での追加も行ってください。

#### フレームワークの追加

Xcodeにて以下のフレームワークをプロジェクトに追加する。
※AdSupport.frameworkは追加時に必ずoptionalを選択するようにしてください。  
※FrameworkによってはCocos2d-xでの書き出し時に追加済みのものもあります。

* AdSupport.framework
* CoreTelephony.framework
* Security.framework
* SystemConfiguration.framework
* QuartzCore.framework
* CoreGraphics.framework
* MediaPlayer.framework

#### コード記述

##### ADGConnectionForIOS.hのinclude

```cpp
#include "ADGConnectionForIOS.h"
```

##### initADG

initADGメソッドで広告を表示します。
一度呼び出せば全画面共通で広告が表示されます。

```cpp
ADGConnectionForIOS::initADG((char*)"10723" , (char*)"SP", 0, 0 , NULL);
```

initADGメソッドの引数は以下の5つです。

* 広告枠ID：10723を指定すると広告の掲載イメージを確認できます（10723のままリリースしないようご注意ください）
* 広告サイズ：SP:320×50、LARGE：320x100、RECT：300x250、TABLET：728×90
* x座標（左上基準/単位はiOSにおける座標系に従います）
* y座標（左上基準/単位はiOSにおける座標系に従います）
* イベント受け取りメソッド

イベント受け取りメソッドは、イベント受け取りが不要であればNULLを指定します（詳細は後述）。

##### initADGWithWH

枠サイズを指定する場合はinitADGWithWHメソッドを使用します。

```cpp
ADGConnectionForIOS::initADGWithWH((char*)"10723" , (char*)"FREE", 0, 0 , 57 ,  57 , NULL);
```

initADGWithWHメソッドの引数は以下の7つです。

* 広告枠ID
* 広告サイズ：必ずFREEを指定してください
* x座標（左上基準/単位はiOSにおける座標系に従います）
* y座標（左上基準/単位はiOSにおける座標系に従います）
* 横幅
* 縦幅
* イベント受け取りメソッド

##### initADGWithScale

広告の表示倍率を変更する場合はinitADGWithScaleを使用します。
倍率は1.0が等倍（100%）となります。

```cpp
ADGConnectionForIOS::initADGWithScale((char*)"10723" , (char*)"FREE", 0, 0 , 480 , 75 , 1.5 ,  receiveAdMessage);
```

initADGWithScaleメソッドの引数は以下の8つです。

* 広告枠ID
* 広告サイズ：必ずFREEを指定してください
* x座標（左上基準/単位はiOSにおける座標系に従います）
* y座標（左上基準/単位はiOSにおける座標系に従います）
* 横幅
* 縦幅
* 表示倍率
* イベント受け取りメソッド

##### バックグラウンドからの復帰時

バックグラウンドからの復帰時にshowADGメソッドを呼び出します。

```cpp
void AppDelegate::applicationWillEnterForeground() {

  〜省略〜

  ADGConnectionForIOS::showADG();
}
```

##### init以外のメソッド

* loadADG：広告ロード

```cpp
ADGConnectionForIOS::loadADG();
```

* hideADG：非表示

```cpp
ADGConnectionForIOS::hideADG();
```

* showADG：非表示を解除

```cpp
ADGConnectionForIOS::showADG();
```

* changeLocationADG：位置変更

```cpp
//引数はx座標 , y座標
ADGConnectionForIOS::changeLocationADG(50 , 100);
```

* changeLocationEasyADG：簡易位置変更
※「現在の画面向き」での指定のため、回転の際に自動で調整はされません。

```cpp
//引数は横方向（LEFT / CENTER / RIGHT） , 縦方向（TOP / CENTER / BOTTOM）
changeLocationEasyADG((char*)"RIGHT", (char*)"CENTER");
```

* moveDefaultLocationADG：初期位置に戻す

```cpp
ADGConnectionForIOS::moveDefaultLocationADG();
```

* finishADG：表示終了

```cpp
ADGConnectionForIOS::finishADG();
```

##### イベント

イベントを受け取る場合はさらに以下の手順も必要となります。

* receiveAdMessageを定義する。

```cpp
void receiveAdMessage(const char* msg , const char* adid);
```

* receiveAdMessageの処理を記述する。

```cpp
void receiveAdMessage(const char* msg , const char* adid){
  //CCLog("msg:%s adid:%s" , msg , adid);
}
```

adidには枠IDが、msgにはイベント内容が格納されます。

イベント内容は以下の通りです。

* ADGReceiveAd：広告受信時
* ADGFailedToReceiveAd：広告受信失敗時
* ADGOpenUrl：広告タップでのURL遷移時
* ADGNeedConnection：ネットワーク不通検知時
* ADGExceedErrorLimit：エラー多発時

広告表示メソッドの最終引数にreceiveAdMessageを指定する。

```cpp
ADGConnectionForIOS::initADG((char*)"10723" , (char*)"SP", 0, 0 , receiveAdMessage);
```

### AndroidSDK設置

#### ファイルの配置

SDKのADG_Cocos2dxPlugin/android/Classesフォルダ内の二つのファイルをAPP/Classesフォルダに移動する。

* ADGConnectionForAndroid.h
* ADGConnectionForAndroid.cpp

SDKのADG_Cocos2dxPlugin/android/libsフォルダ内の以下ファイルをAPP/proj.android/libsフォルダに移動する。  
※x.x.xにはcocos2d-xプラグインのバージョン番号が入ります。  
※libsフォルダがない場合はlibsフォルダを作った上で置いてください。  

* ADGCocos2dx-x.x.x.jar

APP/proj.android/jniフォルダのAndroid.mkのLOCAL_SRC_FILES :=に以下を指定すること。
※改行に注意してください。

```
../../Classes/ADGConnectionForAndroid.cpp
```

#### AndroidManifestの変更

APP/proj.androidフォルダのAndroidManifest.xmlで権限の追加を行う。

```xml
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.INTERNET"/>
```

ADG_AndroidSDKフォルダの中の以下ファイルをAPP/proj.android/libsフォルダに移動する。
※x.×.xにはAndroid向けSDKのバージョン番号が入ります。

* ADG-x.x.x.jar

#### Google Play Servicesの導入

Google Advertising IDを利用することにより収益の向上が見込まれます。  
Google Advertising IDを利用するにはAndroid Studio上でのGoogle Play Servicesの導入が必須となります。

導入方法は下記リンク先をご参照ください。
[Google Play Servicesの設定](https://github.com/AdGeneration/sdk/wiki/AndroidSDK%E5%B0%8E%E5%85%A5%E3%82%AC%E3%82%A4%E3%83%89#4-google-play-services%E3%81%AE%E8%A8%AD%E5%AE%9A)

#### コード記述

##### ADGConnectionForAndroid.hのinclude

```cpp
#include "ADGConnectionForAndroid.h"
```

##### initADG

initADGメソッドで広告を表示します。
一度呼び出せば全画面共通で広告が表示されます。

```cpp
ADGConnectionForAndroid::initADG((char*)"10724" , (char*)"SP" , (char*)"CENTER" , (char*)"TOP");
```

引数は以下の通りです。

* 広告枠ID：10724を指定すると広告の掲載イメージを確認できます（10724のままリリースしないようご注意ください）
* 広告サイズ：SP:320×50、LARGE：320x100、RECT：300x250、TABLET：728×90
* 横位置：LEFT、CENTER、RIGHT
* 縦位置：TOP、BOTTOM

##### initADGWithWH

枠サイズを指定する場合はinitADGWithWHメソッドを使用します。

```cpp
ADGConnectionForAndroid::initADGWithWH((char*)"10724" , (char*)"FREE" , (char*)"CENTER" , (char*)"TOP" , 57 , 57);
```

引数は以下の6つとなります。

* 枠ID
* 広告サイズ：必ずFREEを指定してください
* 横位置
* 縦位置
* 横幅
* 縦幅

アイコン型広告（Androidのみ/iOS非対応）で個数指定した場合は以下の通りとなります。

* テキストあり：横幅 80 × 個数 ／ 縦幅 80
* テキストなし：横幅 57 × 個数 ／ 縦幅 57

##### initADGWithScale

広告の表示倍率を変更する場合はinitADGWithScaleを使用します。
倍率は1.0が等倍（100%）となります。

```cpp
ADGConnectionForAndroid::initADGWithScale((char*)"10724" , (char*)"FREE" , (char*)"CENTER" , (char*)"TOP" , 480 , 75 , 1.5);
```

##### init以外のメソッド

* loadADG：広告ロード

```cpp
ADGConnectionForAndroid::loadADG();
```

* hideADG：非表示

```cpp
ADGConnectionForAndroid::hideADG();
```

* showADG：非表示を解除

```cpp
ADGConnectionForAndroid::showADG();
```

* changeLocationADG：位置変更

```cpp
//引数は横位置 , 縦位置
ADGConnectionForAndroid::changeLocationADG((char*)"LEFT" , (char*)"BOTTOM");
```

* moveDefaultLocationADG：初期位置に戻す

```cpp
ADGConnectionForAndroid::moveDefaultLocationADG();
```

* changeMarginADG：余白変更

```cpp
// 引数は左、上、右、下のpx値となります。
ADGConnectionForAndroid::changeMarginADG(10 , 10 , 0 , 0);
```

* finishADG：表示終了

```cpp
ADGConnectionForAndroid::finishADG();
```

##### イベント

イベントを受け取る場合はさらに以下の手順も必要となります。

* 必要なファイルのincludeを記述する。

```cpp
#include "ADGConnectionForAndroid.h"
#include "platform/android/jni/JniHelper.h"
#include <jni.h>
```

* 以下のコードを貼付ける

```cpp
extern "C" {
  JNIEXPORT void Java_com_socdm_d_adgeneration_plugin_cocos2dx_adgni_ADGNICocos2dx_receiveAdMessage(JNIEnv* env, jobject obj,jstring msg,jstring adid)
  {
    //msgがイベント内容、adidが枠ID
    const char *retmsg = env->GetStringUTFChars(msg, 0);
    const char *retid = env->GetStringUTFChars(adid, 0);

    //ここに処理を記述する。

    //解放
    env->ReleaseStringUTFChars(msg, retmsg);
    env->ReleaseStringUTFChars(adid, retid);
  }
}
```

イベント内容は以下の通り。

* ADGReceiveAd：広告受信時
* ADGFailedToReceiveAd：広告受信失敗時
* ADGOpenUrl：広告タップでのURL遷移時
* ADGNeedConnection：ネットワーク不通検知時
* ADGExceedErrorLimit：エラー多発時

### 複数広告の設置

現在、一画面で複数広告を扱うメソッドは用意されていません。

そのため、一画面に複数の広告を設置したい場合は以下の手順で対応をお願いいたします。

* Classesフォルダの以下4ファイルを複製する。
  - ADGConnectionForAndroid.h
  - ADGConnectionForAndroid.cpp
  - ADGConnectionForIOS.h
  - ADGConnectionForIOS.mm
* 複製したファイルの名前を変える（例：ADGConnectionForIOS2.h）
* ファイルを開き、コード内におけるファイル名と同様の箇所を一括置換する  
  （例：ADGConnetcionForIOSをADGConnectionForIOS2で一括置換）
* Xcodeでの追加とAndroid.mkへの追加を行う。
* これで変更後のファイル名で各メソッドにアクセスできます
  （例：ADGConnectionForIOS2::showADG();）。

### iOSとAndroidの併用例

iOS向けのコードとAndroid向けのコードの同一ファイルへの併記はプリプロセッサの使用を想定しています。

```cpp
#if (CC_TARGET_PLATFORM == CC_PLATFORM_ANDROID)
ADGConnectionForAndroid::initADG((char*)"10723" , (char*)"SP" , (char*)"LEFT" , (char*)"TOP");
#elif (CC_TARGET_PLATFORM == CC_PLATFORM_IOS)
ADGConnectionForIOS::initADG((char*)"10724" , (char*)"SP", 0, 0 , receiveAdMessage);
#endif
```
