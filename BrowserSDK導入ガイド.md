## 目次

**I. SDK設置方法**

1. [設置方法](./BrowserSDK導入ガイド#1-設置方法)
2. [パラメータ設定値](./BrowserSDK導入ガイド#2-パラメータ設定値)

## I. SDK設置方法

### 1. 設置方法

管理画面から発行されたアドタグをページ内の広告を表示したい位置に貼り付けて下さい。  

    <script language="JavaScript" type="text/javascript">
      var locs = "広告枠ID";
      var displaytype = 1;
      var adtype = "SP";
      var random = new Date();
      var js_url = 'http://d.socdm.com/sdk/js/adg-script-client.js?id=' +
          locs + '&rnd=' + random.getTime() +
          '&displayid=' + displaytype +
          '&adType=' + adtype;
      document.write('<sc' + 'ript language="JavaScript" type="text/javascript" src="' + js_url + '">');
      document.write('</sc' + 'ript>');
    </script>
    
※審査完了前に広告の掲載イメージをご確認頂く際は、"広告枠ID"を"10722"としてご使用ください。

### 2. パラメータ設定値

SDKに設定可能な値は以下のようになります。  

**targetID**

こちらで設定頂いたIDが広告枠のIDになります。  
広告枠のIDをCSS等でご利用になられたい場合にご利用下さい。  
`targetID`が指定されていない場合、広告枠のIDはSDK内で自動的に設定されます。

```
js_url += '&targetID=containerid';
```