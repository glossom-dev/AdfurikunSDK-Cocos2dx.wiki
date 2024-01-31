# SDKの導入

[アドフリくん管理画面のダウンロードページ](https://adfurikun.jp/adfurikun/download)からCocos2dx SDKをダウンロードします。<br>
ダウンロードした後、下記の手順通りにiOS, Android それぞれの導入手順を実施します。

## iOS

### 1. adfurikunPlugin_Cocos2dxをXcodeに導入
使用するCocos2dxのバージョンが3.x.xの場合は、パッケージ内の**Classes/v3/adfurikun/ADFMovieReward.h**をXcodeにドラッグ&ドロップします。<br>
Cocos2dxのバージョンが2.x.xの場合は、パッケージ内の**Classes/v2/adfurikun/ADFMovieReward.h**をXcodeにドラッグ&ドロップします。<br>
「Add to targets」で対象のプロジェクトを選択してFinishを押下します。

![Android Studio](images/setting/iOS/1-1-1.png)

2. **pro.ios_mac/ios/adfurikun**ディレクトリをXcodeにドラッグ&ドロップします。<br>
「Add to targets」で対象のプロジェクトを選択してFinishを押下します。

![Android Studio](images/setting/iOS/1-1-2.png)

### 2. アドフリくんiOS SDKを導入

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
iOSマニュアルの<a href="https://github.com/gree-glossom/gls-adfurikunsdk-ios-manual/wiki/手動で追加する場合">手動で追加する場合</a>を参考に導入して下さい。

#### トラブルシューティング
##### アドネットワークファイルでのビルドエラーについて

[ARC環境でない場合]Build Phases > Compile Sourcesを展開して、全てのアドネットワークファイルのCompile Flags に **-fobjc-arc** を設定して下さい。

![Android Studio](images/setting/iOS/1-1-4.png)

</details>

## Android

### 1. アドフリくん Android SDKを導入
1. google-play-services_libを導入
「google-play-services_lib」を導入していない場合は、build.gradleに記述を追加してください。<br>
アドフリくん単体では「play-services-ads」のみで構いません。<br>

2. [アドフリくん管理画面のダウンロードページ](https://adfurikun.jp/adfurikun/download)から**Android SDK**をダウンロードします。<br>

3. アプリのプロジェクトに「**libs**」フォルダがない場合は、作成してください。<br>
上記の「**libs**」フォルダに「**2.でダウンロードしたAndroid SDKのlibsフォルダ**」の中身をコピーしてください。<br>

4. build.gradle (Module: app)に以下を追記してください。<br>
SDKの導入
*x.y.zとxxxxは実際のバージョンへ書き替えてください*
```
//　設定箇所root/app/build.gradle
dependencies {
    implementation files('libs/adfurikunsdk-x.y.z.aar')
}
```

5. Adnetworkの導入
```
//　設定箇所root/app/build.gradle
apply from: 'libs/adfurikunsdk-adnw-maven.gradle'
```

6. Support Libraryの導入
```
//　設定箇所root/app/build.gradle
apply from: 'libs/adfurikunsdk-support-androidx.gradle'
```

*詳細は、[Android版マニュアル](https://github.com/glossom-dev/AdfurikunSDK-Android/wiki)をご参考下さい。*

### 2. 各広告タイプを導入

#### アプリ起動時広告導入

1. 使用しているCocos2dxのバージョンが3.x.xの場合は、サンプルに同梱している「**Classes/v3/adfurikun**」フォルダを、アプリのプロジェクトの「 **Classes**」にコピーしてください。<br>
Cocos2dxのバージョンが2.x.xの場合は、サンプルに同梱している「**Classes/v2/adfurikun**」フォルダを、アプリのプロジェクトの「 **Classes**」にコピーしてください。<br>

2. 同様に、「**/AdfurikunSampleCocos2dx/proj.android-studio_v3/app/src/jp**」フォルダをアプリのプロジェクトの「**src**」にコピーしてください。<br>
3. アプリのプロジェクトの「**src/jni/Android.mk**」ファイルに「**ADFMovieReward.cpp**」と「**jp_tjkapp_adfurikun_appopenad_cocos2dx_AdfurikunAppOpenAdActivityBridge.cpp**」を追加します。

![Android Studio](images/setting/android/1-1-1.png)

##### アプリ起動時広告 ライフサイクル

追加したアプリ起動時SDKのサポートクラスは、Activityのライフサイクルに合わせる必要があります。<br>
アプリで使用するActivityに、サポートクラスのライフサイクルメソッドを記述して下さい。

```java
public class AppActivity extends Cocos2dxActivity{
	AdfurikunAppOpenAdActivityBridge mAdfurikunAppOpenAdBridge;

	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		// サポートクラス インスタンス作成
        mAdfurikunAppOpenAdBridge = new
		AdfurikunAppOpenAdActivityBridge(this);
	}

    @Override
	protected void onResume() {
		super.onResume();
		// onResume内でAppOpenAdActivityBridge onResumeメソッドを
    	// 呼び出してください
		mAdfurikunAppOpenAdBridge.onResume();
	}

	@Override
	protected void onPause() {
		// onPause内でAppOpenAdActivityBridge onPauseメソッドを
		// 呼び出してください
    	mAdfurikunAppOpenAdBridge.onPause();
    	super.onPause();
	}

	@Override
	protected void onDestroy() {
		// onDestroy内でAppOpenAdActivityBridge onDestroyメソッドを
    	// 呼び出してください
    	mAdfurikunAppOpenAdBridge.onDestroy();
    	super.onDestroy();
	}
}
```

#### リワード広告導入

1. 使用しているCocos2dxのバージョンが3.x.xの場合は、サンプルに同梱している「**Classes/v3/adfurikun**」フォルダを、アプリのプロジェクトの「 **Classes**」にコピーしてください。<br>
Cocos2dxのバージョンが2.x.xの場合は、サンプルに同梱している「**Classes/v2/adfurikun**」フォルダを、アプリのプロジェクトの「 **Classes**」にコピーしてください。<br>

2. 同様に、「**/AdfurikunSampleCocos2dx/proj.android-studio_v3/app/src/jp**」フォルダをアプリのプロジェクトの「**src**」にコピーしてください。<br>
3. アプリのプロジェクトの「**src/jni/Android.mk**」ファイルに「**ADFMovieReward.cpp**」と「**jp_tjkapp_adfurikun_moviereward_cocos2dx_AdfurikunRewardActivityBridge.cpp**」を追加します。

##### リワード広告 ライフサイクル

追加した動画リワードSDKのサポートクラスは、Activityのライフサイクルに合わせる必要があります。<br>
アプリで使用するActivityに、サポートクラスのライフサイクルメソッドを記述して下さい。

```java
public class AppActivity extends Cocos2dxActivity{
	AdfurikunRewardActivityBridge mAdfurikunRewardBridge;

	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		// サポートクラス インスタンス作成
        mAdfurikunRewardBridge = new
		AdfurikunRewardActivityBridge(this);
	}

    @Override
	protected void onResume() {
		super.onResume();
		// onResume内でRewardActivityBridge onResumeメソッドを
    	// 呼び出してください
		mAdfurikunRewardBridge.onResume();
	}

	@Override
	protected void onPause() {
		// onPause内でRewardActivityBridge onPauseメソッドを
		// 呼び出してください
    	mAdfurikunRewardBridge.onPause();
    	super.onPause();
	}

	@Override
	protected void onDestroy() {
		// onDestroy内でRewardActivityBridge onDestroyメソッドを
    	// 呼び出してください
    	mAdfurikunRewardBridge.onDestroy();
    	super.onDestroy();
	}
}
```

#### インタースティシャル広告導入

1. サンプルに同梱している「**Classes/adfurikun**」フォルダを、アプリのプロジェクトの「 **Classes**」にコピーしてください。<br>
2. 同様に、「**/AdfurikunSampleCocos2dx/proj.android-studio_v3/app/src/jp**」フォルダをアプリのプロジェクトの「**src**」にコピーしてください。<br>
3. アプリのプロジェクトの「**src/jni/Android.mk**」ファイルに「**ADFMovieReward.cpp**」と「**jp_tjkapp_adfurikun_interstitial_cocos2dx_AdfurikunInterstitialActivityBridge.cpp**」を追加します。

##### インタースティシャル広告 ライフサイクル

追加した動画リワードSDKのサポートクラスは、Activityのライフサイクルに合わせる必要があります。<br>
アプリで使用するActivityに、サポートクラスのライフサイクルメソッドを記述して下さい。

```java

public class AppActivity extends Cocos2dxActivity{
	AdfurikunInterstitialActivityBridge mAdfurikunInterstitialBridge;

	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		// サポートクラス インスタンス作成
        mAdfurikunInterstitialBridge = new
		AdfurikunInterstitialActivityBridge(this);
	}

    @Override
	protected void onResume() {
		super.onResume();
		// onResume内でInterstitialActivityBridge onResumeメソッドを
		// 呼び出してください
		mAdfurikunInterstitialBridge.onResume();
	}

	@Override
	protected void onPause() {
		// onPause内でInterstitialActivityBridge onPauseメソッドを
		// 呼び出してください
    	mAdfurikunInterstitialBridge.onPause();
    	super.onPause();
	}

	@Override
	protected void onDestroy() {
		// onDestroy内でRewardActivityBridge onDestroyメソッドを
        // 呼び出してください
    	mAdfurikunInterstitialBridge.onDestroy();
    	super.onDestroy();
	}
}
```

アプリ終了時、バックキーやホーム画面を押下時にインタースティシャル広告を表示するのは、 Googleの広告ポリシーに抵触する可能性がある為お控え下さい。<br>
詳しくは、下記サイトでご確認ください。<br>
アプリ、サードパーティー 広告、または端末の機能の妨害 (https://play.google.com/intl/ja/about/monetization-ads/ads/)</span>

#### ネイティブ広告導入
<span style="color:red;">・ネイティブ広告のサポート対象はAndroid OS 4.0 (API Level 14) 以上となります<br></span>

1. サンプルに同梱している「**Classes/adfurikun**」フォルダを、アプリのプロジェクトの「 **Classes**」にコピーしてください。<br>
2. 同様に、「**/AdfurikunSampleCocos2dx/proj.android-studio_v3/app/src/jp**」フォルダをアプリのプロジェクトの「**src**」にコピーしてください。<br>
3. アプリのプロジェクトの「**src/jni/Android.mk**」ファイルに「**ADFMovieReward.cpp**」と「**jp_tjkapp_adfurikun_nativead_cocos2dx_AdfurikunNativeAdActivityBridge.cpp**」を追加します。

##### ネイティブ広告 ライフサイクル

追加した動画リワードSDKのサポートクラスは、Activityのライフサイクルに合わせる必要があります。<br>
アプリで使用するActivityに、サポートクラスのライフサイクルメソッドを記述して下さい。

```java

public class AppActivity extends Cocos2dxActivity{
	AdfurikunNativeAdActivityBridge mAdfurikunNativeAdBridge;

	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		// サポートクラス インスタンス作成
        mAdfurikunNativeAdBridge = new
		AdfurikunNativeAdActivityBridge(this);
	}

    @Override
	protected void onResume() {
		super.onResume();
		// onResume内でNativeAdActivityBridge onResumeメソッドを
		// 呼び出してください
		mAdfurikunNativeAdBridge.onResume();
	}

	@Override
	protected void onPause() {
		// onPause内でNativeAdActivityBridge onPauseメソッドを
		// 呼び出してください
    	mAdfurikunNativeAdBridge.onPause();
    	super.onPause();
	}

	@Override
	protected void onDestroy() {
		// onDestroy内でNativeAdActivityBridge onDestroyメソッドを
        // 呼び出してください
    	mAdfurikunNativeAdBridge.onDestroy();
    	super.onDestroy();
	}
}
```

#### レクタングル広告
<span style="color:red;">・レクタングルのサポート対象はAndroid OS 4.0 (API Level 14) 以上となります<br></span>

1. サンプルに同梱している「**Classes/adfurikun**」フォルダを、アプリのプロジェクトの「 **Classes**」にコピーしてください。<br>
2. 同様に、「**/AdfurikunSampleCocos2dx/proj.android-studio_v3/app/src/jp**」フォルダをアプリのプロジェクトの「**src**」にコピーしてください。<br>
3. アプリのプロジェクトの「**src/jni/Android.mk**」ファイルに「**ADFMovieReward.cpp**」と「**jp_tjkapp_adfurikun_rectangle_cocos2dx_AdfurikunRectangleActivityBridge.cpp**」を追加します。

##### レクタングル広告 ライフサイクル

追加した動画リワードSDKのサポートクラスは、Activityのライフサイクルに合わせる必要があります。<br>
アプリで使用するActivityに、サポートクラスのライフサイクルメソッドを記述して下さい。

```java

public class AppActivity extends Cocos2dxActivity{
	AdfurikunRectangleActivityBridge mAdfurikunRectangleBridge;

	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		// サポートクラス インスタンス作成
        mAdfurikunRectangleBridge = new
		AdfurikunRectangleActivityBridge(this);
	}

    @Override
	protected void onResume() {
		super.onResume();
		// onResume内でNativeAdActivityBridge onResumeメソッドを
		// 呼び出してください
		mAdfurikunRectangleBridge.onResume();
	}

	@Override
	protected void onPause() {
		// onPause内でNativeAdActivityBridge onPauseメソッドを
		// 呼び出してください
    	mAdfurikunRectangleBridge.onPause();
    	super.onPause();
	}

	@Override
	protected void onDestroy() {
		// onDestroy内でNativeAdActivityBridge onDestroyメソッドを
        // 呼び出してください
    	mAdfurikunRectangleBridge.onDestroy();
    	super.onDestroy();
	}
}
```

#### バナー広告
<span style="color:red;">・バナーのサポート対象はAndroid OS 4.0 (API Level 14) 以上となります<br></span>

1. サンプルに同梱している「**Classes/adfurikun**」フォルダを、アプリのプロジェクトの「 **Classes**」にコピーしてください。<br>
2. 同様に、「**/AdfurikunSampleCocos2dx/proj.android-studio_v3/app/src/jp**」フォルダをアプリのプロジェクトの「**src**」にコピーしてください。<br>
3. アプリのプロジェクトの「**src/jni/Android.mk**」ファイルに「**ADFMovieReward.cpp**」と「**jp_tjkapp_adfurikun_banner_cocos2dx_AdfurikunBannerActivityBridge.cpp**」を追加します。

##### バナー広告 ライフサイクル

追加した動画リワードSDKのサポートクラスは、Activityのライフサイクルに合わせる必要があります。<br>
アプリで使用するActivityに、サポートクラスのライフサイクルメソッドを記述して下さい。

```java

public class AppActivity extends Cocos2dxActivity{
	AdfurikunBannerActivityBridge mAdfurikunBannerBridge;

	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		// サポートクラス インスタンス作成
        mAdfurikunBannerBridge = new
		AdfurikunBannerActivityBridge(this);
	}

    @Override
	protected void onResume() {
		super.onResume();
		// onResume内でNativeAdActivityBridge onResumeメソッドを
		// 呼び出してください
		mAdfurikunBannerBridge.onResume();
	}

	@Override
	protected void onPause() {
		// onPause内でNativeAdActivityBridge onPauseメソッドを
		// 呼び出してください
    	mAdfurikunBannerBridge.onPause();
    	super.onPause();
	}

	@Override
	protected void onDestroy() {
		// onDestroy内でNativeAdActivityBridge onDestroyメソッドを
        // 呼び出してください
    	mAdfurikunBannerBridge.onDestroy();
    	super.onDestroy();
	}
}
```

### 3. ProGuardの設定

1. ProGuardを有効にする場合 、以下の内容を**proguard-rules.pro**へ追記してください。<br>
2. 各ADNWのProGuardの設定に関しては、各ADNWページを参照してください。

```gradle

# <-- Cocos2dx -->
-keep class org.cocos2dx.lib.** { *; }
-keep class com.chukong.cocosplay.** { *; }
-keep class org.cocos2dx.cpp.AppActivity { *; }
-keep class jp.tjkapp.adfurikun.movieinterstitial.cocos2dx.** { *; }
-keep class jp.tjkapp.adfurikun.movienative.cocos2dx.** { *; }
-keep class jp.tjkapp.adfurikun.moviereward.cocos2dx.** { *; }

# <!-- 動画SDK ProGuard設定 ->

# MovieReward
-keep interface jp.tjkapp.adfurikunsdk.moviereward.**
-keep class jp.tjkapp.adfurikunsdk.moviereward.** {
public *;
}
-dontwarn jp.tjkapp.adfurikunsdk.moviereward.**

-keep class com.glossomads.** { *; }
-dontwarn android.webkit.**

## Support for Movie Reward Unity
-keep interface com.unity3d.player.**
-keep class com.unity3d.player.**
-dontwarn com.unity3d.player.**
-dontnote
```

### 4. AndroidManifest.xml設定

AndroidManifest.xmlにて、以下のように設定が必須となります。

**■permission**<br>

<span style="color:red;">＊1.8.1より前のバージョンのマニュアルに記載してある"WRITE_EXTERNAL_STORAGE"は不要のため、必須パーミッションから削除しました</span>

```xml
<!-- 広告取得の為にインターネットアクセス -->
<uses-permission android:name="android.permission.INTERNET"/>
<!-- ネットワーク接続判定 -->
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

**■Activity**<br>

<span style="color:red;">＊2.17.0以前と2.18.0以降でGlossomAdsFullScreenのパッケージ名が変更されております。</span>

2.17.0以前
```xml
<activity android:name="com.glossomads.View.GlossomAdsFullScreen"
          android:configChanges="keyboardHidden|orientation|screenSize"
          android:theme="@android:style/Theme.Black.NoTitleBar.Fullscreen" />
```

2.18.0以降
```xml
<activity android:name="com.glossomads.sdk.GlossomAdsFullScreen"
          android:configChanges="keyboardHidden|orientation|screenSize"
          android:hardwareAccelerated="true"
          android:theme="@android:style/Theme.Black.NoTitleBar.Fullscreen" />
<activity android:name="com.glossomads.sdk.GlossomBillboardAdActivity"
          android:configChanges="keyboardHidden|orientation|screenSize|smallestScreenSize"
          android:hardwareAccelerated="true"
          android:theme="@android:style/Theme.Translucent.NoTitleBar.Fullscreen"/>
```

3.0.0以降
```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```

<span style="color:red;">※重要 : バージョン2.5から必須</span>

各アドネットワーク導入の際に必要なAndroidManifestの設定は各アドネットワークのページに記載しておりますので、そちらをご確認ください。<br>

**■networkSecurityConfig**<br>
Android OS 9以上より、http通信についてはsecurity許可が必要になりましたので、下記のように追加する必要があります。
```xml
 <application
      android:networkSecurityConfig="@xml/network_security_config"
      ... >
```

「**res/xml**」のフォルダに「**network_security_config.xml**」を追加する必要があります。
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

### 5. app/build.gradleの設定

　<span style="color:red;">＊1.13.0以降、64Kを超えるメソッド数に達して、ビルドエラーが発生した場合は、app/build.gradleにて、以下のような設定の追加が必要となります。</span>

**■defaultConfig**<br>
  `multiDexEnabled true` を下記のように追加します。<br>

```xml
defaultConfig {
    // ~省略~
    multiDexEnabled true
}
```
**■dependencies** <br>
`compile 'com.android.support:multidex:1.0.1'` を下記のように追加します。<br>

```xml
dependencies {
    // ~省略~
    compile 'com.android.support:multidex:1.0.1'
}
```
### 6. Applicationクラスの設定

　<span style="color:red;">＊1.13.0以降、64Kを超えるメソッド数に達して、アプリのminsdkversionが21未満の場合は、Applicationクラスに以下のような設定の追加が必要となります。</span>

**■MultiDexApplication** <br>
Applicationクラスに`MultiDexApplication`を継承して、`MultiDex.install(this)`処理を下記のように追加します。
```xml
public class Application extends MultiDexApplication {
    @Override
    protected void attachBaseContext(Context base) {
        MultiDex.install(this);
        super.attachBaseContext(base);
    }
    // ~省略~
}
```
