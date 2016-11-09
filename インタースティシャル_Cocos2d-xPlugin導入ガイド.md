[最新ReleaseNote](https://github.com/AdGeneration/sdk/wiki/Cocos2d-xPlugin_ReleaseNote)

本マニュアルはcocos2d-xでの開発に必要な環境がインストールされていることを前提としています。

* 動作確認済みCocos2d-xバージョン：3.2/2.2
* 対象iOSバージョン：6.0〜 （iOS9については [iOS9対応](https://github.com/AdGeneration/sdk/wiki/iOSSDK導入ガイド#5ios9対応) をご参照ください）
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

SDKのADG_Cocos2dxPlugin/ios/Classesフォルダ内の二つのファイルをAPP/Classesフォルダに移動する。  
※Xcode上での追加もしてください。

* ADGConnectionForIOS.h
* ADGConnectionForIOS.mm

SDKのios/wrapperフォルダをAPP/proj.ios（3.0以降ではAPP/proj.ios_mac）配下に移動する。  
SDKのADG_iOSSDKフォルダ内のADG.frameworkをAPP/proj.ios（3.0以降ではAPP/proj.ios_macフォルダ）配下に置く。  

ADG.framework、並びに、ADG.framework/ResourcesにあるADG-Resources.bundleをXcodeにて追加してください。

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

##### initInterADG

initInterADGメソッドで広告の生成を行います。

```cpp
ADGConnectionForIOS::initInterADG((char*)"18031" , 0 , 0 , 0 , false , false , NULL);
```

initADGメソッドの引数は以下の通りです。

* 広告枠ID  
  18031を指定すると広告の掲載イメージを確認できます（18031のままリリースしないようご注意ください）
* 背景画像番号
* 閉じるボタン画像番号  
  [https://github.com/AdGeneration/sdk/wiki/インタースティシャル_デフォルトパーツ](https://github.com/AdGeneration/sdk/wiki/インタースティシャル_デフォルトパーツ)
* 表示間隔  
  たとえば2を指定した場合、広告の表示は3回に1回（表示間隔が2）となります。
* パーセント指定  
  この値にtrueを指定した場合、表示間隔がパーセンテージとして扱われます。  
  たとえばこの値をtrueとして表示間隔を50にしたなら、50%の確率での表示となります。
* 誤タップ防止  
  この値にtrueを指定した場合、広告をタップした際にブラウザへ遷移するかどうかの確認アラートを表示します。
* イベント受け取りメソッド  
  イベント受け取りメソッドは、イベント受け取りが不要であればNULLを指定します（詳細は後述）。

##### load/show

* loadInterADG

広告のロードを行います。

```cpp
ADGConnectionForIOS::loadInterADG();
```

* showInterADG

広告の表示を行います。

```cpp
ADGConnectionForIOS::showInterADG();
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
* ADGCloseInterstitial；インタースティシャル広告を閉じたとき（表示されなかったとき）
* ADGOpenUrl：広告タップでのURL遷移時
* ADGNeedConnection：不通の検知時

広告表示メソッドの最終引数にreceiveAdMessageを指定する。

```cpp
ADGConnectionForIOS::initInterADG((char*)"18031" , 0 , 0 , 0 , false , false , receiveAdMessage);
```

### AndroidSDK設置

#### ファイルの配置

SDKのADG_Cocos2dxPlugin/android/Classesフォルダ内の二つのファイルをAPP/Classesフォルダに移動する。

* ADGConnectionForAndroid.h
* ADGConnectionForAndroid.mm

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

##### initInterADG

initInterADGメソッドで広告を表示します。
一度呼び出せば全画面共通で広告が表示されます。

```cpp
ADGConnectionForAndroid::initInterADG((char*)"18031" , 0 , 0 , 0 , false , false);
```

引数は以下の通りです。

* 広告枠ID  
  18031を指定すると広告の掲載イメージを確認できます（18031のままリリースしないようご注意ください）
* 背景画像番号  
* 閉じるボタン画像番号  
  [https://github.com/AdGeneration/sdk/wiki/インタースティシャル_デフォルトパーツ](https://github.com/AdGeneration/sdk/wiki/インタースティシャル_デフォルトパーツ)
* 表示間隔  
  たとえば2を指定した場合、広告の表示は3回に1回（表示間隔が2）となります。
* パーセント指定  
  この値にtrueを指定した場合、表示間隔がパーセンテージとして扱われます。
たとえばこの値をtrueとして表示間隔を50にしたなら、50%の確率での表示となります。
* 誤タップ防止  
  この値にtrueを指定した場合、広告をタップした際にブラウザへ遷移するかどうかの確認アラートを表示します。

##### load/show

* loadInterADG

広告のロードを行います。

```cpp
ADGConnectionForAndroid::loadInterADG();
```

* showInterADG

広告の表示を行います。

```cpp
ADGConnectionForAndroid::showInterADG();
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
* ADGInterstitialClose；インタースティシャル広告を閉じたとき（表示されなかったとき）

### iOSとAndroidの併用例

iOS向けのコードとAndroid向けのコードの同一ファイルへの併記はプリプロセッサの使用を想定しています。

```cpp
#if (CC_TARGET_PLATFORM == CC_PLATFORM_ANDROID)
ADGConnectionForAndroid::initInterADG((char*)"18031" , 0 , 0 , 0 , false , false);
#elif (CC_TARGET_PLATFORM == CC_PLATFORM_IOS)
ADGConnectionForIOS::initInterADG((char*)"18031" , 0 , 0 , 0 , false , false , receiveAdMessage);
#endif
```
