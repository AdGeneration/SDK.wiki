# MoPub バナー広告 / インタースティシャル広告 SDK連携 Unity

## はじめに

MoPubのSDKと連携し、MoPubで配信されている広告を表示することができます。
開発環境にUnity2017を使用していることを前提とします。  
また、UnityプロジェクトでAd Generation SDKを導入済みで、バナー広告またはインタースティシャル広告の実装を行ってください。  
以降はMoPubSDKとの連携のみの手順になります。

## MoPub SDKの導入

MoPubのGitHubページからソースコードをダウンロードしてください。  
https://github.com/mopub/mopub-unity-sdk

`mopub-unity-plugin` にある`MoPubUnity.unitypackage`から全てのファイルをimportして下さい。

## Ad Generation MoPub アダプターの導入

[MoPub-Banner_Interstitial_Ad_iOS](./MoPub-Banner_Interstitial_Ad_iOS)  
[MoPub-Banner_Interstitial_Ad_Android](./MoPub-Banner_Interstitial_Ad_Android)

それぞれダウンロードし、以下のように配置してください。

```
Assets/plugins/
├── Android
│   ├── adg-mopubadapter-1.0.0.aar
└── iOS
    └── ADGMoPub.framework
```