## 1. Displaying Ads

Assumes you have setup the project in Android Studio ( [Android Studio](https://github.com/imobile-maio/maio-Android-SDK/wiki/Project-Setup---Android-Studio) | [Eclipse](https://github.com/imobile-maio/maio-Android-SDK/wiki/Project-Setup---Eclipse) )

```java
// Maio SDK import
import jp.maio.sdk.android.FailNotificationReason;
import jp.maio.sdk.android.MaioAds;
import jp.maio.sdk.android.MaioAdsListener;

// Sets SDK to test mode. Comment out when it is time to release your app.
MaioAds.setAdTestMode(true);

// SDK inititialize
MaioAds.init(this, MEDIA_ID, new MaioAdsListener() {
    @Override
    // SDK prepared event
    public void onInitialized() {
    }
    @Override
    // SDK status change from Can Show video to Cannot Show Video event
    public void onChangedCanShow(String zoneId, boolean newValue) {
    }
    @Override
    // Video about to play event
    public void onOpenAd(String zoneId) {
    }
    @Override
    // Video started event
    public void onStartedAd(String zoneId) {
    }
    @Override
    // Video finished event
    public void onFinishedAd(int playtime, boolean skipped, int duration, String zoneId) {
    }
    @Override
    // Video Endcard closed event
    public void onClosedAd(String zoneId) {
    }
    @Override
    // Video Endcard clicked event
    public void onClickedAd(String zoneId) {
    }
    @Override
    // Error event
    public void onFailed(FailNotificationReason reason, String zoneId) {
    }
});

// Display Ad
if(MaioAds.canShow(ZONE_ID1)){  //Use when running 1 zone -> MaioAds.canShow()
    MaioAds.show(ZONE_ID1);     //Use when running 1 zone -> MaioAds.show()
}
```

## 2. Set listener to capture SDK events.

  By setting listeners you can capture events from Maio SDK.
  For more information on how to set them up reference 「1. Displaying Ads」

  - Called when SDK has inititialized

    Called only once on inititialization

    ```java
    public void onInitialized(){
        
    }
    ```

  - Called when SDK status change from Can Show video to Cannot Show Video event
    

    ```java
    /**
     * @param String zoneId Status changed zoneId
     * @param boolean newValue Current Status. `true` = Can Show Video `false` = Cannot Show Video
     */
     public void onChangedCanShow(String zoneId, boolean newValue){
         
     }
    ```

  - Called when video is about to play.

    
	Only called once, not called on replays.
    

    ```java
    /**
     * @param zoneId String ZoneId for ad being played
     */
     public void onOpenAd(String zoneId) {
         
     }
    ```
	
	
	 - Called when video starts.

    
	Only called once, not called on replays.
    

    ```java
    /**
     * @param zoneId String ZoneId for ad being played
     */
     public void onStartedAd(String zoneId) {
         
     }
    ```
	

  - Called when video finished playing.

    Only called once, not called on replays.


    ```java
    /**
     * @param playtime Int Amount of seconds video was actually played
     * @param skipped Boolean If video was skipped `true` else `false`
     * @param duration Int Actual video length in seconds
     * @param zoneId String ZoneId for ad being played
     */
     public void onFinishedAd(int playtime, boolean skipped, int duration, String zoneId) {
        
     }
    ```

  - Called when end card is clicked going to store/website.

    

    ```java
    /**
     * @param zoneId String ZoneId for ad being clicked
     */
     public void onClickAd(String zoneId) {
         
     }
    ```

  - Called when the ad is closed.
    

    ```java
    /**
     * @param zoneId String ZoneId for closed ad
     */
     public void onClosedAd(String zoneId) {
       
     }
    ```

  - Called when there is an SDK error.

    ```java
    /**
     * @param zoneId String ZoneId that caused error
     * @param reason Enum Reason for error
     * https://github.com/imobile-maio/maio-Android-SDK/wiki/API-Reference#failnotificationreason-enum-1
     */
     public void onFailed(FailNotificationReason reason, String zoneId) {
         
     }
    ```
