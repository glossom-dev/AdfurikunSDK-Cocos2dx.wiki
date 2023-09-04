## SDK導入方法

## 1. adfurikunPlugin_Cocos2dxを管理画面からダウンロード
[アドフリくん管理画面のダウンロードページ](https://adfurikun.jp/adfurikun/download)からCocos2dx SDKをダウンロードします。

## 2. adfurikunPlugin_Cocos2dxをXcodeに導入
使用するCocos2dxのバージョンが3.x.xの場合は、パッケージ内の**Classes/v3/adfurikun/ADFMovieReward.h**をXcodeにドラッグ&ドロップします。<br>
Cocos2dxのバージョンが2.x.xの場合は、パッケージ内の**Classes/v2/adfurikun/ADFMovieReward.h**をXcodeにドラッグ&ドロップします。<br>
「Add to targets」で対象のプロジェクトを選択してFinishを押下します。

![Android Studio](images/setting/iOS/1-1-1.png)

2. **pro.ios_mac/ios/adfurikun**ディレクトリをXcodeにドラッグ&ドロップします。<br>
「Add to targets」で対象のプロジェクトを選択してFinishを押下します。

![Android Studio](images/setting/iOS/1-1-2.png)

## 3. アドフリくんiOS SDKを導入

<details>
    <summary><u><b>CocoaPodsを利用する場合</b></u></summary>
    <br>
iOSマニュアルの<a href="[https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/CocoaPodsを利用する場合](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/アドフリくんSDKの導入#cocoapodsを使う場合)">CocoaPodsを利用する場合</a>を参考に導入して下さい。

### トラブルシューティング
### pod install で警告が出力された場合について
pod installで以下のような警告が出力された場合<br>
![Android Studio](images/setting/iOS/1-1-5.png)<br>
XcodeのTARGETS > Build Phases の以下設定に`$(inherited)`を追加する必要があります。
```
・GCC_PREPROCESSOR_DEFINITIONS
・LIBRARY_SEARCH_PATHS
・VALID_ARCHS
・OTHER_LDFLAGS
```
![Android Studio](images/setting/iOS/1-1-6.png)

</details>

<details>
    <summary><u><b>手動で導入する場合</b></u></summary>
    <br>
<a href="https://adfurikun.jp/adfurikun/download">アドフリくん管理画面のダウンロードページ</a>からiOS SDKをダウンロードします。<br>
iOSマニュアルの<a href="https://github.com/gree-glossom/gls-adfurikunsdk-ios-manual/wiki/手動で追加する場合">手動で追加する場合</a>を参考に導入して下さい。

### トラブルシューティング
#### アドネットワークファイルでのビルドエラーについて

[ARC環境でない場合]Build Phases > Compile Sourcesを展開して、全てのアドネットワークファイルのCompile Flags に **-fobjc-arc** を設定して下さい。

![Android Studio](images/setting/iOS/1-1-4.png)

</details>
