# targetSDKVersionが31以上のアプリでビルドする場合の対応について

## Ad Generation Android SDK について

AndroidではtargetSDKVersion 31以降のプロジェクトの場合に、
AAID(広告ID)の取得に関する制限が2021年後半から2022年初めにかけて段階的に実施されるということがGoogle社から案内されております。

引き続き、targetSDKVersionを31以上に指定したプロジェクトにて、従来どおりAAID(広告ID)を取得したい場合は、
以下のようにAndroidManifest.xmlで Google Play 開発者サービスの標準の権限について追加いただく必要があります。

```AndroidManifest.xml
<?xml version="1.0" encoding="utf-8"?>
<manifest ... >
    <uses-permission android:name="com.google.android.gms.permission.AD_ID"/>
    <application ...
        ...
    </application>
</manifest>
```
[※広告 ID - Play Console ヘルプ](https://support.google.com/googleplay/android-developer/answer/6048248?hl=ja)
