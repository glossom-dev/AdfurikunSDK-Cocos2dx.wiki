## 旧SDK（adfurikunSDK_Cocos2dx）からの変更点
adfurikunPlugin_Cocos2dx_1.0.0から、旧SDKでは同封されていたアドフリくんiOS・Android SDKをデベロッパー様の方で導入頂く形になりました。<br>
旧SDKからアップデートする際は以下の方法で導入をお願い致します。

## 旧SDK（adfurikunSDK_Cocos2dx）からアップデートする

### Android
AndroidStudioプロジェクトに追加された以下を削除頂き、<a href="https://github.com/glossom-dev/AdfurikunSDK-Cocos2dx/wiki/integrate_Android">SDKの組み込み</a>を参考に導入をお願い致します。<br>
- 「libs」フォルダに入っているAARとJar

### iOS
Xcodeプロジェクトに追加された以下を削除頂き、<a href="https://github.com/glossom-dev/AdfurikunSDK-Cocos2dx/wiki/integrate_iOS">SDKの組み込み</a>を参考に導入をお願い致します。<br>
- 「ADFMovieReward.h」ファイル
- 「adfurikun」フォルダ
