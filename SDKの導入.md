# SDKの導入

[アドフリくん管理画面のダウンロードページ](https://adfurikun.jp/adfurikun/download)から Cocos2dx SDK (`adfurikunSDK_Cocos2dx_moviereward_{バージョン番号}.zip`)をダウンロードしてください。<br>
ダウンロードした後、下記の通りにiOS, Android それぞれの導入手順を実施します。

## iOS

### 1. adfurikunPlugin_Cocos2dxをXcodeに導入
パッケージ内の**Classes/adfurikun/ADFMovieReward.h**をXcodeにドラッグ&ドロップします。<br>
「Add to targets」で対象のプロジェクトを選択してFinishを押下します。

![Android Studio](images/setting/iOS/1-1-1.png)

2. パッケージ内の**Classes/iOS**ディレクトリをXcodeにドラッグ&ドロップします。<br>
「Add to targets」で対象のプロジェクトを選択してFinishを押下します。

![Android Studio](images/setting/iOS/1-1-2.png)

### 2. アドフリくんiOS SDKを導入

<details open>
<summary><u><b>Swift Package Manager(SPM)を利用する場合</b></u></summary>

アプリケーションのXcodeプロジェクトにSPMを使ってアドフリくん iOS SDKを導入します。

```
  https://github.com/glossom-dev/Adfurikun-SPM-Core
```

SPMで導入する方法については[こちら](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/アドフリくんSDKの導入#swift-package-managerを使う場合)の内容に詳しく書いてあります。<br>
アプリケーションに導入するアドネットワークのみ導入するなど開発環境に合わせて導入をしてください。**Dependency Rule** には **[Up to Next Major Version]** を選択することをおすすめします。<br>
↓アドフリくん iOS SDK 4.5.0verを導入する際は以下のようになります。
```
  https://github.com/glossom-dev/Adfurikun-SPM-Afio      : 4.5.0
  https://github.com/glossom-dev/Adfurikun-SPM-AppLovin  : 4.5.0
  https://github.com/glossom-dev/Adfurikun-SPM-Five      : 4.5.0
  https://github.com/glossom-dev/Adfurikun-SPM-Fyber     : 4.5.0
  https://github.com/glossom-dev/Adfurikun-SPM-InMobi    : 4.5.0
  https://github.com/glossom-dev/Adfurikun-SPM-Maio      : 4.5.0
  https://github.com/glossom-dev/Adfurikun-SPM-Mintegral : 4.5.0
  https://github.com/glossom-dev/Adfurikun-SPM-Pangle    : 4.5.0
  https://github.com/glossom-dev/Adfurikun-SPM-UnityAds  : 4.5.0
  https://github.com/glossom-dev/Adfurikun-SPM-Vungle    : 4.5.0
  https://github.com/glossom-dev/Adfurikun-SPM-AdMob     : 4.5.0
```

</details>

<details>
    <summary><u><b>CocoaPodsを利用する場合</b></u></summary>
    <br>
iOSマニュアルの<a href="https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/アドフリくんSDKの導入#cocoapodsを使う場合">CocoaPodsを利用する場合</a>を参考に導入して下さい。

#### トラブルシューティング
##### pod install で警告が出力された場合について
pod installで以下のような警告が出力された場合<br>
![Android Studio](images/setting/iOS/1-1-5.png)<br>
XcodeのTARGETS > Build Phases の以下設定に`$(inherited)`を追加する必要があります。
```
・GCC_PREPROCESSOR_DEFINITIONS
・LIBRARY_SEARCH_PATHS
・VALID_ARCHS
・OTHER_LDFLAGS
```
![Android Studio](images/setting/iOS/1-1-6.png)

</details>

<details>
    <summary><u><b>手動で導入する場合</b></u></summary>
    <br>
<a href="https://adfurikun.jp/adfurikun/download">アドフリくん管理画面のダウンロードページ</a>からiOS SDKをダウンロードします。<br>
iOSマニュアルの<a href="https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/アドフリくんSDKの導入#手動で追加する場合">手動で追加する場合</a>を参考に導入して下さい。

#### トラブルシューティング
##### アドネットワークファイルでのビルドエラーについて

[ARC環境でない場合]Build Phases > Compile Sourcesを展開して、全てのアドネットワークファイルのCompile Flags に **-fobjc-arc** を設定して下さい。

![Android Studio](images/setting/iOS/1-1-4.png)

</details>

## Android

### 1. アドフリくん Cocos2dx SDK を導入

- [アドフリくん管理画面のダウンロードページ](https://adfurikun.jp/adfurikun/download)からダウンロードした<br>
  Cocos2dx SDK(`adfurikunSDK_Cocos2dx_moviereward_{バージョン番号}.zip`)を展開してください。
- 展開後、下記の通りに導入手順を実施してください。

- 展開したフォルダ内の`AdfurikunSampleCocos2dx/Classes/adfurikun`フォルダを、<br>
  アプリのプロジェクトの`Classes`フォルダ内にコピーしてください。
- 展開したフォルダ内の`AdfurikunSampleCocos2dx/Classes/android/src/main/java/jp/tjkapp/adfurikun`フォルダを、<br>
  アプリのプロジェクトの`src/jp/tjkapp`フォルダ内にコピーしてください。

### 2. アドフリくん Android SDK を導入

Android マニュアルの[アドフリくんSDKの導入](https://github.com/glossom-dev/AdfurikunSDK-Android/wiki/アドフリくんSDKの導入)のページの<br>
「1. 事前準備」〜「4. AdMob関連の設定」までを実施してください。

### 3. 各広告タイプの導入

導入する広告タイプに応じて、以下の手順を実施してください。

<details>
    <summary><u><b>アプリ起動時広告</b></u></summary>
    <br>

アプリのプロジェクトの`app/src/jni/Android.mk`の`LOCAL_SRC_FILES`に、<br>
「1. アドフリくん Cocos2dx SDK を導入」でプロジェクトに追加した下記のファイルのパスを追記してください。
- `../../../Classes/adfurikun/ADFMovieReward.cpp`
- `../../../Classes/adfurikun/jp_tjkapp_adfurikun_appopenad_cocos2dx_AdfurikunAppOpenAdActivityBridge.cpp`

記述例
```
LOCAL_SRC_FILES := （省略） \
                   （省略） \
                   （省略） \
                   ../../../Classes/adfurikun/ADFMovieReward.cpp \
                   ../../../Classes/adfurikun/jp_tjkapp_adfurikun_appopenad_cocos2dx_AdfurikunAppOpenAdActivityBridge.cpp
```

![Android Studio](images/setting/android/1-1-1.png)

#### アプリ起動時広告 ライフサイクル

`AdfurikunAppOpenAdActivityBridge`クラスは、Activityのライフサイクルに連動させる必要があります。<br>
アプリで使用するActivityのライフサイクルメソッドに、`AdfurikunAppOpenAdActivityBridge`のライフサイクルメソッドを記述して下さい。

```cpp
public class AppActivity extends Cocos2dxActivity{
	AdfurikunAppOpenAdActivityBridge mAdfurikunAppOpenAdBridge;

	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		// サポートクラス インスタンス作成
        mAdfurikunAppOpenAdBridge = new AdfurikunAppOpenAdActivityBridge(this);
	}

    @Override
	protected void onResume() {
		super.onResume();
		// onResume内でAppOpenAdActivityBridge onResumeメソッドを呼び出してください
		mAdfurikunAppOpenAdBridge.onResume();
	}

	@Override
	protected void onPause() {
		// onPause内でAppOpenAdActivityBridge onPauseメソッドを呼び出してください
    	mAdfurikunAppOpenAdBridge.onPause();
    	super.onPause();
	}

	@Override
	protected void onDestroy() {
		// onDestroy内でAppOpenAdActivityBridge onDestroyメソッドを呼び出してください
    	mAdfurikunAppOpenAdBridge.onDestroy();
    	super.onDestroy();
	}
}
```
</details>

<details>
    <summary><u><b>動画リワード広告</b></u></summary>
    <br>

アプリのプロジェクトの`app/src/jni/Android.mk`の`LOCAL_SRC_FILES`に、<br>
「1. アドフリくん Cocos2dx SDK を導入」でプロジェクトに追加した下記のファイルのパスを追記してください。
- `../../../Classes/adfurikun/ADFMovieReward.cpp`
- `../../../Classes/adfurikun/jp_tjkapp_adfurikun_moviereward_cocos2dx_AdfurikunRewardActivityBridge.cpp`

記述例
```
LOCAL_SRC_FILES := （省略） \
                   （省略） \
                   （省略） \
                   ../../../Classes/adfurikun/ADFMovieReward.cpp \
                   ../../../Classes/adfurikun/jp_tjkapp_adfurikun_moviereward_cocos2dx_AdfurikunRewardActivityBridge.cpp
```

#### 動画リワード広告 ライフサイクル

`AdfurikunRewardActivityBridge`クラスは、Activityのライフサイクルに連動させる必要があります。<br>
アプリで使用するActivityのライフサイクルメソッドに、`AdfurikunRewardActivityBridge`のライフサイクルメソッドを記述して下さい。

```cpp
public class AppActivity extends Cocos2dxActivity{
	AdfurikunRewardActivityBridge mAdfurikunRewardBridge;

	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		// サポートクラス インスタンス作成
    	mAdfurikunRewardBridge = new AdfurikunRewardActivityBridge(this);
	}

    @Override
	protected void onResume() {
		super.onResume();
		// onResume内でRewardActivityBridge onResumeメソッドを呼び出してください
		mAdfurikunRewardBridge.onResume();
	}

	@Override
	protected void onPause() {
		// onPause内でRewardActivityBridge onPauseメソッドを呼び出してください
    	mAdfurikunRewardBridge.onPause();
    	super.onPause();
	}

	@Override
	protected void onDestroy() {
		// onDestroy内でRewardActivityBridge onDestroyメソッドを呼び出してください
    	mAdfurikunRewardBridge.onDestroy();
    	super.onDestroy();
	}
}
```

</details>

<details>
    <summary><u><b>インタースティシャル広告</b></u></summary>
    <br>

アプリのプロジェクトの`app/src/jni/Android.mk`の`LOCAL_SRC_FILES`に、<br>
「1. アドフリくん Cocos2dx SDK を導入」でプロジェクトに追加した下記のファイルのパスを追記してください。
- `../../../Classes/adfurikun/ADFMovieReward.cpp`
- `../../../Classes/adfurikun/jp_tjkapp_adfurikun_interstitial_cocos2dx_AdfurikunInterstitialActivityBridge.cpp`

記述例
```
LOCAL_SRC_FILES := （省略） \
                   （省略） \
                   （省略） \
                   ../../../Classes/adfurikun/ADFMovieReward.cpp \
                   ../../../Classes/adfurikun/jp_tjkapp_adfurikun_interstitial_cocos2dx_AdfurikunInterstitialActivityBridge.cpp
```

#### インタースティシャル広告 ライフサイクル

`AdfurikunInterstitialActivityBridge`クラスは、Activityのライフサイクルに連動させる必要があります。<br>
アプリで使用するActivityのライフサイクルメソッドに、`AdfurikunInterstitialActivityBridge`のライフサイクルメソッドを記述して下さい。

```cpp

public class AppActivity extends Cocos2dxActivity{
	AdfurikunInterstitialActivityBridge mAdfurikunInterstitialBridge;

	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		// サポートクラス インスタンス作成
        mAdfurikunInterstitialBridge = new AdfurikunInterstitialActivityBridge(this);
	}

    @Override
	protected void onResume() {
		super.onResume();
		// onResume内でInterstitialActivityBridge onResumeメソッドを呼び出してください
		mAdfurikunInterstitialBridge.onResume();
	}

	@Override
	protected void onPause() {
		// onPause内でInterstitialActivityBridge onPauseメソッドを呼び出してください
    	mAdfurikunInterstitialBridge.onPause();
    	super.onPause();
	}

	@Override
	protected void onDestroy() {
		// onDestroy内でRewardActivityBridge onDestroyメソッドを呼び出してください
    	mAdfurikunInterstitialBridge.onDestroy();
    	super.onDestroy();
	}
}
```

アプリ終了時、バックキーやホーム画面を押下時にインタースティシャル広告を表示するのは、 Googleの広告ポリシーに抵触する可能性がある為お控え下さい。<br>
詳しくは、下記サイトでご確認ください。<br>
アプリ、サードパーティー 広告、または端末の機能の妨害 (https://play.google.com/intl/ja/about/monetization-ads/ads/)</span>

</details>

<details>
    <summary><u><b>ネイティブ広告</b></u></summary>
    <br>

アプリのプロジェクトの`app/src/jni/Android.mk`の`LOCAL_SRC_FILES`に、<br>
「1. アドフリくん Cocos2dx SDK を導入」でプロジェクトに追加した下記のファイルのパスを追記してください。
- `../../../Classes/adfurikun/ADFMovieReward.cpp`
- `../../../Classes/adfurikun/jp_tjkapp_adfurikun_nativead_cocos2dx_AdfurikunNativeAdActivityBridge.cpp`

記述例
```
LOCAL_SRC_FILES := （省略） \
                   （省略） \
                   （省略） \
                   ../../../Classes/adfurikun/ADFMovieReward.cpp \
                   ../../../Classes/adfurikun/jp_tjkapp_adfurikun_nativead_cocos2dx_AdfurikunNativeAdActivityBridge.cpp
```

#### ネイティブ広告 ライフサイクル

`AdfurikunNativeAdActivityBridge`クラスは、Activityのライフサイクルに連動させる必要があります。<br>
アプリで使用するActivityのライフサイクルメソッドに、`AdfurikunNativeAdActivityBridge`のライフサイクルメソッドを記述して下さい。

```cpp

public class AppActivity extends Cocos2dxActivity{
	AdfurikunNativeAdActivityBridge mAdfurikunNativeAdBridge;

	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		// サポートクラス インスタンス作成
        mAdfurikunNativeAdBridge = new AdfurikunNativeAdActivityBridge(this);
	}

    @Override
	protected void onResume() {
		super.onResume();
		// onResume内でNativeAdActivityBridge onResumeメソッドを呼び出してください
		mAdfurikunNativeAdBridge.onResume();
	}

	@Override
	protected void onPause() {
		// onPause内でNativeAdActivityBridge onPauseメソッドを呼び出してください
    	mAdfurikunNativeAdBridge.onPause();
    	super.onPause();
	}

	@Override
	protected void onDestroy() {
		// onDestroy内でNativeAdActivityBridge onDestroyメソッドを呼び出してください
    	mAdfurikunNativeAdBridge.onDestroy();
    	super.onDestroy();
	}
}
```

</details>

<details>
    <summary><u><b>レクタングル広告</b></u></summary>
    <br>

アプリのプロジェクトの`app/src/jni/Android.mk`の`LOCAL_SRC_FILES`に、<br>
「1. アドフリくん Cocos2dx SDK を導入」でプロジェクトに追加した下記のファイルのパスを追記してください。
- `../../../Classes/adfurikun/ADFMovieReward.cpp`
- `../../../Classes/adfurikun/jp_tjkapp_adfurikun_rectangle_cocos2dx_AdfurikunRectangleActivityBridge.cpp`

記述例
```
LOCAL_SRC_FILES := （省略） \
                   （省略） \
                   （省略） \
                   ../../../Classes/adfurikun/ADFMovieReward.cpp \
                   ../../../Classes/adfurikun/jp_tjkapp_adfurikun_rectangle_cocos2dx_AdfurikunRectangleActivityBridge.cpp
```

#### レクタングル広告 ライフサイクル

`AdfurikunRectangleActivityBridge`クラスは、Activityのライフサイクルに連動させる必要があります。<br>
アプリで使用するActivityのライフサイクルメソッドに、`AdfurikunRectangleActivityBridge`のライフサイクルメソッドを記述して下さい。

```cpp

public class AppActivity extends Cocos2dxActivity{
	AdfurikunRectangleActivityBridge mAdfurikunRectangleBridge;

	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		// サポートクラス インスタンス作成
        mAdfurikunRectangleBridge = new AdfurikunRectangleActivityBridge(this);
	}

    @Override
	protected void onResume() {
		super.onResume();
		// onResume内でNativeAdActivityBridge onResumeメソッドを呼び出してください
		mAdfurikunRectangleBridge.onResume();
	}

	@Override
	protected void onPause() {
		// onPause内でNativeAdActivityBridge onPauseメソッドを呼び出してください
    	mAdfurikunRectangleBridge.onPause();
    	super.onPause();
	}

	@Override
	protected void onDestroy() {
		// onDestroy内でNativeAdActivityBridge onDestroyメソッドを呼び出してください
    	mAdfurikunRectangleBridge.onDestroy();
    	super.onDestroy();
	}
}
```

</details>

<details>
    <summary><u><b>バナー広告</b></u></summary>
    <br>

アプリのプロジェクトの`app/src/jni/Android.mk`の`LOCAL_SRC_FILES`に、<br>
「1. アドフリくん Cocos2dx SDK を導入」でプロジェクトに追加した下記のファイルのパスを追記してください。
- `../../../Classes/adfurikun/ADFMovieReward.cpp`
- `../../../Classes/adfurikun/jp_tjkapp_adfurikun_banner_cocos2dx_AdfurikunBannerActivityBridge.cpp`

記述例
```
LOCAL_SRC_FILES := （省略） \
                   （省略） \
                   （省略） \
                   ../../../Classes/adfurikun/ADFMovieReward.cpp \
                   ../../../Classes/adfurikun/jp_tjkapp_adfurikun_banner_cocos2dx_AdfurikunBannerActivityBridge.cpp
```

##### バナー広告 ライフサイクル

`AdfurikunBannerActivityBridge`クラスは、Activityのライフサイクルに連動させる必要があります。<br>
アプリで使用するActivityのライフサイクルメソッドに、`AdfurikunBannerActivityBridge`のライフサイクルメソッドを記述して下さい。

```cpp

public class AppActivity extends Cocos2dxActivity{
	AdfurikunBannerActivityBridge mAdfurikunBannerBridge;

	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		// サポートクラス インスタンス作成
        mAdfurikunBannerBridge = new AdfurikunBannerActivityBridge(this);
	}

    @Override
	protected void onResume() {
		super.onResume();
		// onResume内でNativeAdActivityBridge onResumeメソッドを呼び出してください
		mAdfurikunBannerBridge.onResume();
	}

	@Override
	protected void onPause() {
		// onPause内でNativeAdActivityBridge onPauseメソッドを呼び出してください
    	mAdfurikunBannerBridge.onPause();
    	super.onPause();
	}

	@Override
	protected void onDestroy() {
		// onDestroy内でNativeAdActivityBridge onDestroyメソッドを呼び出してください
    	mAdfurikunBannerBridge.onDestroy();
    	super.onDestroy();
	}
}
```

</details>

### 4. ProGuardの設定

ProGuardを有効にする場合は、[[ProGuardの設定]]をご確認ください。

### 5. HTTP通信を行うためのセキュリティ許可

Android OS 9以降では、HTTP通信を行うためにセキュリティ許可が必要です。<br>
`AndroidManifest.xml`にて、以下の設定を追加してください。
```xml
 <application
      android:networkSecurityConfig="@xml/network_security_config"
      ... >
```

また、アプリの`app/res/xml`フォルダに`network_security_config.xml`ファイルを作成し、<br>
以下の内容をコピー&ペーストしてください。
```xml
  <?xml version="1.0" encoding="utf-8"?>
  <network-security-config>
      <base-config cleartextTrafficPermitted="true">
          <trust-anchors>
              <certificates src="system" />
          </trust-anchors>
      </base-config>
      <debug-overrides>
          <trust-anchors>
              <certificates src="user" />
          </trust-anchors>
      </debug-overrides>
  </network-security-config>
```

### 付録

#### A. 64Kを超えるメソッド数に逹した時の設定 <a id="appendix-A"></a>

アドフリくんSDKはバージョン1.13.0以降、メソッドの総数が65536を超えました。<br>
アプリの`minSdkVersion`が20以下に設定されている場合、multidexサポートライブラリが必要になります。<br>
詳しくは[Android公式ドキュメント](https://developer.android.com/studio/build/multidex?hl=ja#about)をご参考にしてください。

#### B. minSdkVersion / compileSdkVersionの設定 <a id="appendix-B"></a>

- `minSdkVersion`(または`minSdk`)は、アプリがサポートする最小限のAndroid OSバージョンを指定します。<br>
  詳しくは[Android公式ドキュメント](https://developer.android.com/studio/publish/versioning?hl=ja#minsdkversion)をご参考にしてください。

- `compileSdkVersion`(または`compileSdk`)は、<br>
  アプリのコンパイル時に使用するAndroid SDKのバージョンを指定します。<br>
  通常は最新バージョンを使用することが推奨されます。
