## SDK導入方法

1. google-play-services_libを導入
「google-play-services_lib」を導入していない場合は、build.gradleに記述を追加してください。<br>
アドフリくん単体では「play-services-ads」のみで構いません。<br>

2. アプリのプロジェクトに「**libs**」フォルダがない場合は、作成してください。<br>
上記の「**libs**」フォルダに「**/Android_libs**」の中身をコピーしてください。<br>

3. build.gradle (Module: app)に以下を追記してください。<br>
SDKの導入
*x.y.zは実際のバージョンへ書き替えてください*
```
//設定箇所root/app/build.gradle
dependencies {
    implementation files('libs/adfurikunsdk-x.y.z.aar')
}
```

4. Adnetworkの導入
```
//設定箇所root/app/build.gradle
  apply from: 'libs/adfurikunsdk-adnw-maven.gradle'
```

5. Support Libraryの導入
```
//設定箇所root/app/build.gradle
  apply from: 'libs/adfurikunsdk-support-legacy.gradle'
```

*詳細は、[Android版マニュアル](https://github.com/glossom-dev/AdfurikunSDK-Android/wiki)をご参考下さい。*

## リワード広告導入

1. 使用しているCocos2dxのバージョンが3.x.xの場合は、サンプルに同梱している「**Classes/v3/adfurikun**」フォルダを、アプリのプロジェクトの「 **Classes**」にコピーしてください。<br>
Cocos2dxのバージョンが2.x.xの場合は、サンプルに同梱している「**Classes/v2/adfurikun**」フォルダを、アプリのプロジェクトの「 **Classes**」にコピーしてください。<br>

2. 同様に、「**/AdfurikunSampleCocos2dx/proj.android-studio_v3/app/src/jp**」フォルダをアプリのプロジェクトの「**src**」にコピーしてください。<br>
3. アプリのプロジェクトの「**src/jni/Android.mk**」ファイルに「**ADFMovieReward.cpp**」と「**jp_tjkapp_adfurikun_moviereward_cocos2dx_AdfurikunRewardActivityBridge.cpp**」を追加します。

![Android Studio](images/setting/android/1-1-1.png)

### リワード広告 ライフサイクル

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

## インタースティシャル広告導入

1. サンプルに同梱している「**Classes/adfurikun**」フォルダを、アプリのプロジェクトの「 **Classes**」にコピーしてください。<br>
2. 同様に、「**/AdfurikunSampleCocos2dx/proj.android-studio_v3/app/src/jp**」フォルダをアプリのプロジェクトの「**src**」にコピーしてください。<br>
3. アプリのプロジェクトの「**src/jni/Android.mk**」ファイルに「**ADFMovieReward.cpp**」と「**jp_tjkapp_adfurikun_moviereward_cocos2dx_AdfurikunInterstitialActivityBridge.cpp**」を追加します。

### インタースティシャル広告 ライフサイクル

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

## ネイティブ広告導入
<span style="color:red;">・ネイティブ広告のサポート対象はAndroid OS 4.0 (API Level 14) 以上となります<br></span>

1. サンプルに同梱している「**Classes/adfurikun**」フォルダを、アプリのプロジェクトの「 **Classes**」にコピーしてください。<br>
2. 同様に、「**/AdfurikunSampleCocos2dx/proj.android-studio_v3/app/src/jp**」フォルダをアプリのプロジェクトの「**src**」にコピーしてください。<br>
3. アプリのプロジェクトの「**src/jni/Android.mk**」ファイルに「**ADFMovieReward.cpp**」と「**jp_tjkapp_adfurikun_moviereward_cocos2dx_AdfurikunNativeAdActivityBridge.cpp**」を追加します。

### ネイティブ広告 ライフサイクル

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

## レクタングル広告
<span style="color:red;">・レクタングルのサポート対象はAndroid OS 4.0 (API Level 14) 以上となります<br></span>

1. サンプルに同梱している「**Classes/adfurikun**」フォルダを、アプリのプロジェクトの「 **Classes**」にコピーしてください。<br>
2. 同様に、「**/AdfurikunSampleCocos2dx/proj.android-studio_v3/app/src/jp**」フォルダをアプリのプロジェクトの「**src**」にコピーしてください。<br>
3. アプリのプロジェクトの「**src/jni/Android.mk**」ファイルに「**ADFMovieReward.cpp**」と「**jp_tjkapp_adfurikun_moviereward_cocos2dx_AdfurikunRectangleActivityBridge.cpp**」を追加します。

### レクタングル広告 ライフサイクル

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

## バナー広告
<span style="color:red;">・バナーのサポート対象はAndroid OS 4.0 (API Level 14) 以上となります<br></span>

1. サンプルに同梱している「**Classes/adfurikun**」フォルダを、アプリのプロジェクトの「 **Classes**」にコピーしてください。<br>
2. 同様に、「**/AdfurikunSampleCocos2dx/proj.android-studio_v3/app/src/jp**」フォルダをアプリのプロジェクトの「**src**」にコピーしてください。<br>
3. アプリのプロジェクトの「**src/jni/Android.mk**」ファイルに「**ADFMovieReward.cpp**」と「**jp_tjkapp_adfurikun_moviereward_cocos2dx_AdfurikunBannerActivityBridge.cpp**」を追加します。

### バナー広告 ライフサイクル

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

## ネイティブFLEX広告導入

1. サンプルに同梱している「**Classes/adfurikun**」フォルダを、アプリのプロジェクトの「 **Classes**」にコピーしてください。<br>
2. 同様に、「**AdfurikunRewardActivityBridge.java**」が入っている「**src/jp**」フォルダをアプリのプロジェクトの「**src**」にコピーしてください。<br>
3. 同様に、「**/AdfurikunSampleCocos2dx/proj.android-studio_v3/app/src/jp**」フォルダをアプリのプロジェクトの「**src**」にコピーしてください。<br>
4. アプリのプロジェクトの「**src/jni/Android.mk**」ファイルに「**ADFMovieReward.cpp**」と「**jp_tjkapp_adfurikun_moviereward_cocos2dx_AdfurikunRewardActivityBridge.cpp**」を追加します。

### ネイティブFLEX広告 ライフサイクル

追加した動画リワードSDKのサポートクラスは、Activityのライフサイクルに合わせる必要があります。<br>
アプリで使用するActivityに、サポートクラスのライフサイクルメソッドを記述して下さい。

```java
public class AppActivity extends Cocos2dxActivity{
	AdfurikunNativeAdFlexActivityBridge mAdfurikunNativeAdFlexBridge;

	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		// サポートクラス インスタンス作成
        mAdfurikunNativeAdFlexBridge = new
		AdfurikunNativeAdFlexActivityBridge(this);
	}

    @Override
	protected void onResume() {
		super.onResume();
		// onResume内でNativeAdFlexActivityBridge onResumeメソッドを
    	// 呼び出してください
		mAdfurikunNativeAdFlexBridge.onResume();
	}

	@Override
	protected void onPause() {
		// onPause内でNativeAdFlexActivityBridge onPauseメソッドを
		// 呼び出してください
    	mAdfurikunNativeAdFlexBridge.onPause();
    	super.onPause();
	}

	@Override
	protected void onDestroy() {
		// onDestroy内でNativeAdFlexActivityBridge onDestroyメソッドを
    	// 呼び出してください
    	mAdfurikunNativeAdFlexBridge.onDestroy();
    	super.onDestroy();
	}
}
```

## ProGuardの設定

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

##<a id="setting-android-16"></a>2-16. AndroidManifest.xml設定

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

**■google-play-serivces**<br>
Google Mobile Ads SDK(google-play-serivces.jar)向けに以下の要素を追加します。

```xml
 <meta-data android:name="com.google.android.gms.version" 
            android:value="@integer/google_play_services_version" />
```

 versions.xmlのresources要素に含まれるinteger 値を、ご利用のGoogle Mobile Ads SDK (google-play-serivces_lib /res/values/versions.xml)と同一にします。

```xml
 <?xml version="1.0" encoding="utf-8"?>
 <resources>
	<integer name="google_play_services_version">7327000</integer>
 </resources>
```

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

## app/build.gradleの設定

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
## Applicationクラスの設定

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
