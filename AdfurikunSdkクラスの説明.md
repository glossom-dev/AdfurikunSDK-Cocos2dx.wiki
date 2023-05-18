# AdfurikunSdk共通クラス

各OSの実装方法については<a href="https://github.com/glossom-dev/AdfurikunSDK-ios/wiki/ADFMovieOptionsクラスの説明">iOS</a>・<a href="https://github.com/glossom-dev/AdfurikunSDK-Android/wiki/AdfurikunSdkクラスの説明">Android</a>を確認してください。

### 音を出力設定機能

広告の音を出力設定をします。デフォルト設定ではリワード、インタースティシャルは音有り、ネイティブは音無しです。

### テストモード設定機能

広告をテストモードで配信するかを設定します。アプリをリリースする時は`false`にして下さい。<br>
アドネットワークによって動作が異なります。詳細は<a href="https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/テストモード#テストモードで可能な機能">iOS</a>、<a href="https://github.com/glossom-dev/AdfurikunSDK-Android/wiki/テストモード#テストモードで可能な機能">Android</a>のドキュメントを参照ください。

### GDPR設定機能

アプリユーザーのGDPR同意をを設定します。

### 地域設定機能

アドフリくんSDKは端末の言語設定を見て地域情報を判断して配信情報で使っています。[FAQ](https://support.adfurikun.jp/hc/ja/articles/360023114033-アドフリくんのSDKについて-iOS-Android-)
ただ、端末の設定によって国内のみ配信されるアプリケーションで地域を海外だと判断されて想定している配信情報が動作しないケースなどがあります。

このように、アプリケーションが配信される地域が国内のみ、または海外のみの場合には端末の設定ではなくてアプリケーションで設定することで配信情報が正常に動くようになります。

### デバッグログ出力機能

詳細なデバッグログを出力します。(iOSのみ)
