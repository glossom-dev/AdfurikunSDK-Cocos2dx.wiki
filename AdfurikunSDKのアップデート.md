# Adfurikun SDKのアップデート方法

## 共通
- adfurikunPlugin_Cocos2dxは、アドフリくんiOS・Android SDKをCocos2dx環境で利用する為のプラグイン部分になります。
- adfurikunPlugin_Cocos2dxが更新されていない場合でも、アドフリくんiOS・Android SDKが更新された際はiOS・Android SDKのみを更新頂く事を想定しております。

## Android
- 「proj.android-studio/app/src/jp」以下のファイルを全て、プロジェクトの「src」配下にある既存のファイルと入れ替えてください。
- [アドフリくん管理画面のダウンロードページ](https://adfurikun.jp/adfurikun/download)からAndroid SDKをダウンロードします。
- 利用されているアドネットワークに更新がある場合は、「ダウンロードしたAndroid SDKのlibsフォルダ」以下の各アドネットワークのjar及びaarを、アプリの[libs]フォルダにある既存のjarまたはaarと入れ替えてください。その際にAndroidManifest.xml、proguard-rules.proなどに変更がないか合わせて、[各アドネットワークの項目ページ](https://github.com/glossom-dev/AdfurikunSDK-Android/wiki/アドネットワーク別注意点)をご確認ください。
 
## iOS
### アドフリくんiOS SDKを更新する
- CocoaPodsを利用している場合は、「AdfurikunSDK-iOS」のバージョンを更新して導入して下さい。詳細は[こちら](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/CocoaPodsを利用する場合)
- 手動で導入している場合は、iOSマニュアルの[AdfurikunSDKのアップデート](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/AdfurikunSDKのアップデート)を参考に更新して下さい。
  - 手動でiOS SDKを入れ替えた場合、Compile Flags の 「-fobjc-arc」がクリアされますので、再度設定する必要があります。Compile Flagsの設定に関しては、[こちら](integrate_iOS#アドネットワークファイルでのビルドエラーについて)の「アドネットワークファイルのビルドエラー」をご参考下さい。

### アドフリくんCocosプラグインを更新する
1. 管理画面のダウンロードページからCocos2dx SDKをダウンロードします。
2. 「Classes/adfurikun/ADFMovieReward.h」を既存のファイルと入れ替えてください。
3. 「proj.ios_mac/ios/adfurikun」以下のファイルを全て、プロジェクトの既存のファイルと入れ替えてください。
