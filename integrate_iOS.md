## SDK導入方法

1. 使用するCocos2dxのバージョンが3.x.xの場合は、パッケージ内の**Classes/v3/adfurikun/ADFMovieReward.h**をXcodeにドラッグ&ドロップします。<br>
Cocos2dxのバージョンが2.x.xの場合は、パッケージ内の**Classes/v2/adfurikun/ADFMovieReward.h**をXcodeにドラッグ&ドロップします。<br>
「Add to targets」で対象のプロジェクトを選択してFinishを押下します。

![Android Studio](images/setting/iOS/1-1-1.png)

2. **pro.ios_mac/ios/adfurikun**ディレクトリをXcodeにドラッグ&ドロップします。<br>
「Add to targets」で対象のプロジェクトを選択してFinishを押下します。

![Android Studio](images/setting/iOS/1-1-2.png)

<span style="color:red;">上記の手順では全アドネットワークのSDKが導入されますので、必要に応じてプロジェクトから各SDKを削除して下さい。<br>

3. **Build Phases > Link Binary With Libraries**を展開して+ボタンを押下します。<br>
4. 導入するアドネットワークに応じて必要なframeworkを追加します。
5. **Targets > Build Settings > Linking > Other Linker Flags**を展開して、下記の2つのフラグを設定してください。

```
-ObjC
-fobjc-arc
```

![Android Studio](images/setting/iOS/1-1-3.png)

## その他

### アドネットワークファイルでのビルドエラーについて

[ARC環境でない場合]Build Phases > Compile Sourcesを展開して、全てのアドネットワークファイルのCompile Flags に **-fobjc-arc** を設定して下さい。

![Android Studio](images/setting/iOS/1-1-4.png)