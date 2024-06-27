# KPI集計について

アドフリくんでは、アプリケーションのアクションをEventとして送信して、KPI分析のデータとして活用することができます。下記の機能についての詳細内容はお問い合わせください。

## Method説明
```cpp
ADFEventSender Class

static void sendApplicationLog(const char *log, const char *appId);
```

ADFEventSenderクラスのStatic Methodとして**sendApplicationLog**という関数があります。log引数にアプリケーションのアクション文字列をパラメータとして渡すとアドフリくんSDKはKPI分析用のEventを送信します。

log引数に渡す文字列は以下の例をご参考ください。

### アプリケーションアクション文字列の例

|ApplicationLog|説明|
| :--: | :-- |
|"show_cm_popup"|広告を再生するボタンが表示された時|
|"click_cm_popup"|ユーザが再生ボタンをタッチした時|
|"not_ready_alert"|広告の準備が間に合わなくて、アプリケーションの方でユーザに広告の準備ができなかったことをポップアップで表示した時|
|"reward_completed"|広告再生完了後、アプリケーションで報酬付与を成功した時|
|"reward_error"|広告再生完了後、アプリケーションで報酬付与を失敗した時|
|"page_before_show_cm" |広告視聴するポップアップが表示される1つ前の画面（UIViewController）が表示された時|
|"page_on_show_cm"|アプリ側で広告設置しているページが表示された時|

### Sample Code

```cpp
    static const char * appId = "000000000";
    
    bool HelloAdfurikunReward::init() {
        Adfurikun::ADFMovieReward::initializeWithAppID(appId);
        Adfurikun::ADFMovieReward::setDelegate(appId, this);
        Adfurikun::ADFEventSender::sendApplicationLog("page_on_show_cm", appId);
    }

    // 動画再生ボタン
    void HelloAdfurikunReward::play(cocos2d::CCObject* pSender) {
        Adfurikun::ADFEventSender::sendApplicationLog("click_cm_popup", appId);
        if(Adfurikun::ADFMovieReward::isPrepared(appId)) {
            Adfurikun::ADFMovieReward::play(appId);
        }
    }
```

## 再生時の追加情報送信

  再生情報の中にアプリケーションのユーザ情報など追加情報を設定することでKPI分析を行う際により正確・多様な分析ができるようになります。
  playWithCustomParams関数のCustom Parameter引数を利用して追加情報送信ができます。

  ```cpp
    std::map<std::string,std::string> customParam;
    customParam["user_hash"] = "abcdef";
    Adfurikun::ADFMovieReward::playWithCustomParams("広告枠ID", customParam);
  ```

  Custom ParameterはMapタイプでキーは別途決められたものはありませんので、実装の前にGlossomの担当者とご相談下さい。また、よく使われるキーは下記になります。

  |キー|説明|
  | :--: | :-- |
  |user_hash|アプリケーションに登録されているユーザID、またはそれに相当するHash値|

