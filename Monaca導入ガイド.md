## 公式

https://ja.monaca.io/

## 対応開発環境

- Cordovaバージョン
  - CLIバージョン6.2.0
  - iOSプラットフォーム4.2.0
  - Androidプラットフォーム5.1.1

## 対応動作機種
- iOS 8以上
- Android 4.0以上

## 注意

- 広告のローテーションは使用しないでください。
- 広告タグでの実装のためSDK連携には非対応となります。  
Webで表示可能なアドネットワークのみ対応となります。  
無事に動作しないケースがありました場合はご連絡ください。

## 設定

- 設定 -> Cordovaプラグインの管理より、InAppBrowserを有効にしてください。
- 全ドメインを許可する場合は下記の設定となります。
  - プロジェクト直下にあるconfig.xmlの<wiget>内に下記追記します。  
	`<access origin="*"/>`  
	詳しくは下記ご参照ください。  
	<https://ja.onsen.io/blog/monaca-app-security-tips/>

## 実装例

### 実装

#### AdGeneration広告作成メソッドの呼び出しの記述

下記コードをそのままHTMLに貼付けるかjavascriptファイルとして保存して読み込んで下さい。  
また、サンプルプロジェクトでは別ファイルにして *AdGeneration.js* として呼び出しています。

```javascript
function makeADGTag(adid , divid, width, height){
    var adg = document.getElementById(divid);
    var script = document.createElement('script');
    script.type = 'text/javascript';

    // async=trueにすることによって非同期に対応されます
    script.src ='https://i.socdm.com/sdk/js/adg-script-loader.js?id=' + adid + '&adType=FREE&width='+ width +'&height='+ height +'&displayid=0&targetID=adgAd_' + divid + '&async=true';

    if(adg != null){
        adg.appendChild(script);
    }
    adg.style.display = 'none';
    var count = 0;
    var timer = setInterval(function checkAd(){
        count++;
        if(count > 100){
            clearInterval(timer);
            return;
        }
        if(checkADGTag(adg) === true){
            clearInterval(timer);
            adg.style.display = 'inline';
        }
    },100);
}

// aタグを探す
function checkADGTag(obj){
    var links = obj.getElementsByTagName('a');
    var frms = obj.getElementsByTagName('iframe');
    if(links.length > 0){
        makeADGLink(links);
        return true;
    }

    var res = false;
    for(var i = 0; i < frms.length; i++){
        if(checkADGTag(frms[i].contentWindow.document) === true){
            res = true
        }
    }
    return res;
}

// aタグを置換する
function makeADGLink(arr){
    for(var i = 0; i < arr.length; i++){
        (function(a) {
            var href = a.href;
            a.href = '#';
            a.onclick = function(){
                var ref = window.open(href, '_system');
                return false;
            }
        })(arr[i]);
    }
}
```

#### bodyへの記述

- 広告を表示する位置にapp内でユニークになるようなidをセットしたdivを記述します。  
  ```<div id = "adg_10722"></div>```などです。
- ページの読み込みが終わった箇所にて下記の様に`makeADGTag(広告枠ID, 対象DivタグID, 広告の横サイズ, 広告の縦サイズ)`を呼んで下さい。広告枠IDはAdGenerationの管理画面より取得できます。

下記が記述例となります。（広告枠IDはこのままではなく実際のものに変えてください。）

```html
 <!-- headタグ内に記述 -->
 <script type="text/javascript" src="js/AdGeneration.js"></script>
 <script type="text/javascript">
   ons.ready(function() {
     makeADGTag('10722','adg_10722', '320', '50');
   });
 </script>
 <!-- headタグ内に記述ここまで -->

 <div id="adg_10722"></div> <!-- 任意の箇所に設置 -->
```
