# KPI集計について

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

