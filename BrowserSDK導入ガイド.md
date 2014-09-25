## 目次

**I. BrowserSDKについて**

1. [コンテンツと同時に広告を表示するタイプ](./BrowserSDK導入ガイド#1-コンテンツと同時に広告を表示するタイプ)  
2. [コンテンツを表示した後に広告を表示するタイプ](./BrowserSDK導入ガイド#2-コンテンツを表示した後に広告を表示するタイプ)

**II. コンテンツと同時に広告を表示するタイプの実装方法**

1. [実装方法](./BrowserSDK導入ガイド#1-実装方法)  
2. [SDK設定値](./BrowserSDK導入ガイド#2-SDK設定値)

**III. コンテンツを表示した後に広告を表示するタイプの実装方法**

1. [実装方法](./BrowserSDK導入ガイド#1-実装方法-1)  
2. [SDK設定値](./BrowserSDK導入ガイド#2-SDK設定値-1)

## I. BrowserSDKについて

Webサイトの構成に合わせ、下記の2種類の広告タグをご用意しております。  

### 1. コンテンツと同時に広告を表示するタイプ

コンテンツ表示のタイミングに合わせて広告リクエストをするため、広告表示スピードが速くなります。  
コンテンツと同時に広告を表示するため、コンテンツ表示速度に影響がある場合がございます。  

### 2. コンテンツを表示した後に広告を表示するタイプ

コンテンツを優先して表示した後に広告を表示するため、ユーザービリティに配慮した広告タグとなります。  
1. と比較して広告表示速度が遅くなるため、一般的に収益性が 1. より低くなる傾向があります。  

次項でそれぞれの広告の実装方法について解説します。  

## II. コンテンツと同時に広告を表示するタイプの実装方法

### 1. 実装方法

管理画面のタグ取得ページ内で「1. コンテンツと同時に広告を表示するタイプ」を選択して下さい。  
表示されたアドタグをページ内の広告を表示したい位置に貼り付けて下さい。  

    <div id="targetID" style="width: 320px; height: 50px; position: relative; text-align: center; overflow: hidden; margin: 0 auto;">
      <iframe id="targetID_iframe" width="320px" height="50px" scrolling="no" style="border: none; overflow: hidden; margin: 0 auto;">
      </iframe>
    </div>
    <script type="text/javascript">
      var random = new Date().getTime();
      var script = document.createElement('script');
      script.type = 'text/javascript';
      script.src = 'http://i.socdm.com/sdk/js/adg-script-client.js?id=広告枠ID&displayid=1&adType=SP&targetID=targetID&acl=off&tagver=1.0.3&rnd=' + random;
      var adcon = document.getElementById('targetID');
      adcon.parentNode.insertBefore(script, adcon);
    </script>

※"広告枠ID"は管理画面で発行されたIDに置き換えてからご使用ください。  
※審査完了前に広告の掲載イメージをご確認頂く際は、"広告枠ID"を"10722"としてご使用下さい。  

### 2. SDK設定値

SDKに設定可能な値は以下のようになります。  

**targetID**  

こちらで設定頂いたIDが広告枠のコンテナ(divタグ)のIDになります。  
同じ広告枠IDを使用して複数の広告を設置したい場合や、広告枠コンテナのIDをCSS等でご利用になられたい場合にご利用下さい。  
targetIDが指定されていない場合、広告枠のIDはSDK内で自動的に設定されます。  

コンテンツと同時に広告を表示するタイプの実装方法では4箇所設定箇所がありますが全て同じ値を設定して下さい。  
以下のコード内の${targetID}を任意の値に書き換えてご使用下さい。  

・ **広告枠コンテナ(divタグ)のID (1行目)**

    <div id="${targetID}" style="width: 320px; height: 50px; position: relative; text-align: center; overflow: hidden; margin: 0 auto;">

・ **iframeのID (2行目)**

    <iframe id="${targetID}_iframe" width="320px" height="50px" scrolling="no" style="border: none; overflow: hidden; margin: 0 auto;">

・ **scriptのパラメータ (9行目)**

    script.src = 'http://i.socdm.com/sdk/js/adg-script-client.js?id=広告枠ID&displayid=1&adType=SP&targetID=${targetID}&acl=off&tagver=1.0.3&rnd=' + random;

・ **広告枠コンテナ取得箇所のID (10行目)**

    var adcon = document.getElementById('${targetID}');

## III. コンテンツを表示した後に広告を表示するタイプの実装方法

### 1. 実装方法

管理画面のタグ取得ページ内で「2. コンテンツを表示した後に広告を表示するタイプ」を選択して下さい。  
表示されたアドタグをページ内の広告を表示したい位置に貼り付けて下さい。  

    <script language='JavaScript' type='text/javascript'>
      var locs = "広告枠ID";
      var displaytype = 1;
      var adtype = "SP";
      var random = new Date();
      var js_url = 'http://i.socdm.com/sdk/js/adg-script-client.js?id=' +
          locs + '&rnd=' + random.getTime() +
          '&displayid=' + displaytype +
          '&adType=' + adtype;
      document.write('<sc' + 'ript language="JavaScript" type="text/javascript" src="' + js_url + '">');
      document.write('</sc' + 'ript>');
    </script>

※審査完了前に広告の掲載イメージをご確認頂く際は、"広告枠ID"を"10722"としてご使用下さい。  

### 2. SDK設定値

SDKに設定可能な値は以下のようになります。   

**targetID**

こちらで設定頂いたIDが広告枠のコンテナ(divタグ)のIDになります。  
同じ広告枠IDを使用して複数の広告を設置したい場合や、広告枠コンテナのIDをCSS等でご利用になられたい場合にご利用下さい。  
targetIDが指定されていない場合、広告枠のIDはSDK内で自動的に設定されます。  

以下のコード内の${targetID}を任意の値に書き換えてご使用下さい。  

    js_url += '&targetID=${targetID}';