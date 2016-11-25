# iOS SDK導入時のApp Transport Security(ATS)対応について

## Ad Generation iOS SDK v2.4.1以前について

Ad GenerationのiOS SDKは2.1.1(2015年8月6日リリース)にてAd Generationのサーバとの通信に関してはATS対応完了しております。  
しかし、広告配信事業社(アドネットワーク・DSP事業社)につきましては、http通信のみの事業社もあるため、
Info.plistでATSを無効化することにより、http通信のみの事業社の広告配信も可能として頂いております。

```xml
<key>NSAppTransportSecurity</key>
<dict>
	<key>NSAllowsArbitraryLoads</key>
  <true/>
</dict>
```

#### ATSを有効にしたい場合
v2.4.1では、`loadRequest`より前に以下のメソッド呼び出しをして頂くことで広告配信事業社(アドネットワーク・DSP事業社)についても、https通信で行うように変更することができます。  
ただし、アドネットワークの配信にGunosyAdsが含まれている場合はATSを無効にしてください。

---
ADGManagerViewController
```objective-c
- (void)setSSLMode:(BOOL)isSSL;
```
**Parameters**  
- *isSSL*  
  YES: httpsで通信します NO: httpで通信します  

---

## Ad Generation iOS SDK v2.4.2以降について

Appleは2017年1月より、App Storeに公開するアプリについてはATS必須とすることを発表しております。  
Ad GenerationのiOS SDKはv2.4.2以降より、広告配信事業社(アドネットワーク・DSP事業社)との通信についてもhttps通信で行います。  
（`setSSLMode:`の呼び出しは不要になります。）

## ATSを有効にしている場合のFIVEの配信について

FIVEを配信するためには、以下のように`fivecdm.com`ドメインをinfo.plistに記載して頂く必要がございます。

```xml
<key>NSAppTransportSecurity</key>
<dict>
  <key>NSExceptionDomains</key>
  <dict>
    <key>fivecdm.com</key>
    <dict>
      <key>NSExceptionAllowsInsecureHTTPLoads</key>
      <true/>
    </dict>
  </dict>
</dict>
```

## iOS 10 以降について

iOS 10では、新たに `NSAllowsArbitraryLoadsInWebContent` のキーが追加されUIWebViewのHTTP通信を許容することが出来ます。  
MillennialMedia, InMobiを配信する, もしくはカスタムタグを使用してhttp通信で広告配信をご希望の場合は、以下の設定をinfo.plistにして頂く必要がございます。  
（iOS 9以前のバージョンでは`NSAllowsArbitraryLoadsInWebContent` のキーは対応しておりません）

```xml
<key>NSAppTransportSecurity</key>
<dict>
  <key>NSAllowsArbitraryLoadsInWebContent</key>
  <true/>
</dict>
```

## 参照
[Information Property List Key Reference](https://developer.apple.com/library/content/documentation/General/Reference/InfoPlistKeyReference/Articles/CocoaKeys.html)
