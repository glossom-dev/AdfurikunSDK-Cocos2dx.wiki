# Adfurikun SDKのアップデート方法

## 共通
- adfurikunPlugin_Cocos2dxは、アドフリくんiOS・Android SDKをCocos2dx環境で利用する為のプラグイン部分になります。
- adfurikunPlugin_Cocos2dxが更新されていない場合でも、アドフリくんiOS・Android SDKが更新された際はiOS・Android SDKのみを更新頂く事を想定しております。

## Android
### アドフリくん Android SDK を更新する
Android マニュアルの[アドフリくんSDKの更新](https://github.com/glossom-dev/AdfurikunSDK-Android/wiki/アドフリくんSDKの更新)のページに倣って対応してください。

### アドフリくん Cocos2dx SDK を更新する
- [アドフリくん管理画面のダウンロードページ](https://adfurikun.jp/adfurikun/download)からダウンロードした<br>
  Cocos2dx SDK(`adfurikunSDK_Cocos2dx_moviereward_{バージョン番号}.zip`)を展開してください。
- 展開後、使用するCocos2d-xのバージョンに応じて、下記の手順に沿って対応してください。

#### バージョン2系(2.x.x)の場合
- 展開したフォルダ内の`AdfurikunSampleCocos2dx/Classes/v2/adfurikun`フォルダを、<br>
  アプリのプロジェクトの`Classes`フォルダ内にコピーしてください。<br>
  ※既にプロジェクトの`Classes`フォルダ内に`adfurikun`フォルダが存在する場合、先に削除してください。
- 展開したフォルダ内の`AdfurikunSampleCocos2dx/proj.android-studio_v2/app/src/jp`フォルダを、<br>
  アプリのプロジェクトの`src`フォルダ内にコピーしてください。<br>
  ※既にプロジェクトの`src`フォルダ内に`jp/tjkapp/adfurikun`フォルダが存在する場合、先に削除してください。

#### バージョン3系(3.x.x)の場合
- 展開したフォルダ内の`AdfurikunSampleCocos2dx/Classes/v3/adfurikun`フォルダを、<br>
  アプリのプロジェクトの`Classes`フォルダ内にコピーしてください。<br>
  ※既にプロジェクトの`Classes`フォルダ内に`adfurikun`フォルダが存在する場合、先に削除してください。
- 展開したフォルダ内の`AdfurikunSampleCocos2dx/proj.android-studio_v3/app/src/jp`フォルダを、<br>
  アプリのプロジェクトの`src`フォルダ内にコピーしてください。<br>
  ※既にプロジェクトの`src`フォルダ内に`jp/tjkapp/adfurikun`フォルダが存在する場合、先に削除してください。

### ProGuard の更新
ProGuardを有効にしている場合、**proguard-rules.pro**に記載されたアドフリくんSDK関連の設定を<br>
[ProGuardの設定](https://github.com/glossom-dev/AdfurikunSDK-Cocos2dx/wiki/SDKの導入#4-proguardの設定)の記載の通りに更新してください。

## iOS
### アドフリくんiOS SDKを更新する
- CocoaPodsを利用している場合は、「AdfurikunSDK-iOS」のバージョンを更新して導入して下さい。詳細は[こちら](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/アドフリくんSDKの導入)
- 手動で導入している場合は、iOSマニュアルの[AdfurikunSDKのアップデート](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/アドフリくんSDKの更新)を参考に更新して下さい。
  - 手動でiOS SDKを入れ替えた場合、Compile Flags の 「-fobjc-arc」がクリアされますので、再度設定する必要があります。

### アドフリくんCocosプラグインを更新する
1. 管理画面のダウンロードページからCocos2dx SDKをダウンロードします。
2. 「Classes/adfurikun/ADFMovieReward.h」を既存のファイルと入れ替えてください。
3. 「proj.ios_mac/ios/adfurikun」以下のファイルを全て、プロジェクトの既存のファイルと入れ替えてください。
