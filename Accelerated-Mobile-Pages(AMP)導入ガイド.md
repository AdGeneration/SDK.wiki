## Accelerated Mobile Pages(AMP)での対応について
AMPに対応サイトでAd Generationの広告を表示したい場合は以下のようにamp-adタグを使用してください。

```
<amp-ad width=300 height=50
  type="adgeneration"
  data-id="広告枠ID">
</amp-ad>
```

### パラメータについて

amp-adタグの仕様については[公式ドキュメント](https://github.com/ampproject/amphtml/blob/master/builtins/amp-ad.md)をご覧ください。

Ad Generationは以下のパラメータを使用できます。

| パラメータ | 名前 | 例 | 備考 |
|----|----|----|----|
| width ＊ | 幅 | 300 | 広告枠の幅を指定します |
| height ＊ | 高さ | 50 | 広告枠の幅を指定します |
| type ＊ | 広告タイプ | "adgeneration" | 広告を識別するために"adgeneration"と指定してください。 |
| data-id ＊ | 広告枠ID | "12345" | 管理画面で発行されたIDを使用してください |
| data-targetid | 対象要素id | "adg-ad" | Ad Generationの広告枠div要素のidを指定します。|
| data-displayid | 広告表示形式 | "1" | 広告がページの中のどの位置に表示されるかを指定します。<br />1: ページ上部(デフォルト)<br />2: ページコンテンツ内<br />3: ページ下部 <br />9: オーバーレイ<br />|
| data-adtype | 広告種別 | "FREE" | 広告の大きさの種別を指定します。<br />SP: 320×50<br />TABLET: 728×90<br />BIG: 320×100<br />RECTANGLE: 320×100<br />FREE: width×height(デフォルト) |
| data-async | 非同期 | "false" | 現状デフォルトの"false"のまま使用します。 |
| data-option | オプション | "key1=value1&key2=value2" | 任意のパラメータを指定します。現状使用していません。 |
＊必須パラメータ

### レスポンシブデザイン時の注意点
```layout=responsive``` のパラメータを使用することで、iframeの大きさをwindowの大きさに合わせて変化させることが出来ますが、
バナー広告はレスポンシブ対応していませんのでご注意ください。

### アドネットワークのHTTPS対応について
AMPで配信されるアドネットワークの広告はHTTPSが必須となるため、HTTPSに対応していないアドネットワークは配信対象外となります。