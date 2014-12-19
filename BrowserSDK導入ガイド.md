## 1. 実装方法

表示されたアドタグをページ内の広告を表示したい位置に貼り付けて下さい。

    <script src="http://i.socdm.com/sdk/js/adg-script-loader.js?id=広告枠ID&targetID=targetID&displayid=1&adType=SP&async=false&tagver=2.0.0"></script>

※"広告枠ID"は管理画面で発行されたIDに置き換えてからご使用ください。  
※審査完了前に広告の掲載イメージをご確認頂く際は、"広告枠ID"を"10722"としてご使用下さい。  

## 2. SDK設定値

SDKに設定可能な値は以下のようになります。  

**targetID**  

こちらで設定頂いたIDが広告枠のコンテナ(divタグ)のIDになります。  
同じ広告枠IDを使用して複数の広告を設置したい場合や、広告枠コンテナのIDをCSS等でご利用になられたい場合にご利用下さい。  

targetIDが指定されていない場合、広告枠のIDはSDK内で自動的に設定されます。  