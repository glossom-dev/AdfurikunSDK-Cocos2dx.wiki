# ProGuardの設定

Androidでアプリ側のProGuardを有効にする場合、以下の2つの内容を**proguard-rules.pro**へ追記してください。<br>
SDKを更新した場合も、同じ内容に更新してください。

## 1. Cocos2d-x用の設定

```
# <-- Cocos2dx -->
-keep class org.cocos2dx.lib.** { *; }
-keep class com.chukong.cocosplay.** { *; }
-keep class org.cocos2dx.cpp.AppActivity { *; }
-keep class jp.tjkapp.adfurikun.** { *; }
```

## 2. アドフリくんSDKとアドネットワークの設定

[AndroidのProGuardの設定](https://github.com/glossom-dev/AdfurikunSDK-Android/wiki/ProGuardの設定)に記載されている内容を追記してください。
