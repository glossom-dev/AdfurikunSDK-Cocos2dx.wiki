## Adfurikun Cocos SDKのアップデート方法

### 共通
- 「Classes/adfurikun」以下のファイルを全て、プロジェクトの「Classes」配下にある既存のファイルと入れ替えてください。

### Android
- 「proj.android-studio/app/src/jp」以下のファイルを全て、プロジェクトの「src」配下にある既存のファイルと入れ替えてください。
- 利用されているアドネットワークに更新がある場合は、「Android_libs」以下の各アドネットワークのjar及びaarを、アプリの[libs]フォルダにある既存のjarまたはaarと入れ替えてください。その際にAndroidManifest.xml、proguard-rules.proなどに変更がないか合わせて、各アドネットワークの項目ページをご確認ください。
 
### iOS
- 「Classes/adfurikun/ADFMovieReward.h」を既存のファイルと入れ替えてください。
- 「proj.ios_mac/ios/adfurikun」以下のファイルを全て、プロジェクトの既存のファイルと入れ替えてください。
- 利用されているアドネットワークに更新がある場合は、「proj.ios_mac/ios/adfurikun」以下の各アドネットワークのフォルダまたはフォルダ内の全てのファイルを、既存のフォルダまたはファイルと入れ替えてください。
- 入れ替えによりCompile Flags の 「-fobjc-arc」がクリアされますので、再度ご確認ください。Compile Flagsの設定に関しては、[こちら](integrate_iOS#アドネットワークファイルでのビルドエラーについて)の「アドネットワークファイルのビルドエラー」をご参考下さい。
