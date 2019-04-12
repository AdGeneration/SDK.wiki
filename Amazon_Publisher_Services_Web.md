# Amazon Publisher Services - Ad Generation Integration [Web]

Amazon Publisher Services(APS)とAd Generation SDKをWebで連携するためのマニュアルとなります。

> #### サービスご利用にあたって
> 本連携については、Amazon Publisher Servicesの登録がお済みのうえ、行って頂くようお願いいたします。  
> Amazon Publisher Servicesのドキュメント等、公式サイトよりご確認お願いいたいます。

## Ad Generation管理画面での広告枠設定

1. 対象枠でカスタムタグを作成します。
2. カスタムタグ認証情報として「Amazon Header Bidding」を選択します。
3. アドネットワーク名を入力する。こちらは表示にのみ使用されます。
4. Key/CPMを設定します。

## Amazon Publisher Services SDKの導入

1. Amazon Publisher ServicesのJavaScriptライブラリ(`apstag`)をロードし、  `apstag.init()` を実行します。
2. `apstag.fetchBids()`でを実行します。
3. `apstag.fetchBids()`のコールバック内で、Ad GenerationのJavaScriptタグの生成を行います。

```html
<head>
...
<script>
  // APSのJavaScriptライブラリをロード
  !function(a9,a,p,s,t,A,g){if(a[a9])return;function q(c,r){a[a9]._Q.push([c,r])}a[a9]={init:function(){q("i",arguments)},fetchBids:function(){q("f",arguments)},setDisplayBids:function(){},targetingKeys:function(){return[]},_Q:[]};A=p.createElement(s);A.async=!0;A.src=t;g=p.getElementsByTagName(s)[0];g.parentNode.insertBefore(A,g)}("apstag",window,document,"script","//c.amazon-adsystem.com/aax2/apstag.js");
  
  // APS初期化
  apstag.init({
    pubID: '<pubID>',
    bidTimeout: 2e3
  });
  
  // APS bidリクエスト
  apstag.fetchBids({
    slots: [{
      slotID: '<ad-generation-adID>', // 広告枠ID
      slotName: '<ad-name>', // 任意の広告枠名
      sizes: [[300, 250]]
    }], 
    timeout: 2e3
  }, function(bids) {
    if (!bids || bids.length === 0) {
      // bidが空の場合の処理をここに記述ください。記述がない場合は広告が表示されません。

      // Ad Generationでの実装例
      // var adgscript = document.createElement('script');
      //   adgscript.src = 'https://i.socdm.com/sdk/js/adg-script-loader.js?' +
      //   'id=' + '<ad-generation-adID>' +
      //   '&targetID=adg_' + '<ad-generation-adID>' + 
      //   '&adType=' + 'RECT' + // SP(320x50), LARGE(320x100), TABLET(728×90), RECT(300x250)
      //   '&displayid=' + '1' + // 1:inline 9:overlay
      //   '&async=true&flexibleOL=true&autoPadding=true&tagver=2.0.0';
          
      // document.getElementById('aps-div').appendChild(adgscript);

      return;
    }
    bids.forEach(function(bid) {
      switch (bid.slotID) {
        case '<ad-generation-adID>':
          // scriptタグを生成
          var adgscript = document.createElement('script');
          adgscript.src = 'https://i.socdm.com/sdk/js/adg-script-loader.js?' +
            'id='+ bid.slotID +
            '&targetID=adg_' + bid.slotID + 
            '&adType=' + 'RECT' + // SP(320x50), LARGE(320x100), TABLET(728×90), RECT(300x250)
            '&displayid=' + '1' + // 1:inline 9:overlay
            '&apsamznbid=' + bid.amznbid +
            '&apsamzniid=' + bid.amzniid +
            '&async=true&flexibleOL=true&autoPadding=true&tagver=2.0.0';
          
          // scriptタグを挿入
          document.getElementById('aps-div').appendChild(adgscript);
          break;
        default:
          break;
      }
    });
  });
</script>
...
</head>
<body>
...
<!-- 広告を配置する場所にdiv要素を追加 -->
<div id="aps-div"></div>
...
</body>
```


## Google Ad Managerとの併用

`apstag.fetchBids()` の実行までは同様で、リクエストパラメータにGoogle Ad Manager用のパラメータを追加し、コールバック内の任意のタイミングでGoogle Ad Manager用のコードを実行してください。

```js
apstag.fetchBids({
  slots: [

    ...

    {
        slotID: 'div-gpt-ad-1475102693815-0',
        slotName: '12345/box-1',
        sizes: [[300, 250], [300, 600]]
    },
    {
        slotID: 'div-gpt-ad-1475185990716-0',
        slotName: '12345/leaderboard-1',
        sizes: [[728 ,90]]
    },

    ...

  ], 
  timeout: 2e3
}, function(bids) {

  ...

  /* 
    Set apstag targeting on googletag, 
    then trigger the first googletag request 
    in googletag's disableInitialLoad integration
  */
  googletag.cmd.push(function(){
      apstag.setDisplayBids();
      googletag.pubads().refresh();
  });

  ...

});
```