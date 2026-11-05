# ver2.1.x以前から2.2.0以降への移行について
2.2.0で、アドフリくんCocos2dx SDK (zip) 内のファイル構成が変更されました。<br>
ver2.1.x以前から2.2.0以降へ更新する場合は、以下の内容を確認し、必要に応じて対応してください。<br>
広告の実装コード (APIの呼び出し) に変更はありません。

## ファイル構成の変更
Cocos2d-xのバージョン (2系・3系) ごとに分かれていたプラグインのファイルが、共通のフォルダに統合されました。<br>
[[SDKの更新]]でコピーするフォルダの、zip内での場所が次のように変わっています。

| 対象 | 2.1.x以前 | 2.2.0以降 |
|:---|:---|:---|
| C++ (共通) | `Classes/v2/adfurikun` または `Classes/v3/adfurikun` | `Classes/adfurikun` |
| Android (Java) | `proj.android-studio_v2/app/src/jp` または `proj.android-studio_v3/app/src/jp` | `Classes/android/src/main/java/jp/tjkapp/adfurikun` |
| iOS | `proj.ios_mac/ios/adfurikun` | `Classes/iOS` |

## 更新手順
[[SDKの更新]]の手順に沿って、更新してください。<br>
ver2.1.x以前から更新する場合は、次の点にご注意ください。

- Android: `Android.mk`の`LOCAL_SRC_FILES`に追記したパスを、新しい場所に修正してください。
    - 2.1.x以前: `../../../Classes/v2/adfurikun/ADFMovieReward.cpp` または `../../../Classes/v3/adfurikun/ADFMovieReward.cpp`
    - 2.2.0以降: `../../../Classes/adfurikun/ADFMovieReward.cpp`
    - 他のファイル (`jp_tjkapp_adfurikun_…Bridge.cpp`) も同様に、`Classes/adfurikun/`に変更します。広告タイプごとの追記するファイルは[[SDKの導入]]をご参照ください。
- Android: ProGuardを有効にしている場合は、UnityAds用の設定が追加されたため、`proguard-rules.pro`を更新してください。詳細は[[ProGuardの設定]]をご参照ください。
- iOS: `Classes/iOS`に、`ADFString.h`と`ADFString.mm`が追加されました。Xcodeのターゲットにも追加してください。
