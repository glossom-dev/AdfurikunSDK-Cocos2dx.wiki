# アドフリくんSDKの更新方法

## 共通
- adfurikunPlugin_Cocos2dxは、アドフリくんiOS・Android SDKをCocos2dx環境で利用する為のプラグイン部分になります。
- adfurikunPlugin_Cocos2dxが更新されていない場合でも、アドフリくんiOS・Android SDKが更新された際はiOS・Android SDKのみを更新頂く事を想定しております。

## Android
### アドフリくん Android SDK を更新する
Android マニュアルの[アドフリくんSDKの更新](https://github.com/glossom-dev/AdfurikunSDK-Android/wiki/アドフリくんSDKの更新)のページに倣って対応してください。

### アドフリくん Cocos2dx SDK を更新する
- [アドフリくん管理画面のダウンロードページ](https://adfurikun.jp/adfurikun/download)からダウンロードした<br>
  Cocos2dx SDK(`adfurikunSDK_Cocos2dx_moviereward_{バージョン番号}.zip`)を展開してください。
- 展開後、下記の手順に沿って対応してください。

- 展開したフォルダ内の`AdfurikunSampleCocos2dx/Classes/adfurikun`フォルダを、<br>
  アプリのプロジェクトの`Classes`フォルダ内にコピーしてください。<br>
  ※既にプロジェクトの`Classes`フォルダ内に`adfurikun`フォルダが存在する場合、先に削除してください。
- 展開したフォルダ内の`AdfurikunSampleCocos2dx/Classes/android/src/main/java/jp/tjkapp/adfurikun`フォルダを、<br>
  アプリのプロジェクトの`src/jp/tjkapp`フォルダ内にコピーしてください。<br>
  ※既にプロジェクトの`src`フォルダ内に`jp/tjkapp/adfurikun`フォルダが存在する場合、先に削除してください。

### ProGuard の更新
ProGuardを有効にしている場合、**proguard-rules.pro**に記載されたアドフリくんSDK関連の設定を<br>
[[ProGuardの設定]]の記載の通りに更新してください。

## iOS
### アドフリくんiOS SDKを更新する
Cocos2dx SDKだけではアドフリくんは正常に動作しません。Cocos2dx SDKを新たに導入した時、更新した時、アドフリくんiOS SDKで更新があった時には、アドフリくんiOS SDKの更新が必要です。

更新については[SDKの導入](SDKの導入#2-アドフリくんios-sdkを導入)の方に詳細内容がありますので参考にしてください。

### アドフリくんCocosプラグインを更新する
1. 管理画面のダウンロードページからCocos2dx SDKをダウンロードします。
2. 「Classes/adfurikun/ADFMovieReward.h」を既存のファイルと入れ替えてください。
3. 「Classes/iOS」以下のファイルを全て、プロジェクトの既存のファイルと入れ替えてください。
