# Androidアプリにて　targetSDKVersionが28以上でビルドする場合の SDK導入時の対応について

## Ad Generation Android SDK について
 
AndroidではtargetSDKVersion 28以降でhttp通信に関する制限が加えられており、下記のケースでAndroid Pie(9.0)において広告が表示されないことが想定されます。

- カスタムタグを含むタグ配信でhttpの呼び出しが発生する場合
- 連携先SDKが最新ではない場合

> 参考：[フレームワーク セキュリティの変更](https://developer.android.com/about/versions/pie/android-9.0-changes-28?hl=JA#framework-security-changes)

targetSDKVersionを27以下としていただくことで回避可能ですが、今後targetSDKVersionを28以上が必須化されることがGoogleより発表されております。  
cleartextTrafficPermittedをtrueに変更してhttp通信を許可していただくことで、targetSDKVersionを変更せずにhttp通信の事業社の広告配信が可能となります。

```AndroidManifest.xml
<?xml version="1.0" encoding="utf-8"?>
<manifest ... >
    <application android:networkSecurityConfig="@xml/network_security_config"
                    ... >
        ...
    </application>
</manifest>
```

```res/xml/network_security_config.xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <base-config cleartextTrafficPermitted="true">
</network-security-config>
```
