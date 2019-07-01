### MaioAds Class
[getSdkVersion()](https://github.com/imobile-maio/maio-Android-SDK/wiki/API-Reference-(EN)#getsdkversion)  
[init(Activity activity, String mediaId, MaioAdsListener listener)](https://github.com/imobile-maio/maio-Android-SDK/wiki/API-Reference-(EN)#initactivity-activity-string-mediaid-maioadslistener-listener)  
[setAdTestMode(boolean testMode)](https://github.com/imobile-maio/maio-Android-SDK/wiki/API-Reference-(EN)#setadtestmodeboolean-testmode)  
[setMaioAdsListener(MaioAdsListener listener)](https://github.com/imobile-maio/maio-Android-SDK/wiki/API-Reference-(EN)#setmaioadslistenermaioadslistener-listener)  
[canShow()](https://github.com/imobile-maio/maio-Android-SDK/wiki/API-Reference-(EN)#canshow)  
[canShow(String zoneId)](https://github.com/imobile-maio/maio-Android-SDK/wiki/API-Reference-(EN)#canshowstring-zoneid)  
[show()](https://github.com/imobile-maio/maio-Android-SDK/wiki/API-Reference-(EN)#show)  
[show(String zoneId)](https://github.com/imobile-maio/maio-Android-SDK/wiki/API-Reference-(EN)#showstring-zoneid)

### MaioAdsListener Class

[onInitialized()](https://github.com/imobile-maio/maio-Android-SDK/wiki/API-Reference-(EN)#oninitialized)  
[onChangedCanShow(String zoneId, boolean newValue)](https://github.com/imobile-maio/maio-Android-SDK/wiki/API-Reference-(EN)#onchangedcanshowstring-zoneid-boolean-newvalue)  
[onOpenAd(String zoneId)](https://github.com/imobile-maio/maio-Android-SDK/wiki/API-Reference-(EN)#onopenadstring-zoneid)  
[onStartedAd(String zoneId)](https://github.com/imobile-maio/maio-Android-SDK/wiki/API-Reference-(EN)#onstartedadstring-zoneid)  
[onFinishedAd(int playtime, boolean skipped, int duration, String zoneId)](https://github.com/imobile-maio/maio-Android-SDK/wiki/API-Reference-(EN)#onfinishedadint-playtime-boolean-skipped-int-duration-string-zoneid)  
[onClickedAd(String zoneId)](https://github.com/imobile-maio/maio-Android-SDK/wiki/API-Reference-(EN)#onclickedadstring-zoneid)  
[onClosedAd(String zoneId)](https://github.com/imobile-maio/maio-Android-SDK/wiki/API-Reference-(EN)#onclosedadstring-zoneid)  
[onFailed(FailNotificationReason reason, String zoneId)](https://github.com/imobile-maio/maio-Android-SDK/wiki/API-Reference-(EN)#onfailedfailnotificationreason-reason-string-zoneid)  

### [FailNotificationReason Enum](https://github.com/imobile-maio/maio-Android-SDK/wiki/API-Reference-(EN)#failnotificationreason-enum-1)    

## MaioAds Class

#### getSdkVersion()

Get maio SDK version number.

##### Version

v1.0.2 +

##### Declaration

``` java
    public static String getSdkVersion()
```

***

#### init(Activity activity, String mediaId, MaioAdsListener listener)

Initialize the SDK.


##### Declaration

``` java
    public static void init(Activity activity, String mediaId, MaioAdsListener listener)
```

##### Parameters

* *activity*  

  Application activity

* *mediaId*  

  The mediaid generated for your application located in the maio dashboard 

* *listener*  

  Listener to capture SDK events

##### Example

``` java
    MaioAds.init(this, MEDIA_ID, new MaioAdsListener() {

        // SDK prepared event
        @Override
        public void onInitialized() {}

        // SDK status change from Can Show video to Cannot Show Video event
        @Override
        public void onChangedCanShow(String zoneId, boolean newValue) {}
        
        // Video about to play event
        @Override
        public void onOpenAd(String zoneId) {}
        
        // Video started event
        @Override
        public void onStartedAd(String zoneId) {}
        
        // Video finished event
        @Override
        public void onFinishedAd(int playtime, boolean skipped, int duration, String zoneId) {}
        
        // Video Endcard closed event
        @Override
        public void onClosedAd(String zoneId) {}
        
        // Video Endcard clicked event
        @Override
        public void onClickedAd(String zoneId) {}
        
        // Error event
        @Override
        public void onFailed(FailNotificationReason reason, String zoneId) {}
    });
```

***

#### setAdTestMode(boolean testMode)

Set SDK to test mode.

##### Declaration

``` java
public static void setAdTestMode(boolean testMode)
```

##### Parameters

* *testMode*

  To run the SDK in test mode use true, otherwise use false.
  Set test mode to `true` while developing your app and `false` once released to Play Store （default value is `false`）.

##### Example

``` java

    // Sets SDK to test mode. Comment out when it is time to release your app.
    MaioAds.setAdTestMode(true);

    // SDK inititialize
    MaioAds.init(this, MEDIA_ID, new MaioAdsListener() {
    });
```

***

#### setMaioAdsListener(MaioAdsListener listener)

Set listener to capture SDK events.

##### Declaration

``` java    
    public static void setMaioAdsListener(MaioAdsListener listener)
```

##### Parameters

* *listener*

  Listener to capture SDK events


***

#### canShow()

Default zone is ready to show a video ad `true` is returned, else `false` is returned.
※Used when running 1 zone.

##### Declaration

``` java
    public static boolean canShow()
```

##### Example

``` java
    if (MaioAds.canShow()) {
        MaioAds.show();
    }
```

***

#### canShow(String zoneId)

Specified zone is ready to show a video ad `true` is returned, else `false` is returned.
※Used when running multiple zones.

##### Declaration

``` java
    public static boolean canShow(String zoneId)
```

##### Parameters

* *zoneId*

  ZoneId of the zone you want to display a video ad for.

##### Example

``` java
    if(MaioAds.canShow(ZONE_ID1)) {
        MaioAds.show(ZONE_ID1);
    }
```

***

#### show()

Display video ad for default zone.
※Used when running 1 zone.

##### Declaration

``` java
    public static void show()
```

##### Example

``` java
    if (MaioAds.canShow()) {
        MaioAds.show();
    }
```

***

#### show(String zoneId)

Display video ad for specified zone.
※Used when running multiple zones.

##### Declaration

``` java
    public static void show(String zoneId)
```

##### Parameters

* *zoneId*

  ZoneId of the zone you want to display a video ad for.

##### Example

``` java
    if(MaioAds.canShow(ZONE_ID1)) {
        MaioAds.show(ZONE_ID1);
    }
```

## MaioAdsListener Class


#### onInitialized()

Called when all zones have been prepared

##### Declaration

``` java
public void onInitialized()
``` 

***

#### onChangedCanShow(String zoneId, boolean newValue)

Called when a zones status has changed from Can Show Video to Cannot Show Video

##### Declaration

``` java
public void onChangedCanShow(String zoneId, boolean newValue)
```


##### Parameters

* *zoneId*

  Status changed zoneId

* *newValue*

  Current Status. `true` = Can Show Video `false` = Cannot Show Video

##### Example

``` java

void onChangedCanShow(String zoneId, boolean newValue) {
    if(newValue){
        MaioAds.show(zoneId);
    }
}

``` 

***

#### onOpenAd(String zoneId)

Called when video is about to play.
Only called once, not called on replays.

##### Declaration

``` java
public void onOpenAd(String zoneId)
```

##### Parameters

* *zoneId*

  ZoneId for ad being played

***

#### onStartedAd(String zoneId)

Called when video starts.

##### Declaration

``` java
public void onStartedAd(String zoneId)
```

##### Parameters

* *zoneId*

  ZoneId for ad being played

***

#### onFinishedAd(int playtime, boolean skipped, int duration, String zoneId)

Called when video finished playing.
Only called once, not called on replays.

##### Declaration

``` java
public void onFinishedAd(int playtime, boolean skipped, int duration, String zoneId)
```

##### Parameters

* *zoneId*

  ZoneId for ad being played

* *playtime*

  Amount of seconds video was actually played

* *skipped*

  If video was skipped `true` else `false`

* *duration*

  Actual video length in seconds

##### Example

``` java
    public void onFinishedAd(int playtime, boolean skipped, int duration, String zoneId) {
        // TODO: code to reward user
    }
``` 

***

#### onClickedAd(String zoneId)

Called when end card is clicked going to store/website.

##### Declaration

``` java
public void onClickedAd(String zoneId)
``` 

##### Parameters

* *zoneId*

ZoneId for clicked ad

***

#### onClosedAd(String zoneId)

Called when the ad is closed.

##### Declaration

``` java
public void onClosedAd(String zoneId)
``` 

##### Parameters

* *zoneId*

  ZoneId for closed ad

***

#### onFailed(FailNotificationReason reason, String zoneId)

Called when there is an SDK error.
SDK error are for debugging purpose only.

##### Declaration

``` java
public void onFailed(FailNotificationReason reason, String zoneId)
```

##### Parameters

* *zoneId*

  Zone that caused error

* *reason*

  Reason for error

## FailNotificationReason Enum

maio SDK error types

* *AD_STOCK_OUT*

  Out of ads

* *RESPONSE*

  Problem with response from server

* *NETWORK_NOT_READY*

  No network

* *NETWORK*

  Network error (timeout, client error etc)

* *UNKNOWN*

  Unknown error (threading/async tasks, file server errors etc)

* *VIDEO*

  Video ad error
