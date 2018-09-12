# MoPub バナー広告 / インタースティシャル広告 SDK連携 Unity

## はじめに

MoPubのSDKと連携し、MoPubで配信されている広告を表示することができます。
開発環境にUnity2017を使用していることを前提とします。  
また、UnityプロジェクトでAd Generation SDKを導入済みで、バナー広告またはインタースティシャル広告の実装を行ってください。  
以降はMoPubSDKとの連携のみの手順になります。

## MoPub SDKの導入

MoPubのGitHubページからソースコードをダウンロードしてください。  
https://github.com/mopub/mopub-unity-sdk
```
git clone https://github.com/mopub/mopub-unity-sdk
git submodule init
git submodule update
```

### iOS

`mopub-unity-sdk/unity/MoPubUnityPlugin/Assets/Plugins/iOS/mopub` にある静的ライブラリ(.a)と、bundleファイルを取得します。
```
MoPub.bundle
libMoPubSDK.a
```

次に `mopub-unity-sdk/mopub-ios-sdk/MoPubSDK` からヘッダーファイル(.h)を全て取得します。

各ファイルをプロジェクトに追加してください。
```
Assets/plugins/iOS/MoPubSDK
├── libMoPubSDK.a
├── MoPub.bundle
├── MoPub.h
...
└── MP*.h
```

### Android

`mopub/mopub-unity-sdk/unity/MoPubUnityPlugin/Assets/Plugins/Android/mopub/libs` にある以下のjarファイルをプロジェクトに追加してください。
```
Assets/plugins/Android
├── mopub-sdk-banner.jar
├── mopub-sdk-base.jar
├── mopub-sdk-interstitial.jar
├── mopub-sdk-rewardedvideo.jar
├── mopub-unity-plugins.jar
└── mopub-volley-1.1.0.jar
```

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