# Amazon Publisher Services - Ad Generation Integration [Web]

Amazon Publisher ServicesとAd Generation SDKをWebで連携するためのマニュアルとなります。

> #### サービスご利用にあたって
> 本連携については、Amazon Publisher Servicesの登録がお済みのうえ、行って頂くようお願いいたします。  
> Amazon Publisher Servicesのドキュメント等、公式サイトよりご確認お願いいたいます。

## Ad Generation管理画面での広告枠設定

1. 対象枠でカスタムタグを作成する。
2. カスタムタグ認証情報として「Amazon Header Bidding」を選択する。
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
    /* ----- Begin Step 1 ----- */
    // Load the APS JavaScript Library
    !function(a9,a,p,s,t,A,g){if(a[a9])return;function q(c,r){a[a9]._Q.push([c,r])}a[a9]={init:function(){q("i",arguments)},fetchBids:function(){q("f",arguments)},setDisplayBids:function(){},targetingKeys:function(){return[]},_Q:[]};A=p.createElement(s);A.async=!0;A.src=t;g=p.getElementsByTagName(s)[0];g.parentNode.insertBefore(A,g)}("apstag",window,document,"script","//c.amazon-adsystem.com/aax2/apstag.js");
    
    // Initialize the Library
    apstag.init({
      pubID: '<pubID>',
      bidTimeout: 2e3
    });
    /* ----- End Step 1 ----- */
    
    /* ----- Begin Step 2 ----- */
    apstag.fetchBids({
      slots: [{
        slotID: '<ad-generation-adID>', // Ad Generation Ad ID
        slotName: '<ad-name>', // Ad name
        sizes: [[300, 250]]
      }], 
      timeout: 2e3
    }, function(bids) {
      /* ----- Begin Step 3 ----- */
      // Get bid response
      for (var i in bids) {
        switch (bids[i].slotID) {
          case '<ad-generation-adID>':
            // Create script element, then append it to under the target.
            var adgscript = document.createElement('script');
            adgscript.src = 'https://i.socdm.com/sdk/js/adg-script-loader.js?' +
              'id='+ bids[i].slotID +
              '&targetID=adg_' + bids[i].slotID + 
              '&adType=' + 'RECT' + // SP(320x50), BIG(320x100), TABLET(728×90), RECTANGLE(300x250)
              '&displayid=' + '1' + // 1:inline 9:overlay
              '&apsamznbid=' + bids[i].amznbid +
              '&apsamzniid=' + bids[i].amzniid +
              '&async=true&flexibleOL=true&tagver=2.0.0';
            document.getElementById('<ad-name>').appendChild(adgscript);
            break;
          default:
            break;
        }
      }
      /* ----- End Step 3 ----- */
    });
    /* ----- End Step 2 ----- */
  </script>
  ...
</head>
```

4. 広告を配置する場所に以下のようにdiv要素を定義します。
```html
<div id="<ad-name>"></div>
```

## Google Ad Managerとの併用

`apstag.fetchBids()` の実行までは同様で、`apstag.fetchBids()`のリクエストパラメータにGoogle Ad Manager用のパラメータを追加し、コールバックは`slotID`を使用し、リクエスト先を分岐してください。

```js
apstag.fetchBids({
  slots: [
    {
      slotID: '<ad-generation-adID>',
      slotName: '<ad-name>',
      sizes: [[300, 250]]
    },
    /* ----- Add Google Ad Manager parameters ----- */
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
    /* --------------------------------------------- */
  ], 
  timeout: 2e3
}, function(bids) {
  for (var i in bids) {
      switch (bids[i].slotID) {
        case '<ad-generation-adID>':
          var adgscript = document.createElement('script');
          adgscript.src = 'https://i.socdm.com/sdk/js/adg-script-loader.js?' +
            'id='+ bids[i].slotID +
            '&targetID=adg_' + bids[i].slotID + 
            '&adType=' + 'RECT' +
            '&displayid=' + '1' +
            '&apsamznbid=' + bids[i].amznbid +
            '&apsamzniid=' + bids[i].amzniid +
            '&async=true&flexibleOL=true&tagver=2.0.0';
          document.getElementById('<ad-name>').appendChild(adgscript);
          break;
        default:
          /* ----- 
             Set apstag targeting on googletag, 
             then trigger the first googletag request 
             in googletag's disableInitialLoad integration ----- */
          googletag.cmd.push(function(){
              apstag.setDisplayBids();
              googletag.pubads().refresh();
          });
          /* ----------------------------------------- */
          break;
      }
    }
});
```