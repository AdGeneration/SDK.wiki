## 目次

### I. SDK設置方法

1. [設置方法](./BrowserSDK導入ガイド#1-設置方法)
2. [パラメータ設定値](./BrowserSDK導入ガイド#2-パラメータ設定値)

## I. SDK設置方法

### 1. 設置方法

管理画面から発行されたアドタグをページ内の広告を表示したい位置に貼り付けて下さい。  

    <script language="JavaScript" type="text/javascript">
      var locs = "9003";
      var displaytype = 1;
      var adtype = "SP";
      var random = new Date();
      var js_url = 'http://bigman-test.scaleout.jp/sdk/js/adg-script-client.js?id=' +
          locs + '&rnd=' + random.getTime() +
          '&displayid=' + displaytype +
          '&adType=' + adtype;
      document.write('<sc' + 'ript language="JavaScript" type="text/javascript" src="' + js_url + '">');
      document.write('</sc' + 'ript>');
    </script>
    
### 2. パラメータ設定値

SDKに設定可能な値は以下のようになります。  
以下の設定値はアドタグ内の`js_url`変数のパラメータとして設定して下さい。

**targetID**

こちらで設定頂いたIDが広告枠のIDになります。  
広告枠のIDをCSS等でご利用になられたい場合にご利用下さい。  
`targetID`が指定されていない場合、広告枠のIDはSDK内で自動的に設定されます。

```
js_url += '&targetID=target';
```