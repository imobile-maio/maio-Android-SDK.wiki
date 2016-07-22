# Project Setup - Android Studio

## 1. SDKの導入

プロジェクトの lib フォルダに、 maio.jar をドラッグ＆ドロップしてください。

## 2. Google Play Servicesの導入

Android SDK より、 SDK Tools の Google Repository をダウンロードします。

![](https://github.com/imobile-maio/maio-Android-SDK/blob/wiki/images/_1.png)

build.gradle 内の dependencies に以下の記述がなければ追加します。

```
compile 'com.google.android.gms:play-services:+'
```

![](https://github.com/imobile-maio/maio-Android-SDK/blob/wiki/images/_2.png)

## 3. Android Manifest の設定

### Maio SDK アクティビティの設定追加  
Android Manifest に以下の`<activity>`タグを追加してください。  

サンプル

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
          package="com.example.test" 
          android:versionCode="1" 
          android:versionName="1.0" >
    <uses-sdk android:minSdkVersion="10" android:targetSdkVersion="23" />
    <application android:icon="@drawable/ic_launcher"
                 android:label="@string/app_name" 
                 android:theme="@style/Theme.AppCompat" >
    <activity android:name=".MainActivity" android:label="@string/app_name" >
    <intent-filter>
    <action android:name="android.intent.action.MAIN" />
    <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
    </activity>
    <!--MaioSDKアクティビティの設定追加 ここから-->
    <activity
     android:name="jp.maio.sdk.android.AdFullscreenActivity" 
     android:label="maiosdk" 
     android:configChanges="orientation|screenLayout|screenSize|smallestScreenSize" 
     android:hardwareAccelerated="true" 
     android:theme="@android:style/Theme.NoTitleBar.Fullscreen" >
    <intent-filter>
    <data android:scheme="jp.maio.sdk.android"/>
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    </intent-filter>
    </activity>
    <!-- ここまで -->
</manifest>
```

※ Google Play Services の設定とパーミッションの設定は Android Studio によって自動的に行われます。

## 4. Implementation

https://github.com/imobile-maio/maio-Android-SDK/wiki/Implementation