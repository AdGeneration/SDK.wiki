# Titanium Module インタースティシャル広告

## はじめに

Titanium Mobileでの開発に必要な環境がインストールされていることを前提としています。  

### 対応バージョン

|platform|version|
|----|----|
|Titanium SDK|3.5|
|iOS|7.1+|
|Android|2.3.3+|

### 導入の流れ

1. プロジェクトにモジュールを追加します  
↓  
2. Google Play Servicesの設定を行います    
↓  
3. 例を参考に広告表示の実装を行います  

## 1. プロジェクトにモジュールを追加する ~ 2. Google Play Servicesを設定する

[Titanium Module Getting Started / バナー広告](./Banner_Ad_Titanium)からご確認ください。

## 3. 広告表示を実装する

**モジュールの読み込み**

```js
var adgni = require('com.socdm.d.adgeneration.plugin.ti.adgni');
```

**createViewメソッドの呼び出し**

```js
var adgview = adgni.createView({
  iosInterLocationId:"18031",
  aosInterLocationId:"18031",
  backgroundType:2,
  closeButtonType:2,
  span:0,
  isPercentage:0,
  isPreventAccidentClick:0
});
```

パラメータは以下の通りです。

* iosLocationId

  管理画面から発行されたiOSアプリ向けのIDを設定します。  
  "18031"を設定すると掲載イメージが確認できます。（テストIDですのでそのままリリースしないようにしてください）

* aosLocationId

  管理画面から発行されたAndroidアプリ向けのIDを設定します。  
  "18031"を設定すると掲載イメージが確認できます。（テストIDですのでそのままリリースしないようにしてください）

* backgroundType

  背景を切り替える場合、この番号を指定します。  
  デザインは、[iOS インタースティシャル広告](./Interstitial_Ad_iOS) または、[Android インタースティシャル広告](./Interstitial_Ad_Android) からご確認ください。

* closeButtonType

  閉じるボタンを切り替える場合、この番号を指定します。  
  デザインは、[iOS インタースティシャル広告](./Interstitial_Ad_iOS) または、[Android インタースティシャル広告](./Interstitial_Ad_Android) からご確認ください。

* span

  表示間隔です。  
  たとえば2を指定した場合、広告の表示は3回に1回（表示間隔が2）となります。

* isPercentage

  この値に1を指定した場合、Spanがパーセンテージとして扱われます。  
  （デフォルトは0：無効）

  たとえば、IsPercentageを1にしてSpanを50にした場合、50%の確率で広告の表示が行われます。

* isPreventAccidentClick

  1を指定した場合、広告をタップした際にブラウザへ遷移するかどうかの確認アラートを表示します。
  （デフォルトは0：無効）

### 広告表示サンプルコード

* Windowの生成〜広告のaddまで。
* Titanium Classicでの開発を前提としたコード例です。  
  Alloyで開発する場合も広告表示の手順そのものに変更はありません。

```js
var win = Ti.UI.createWindow({
    title:'Window',
    backgroundColor:'white'
});
win.open();

var adgni = require('com.socdm.d.adgeneration.plugin.ti.adgni');

var adgview = adgni.createView({
  iosInterLocationId:"18031",
  aosInterLocationId:"18031",
  backgroundType:2,
  closeButtonType:2,
  span:0,
  isPercentage:0,
  isPreventAccidentClick:0
});

win.add(adgview);

adgview.initInterADG();
adgview.showInterADG();
```

### 用意されたメソッド

以下のメソッドが用意されています。

* initInterADG

  広告の生成時に呼び出します。

* finishInterADG

  広告の終了時に呼び出します。

* showInterADG

  広告の表示を行います。
  loadInterADGが呼ばれていないときは合わせてロードも行います。

* loadInterADG

  広告のロードのみを行います。
  表示のためにはshowInterADGの呼び出しが必要です。

* dismissInterADG

  表示されている広告を閉じます。

### イベントの受け取り

  以下のイベントの受け取りが可能です。

* ADGReceiveAd

  広告を受信したとき

* ADGFailedToReceiveAd

  広告の受信に失敗したとき

* ADGInterstitialClose

  広告を閉じたとき

### イベント受け取りコード例

```js
adgview.addEventListener('ADGReceiveAd', function(e){
    Ti.API.info(e.message);
});
adgview.addEventListener('ADGFailedToReceiveAd', function(e){
    Ti.API.info(e.message);
});
adgview.addEventListener('ADGInterstitialClose', function(e){
    Ti.API.info(e.message);
});
```
