## 1. SDK Setup

Copy maio.jar to the lib folder.

## 2. Google Play Services Setup

Go to SDK Tools and download the Google Repository.

![](https://github.com/imobile-maio/maio-Android-SDK/blob/wiki/images/_1.png)

Add the following dependencies to build.gradle:

```
compile 'com.google.android.gms:play-services:+'
```

![](https://github.com/imobile-maio/maio-Android-SDK/blob/wiki/images/_2.png)

## 3. Android Manifest Setup

### Maio SDK Activity Setup
Add the following activity tag:

Sample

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
    <!--Maio SDk Activity starts here-->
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
    <!-- Ends here -->
    </application>
</manifest>
```

※ Android Studio will automatically add permissions and settings for Google Play Services.

## 4. Implementation

https://github.com/imobile-maio/maio-Android-SDK/wiki/Implementation-(EN)