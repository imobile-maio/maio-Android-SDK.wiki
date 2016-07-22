# Implementation

## 1. 広告の表示方法

以下は、Project Setup ( [Android Studio](https://github.com/imobile-maio/maio-Android-SDK/wiki/Project-Setup---Android-Studio) | [Eclipse](https://github.com/imobile-maio/maio-Android-SDK/wiki/Project-Setup---Eclipse) )が完了していることを前提とします。

```java
// Maio.frameworkのインポート
import jp.maio.sdk.android.FailNotificationReason;
import jp.maio.sdk.android.MaioAds;
import jp.maio.sdk.android.MaioAdsListener;

// 広告の配信テスト設定を行います。アプリをリリースする際にはコメントアウトして下さい。
MaioAds.setAdTestMode(true);

// 動画広告初期化
MaioAds.init(this, MEDIA_ID, new MaioAdsListener() {
    @Override
    //SDK準備完了の処理
    public void onInitialized() {
    }
    @Override
    //変更時の処理
    public void onChangedCanShow(String zoneId, boolean newValue) {
    }
    @Override
    //再生直前に呼ばれる処理
    public void onOpenAd(String zoneId) {
    }
    @Override
    //再生時に呼ばれる処理
    public void onStartedAd(String zoneId) {
    }
    @Override
    //再生終了時に呼ばれる処理
    public void onFinishedAd(int playtime, boolean skipped, int duration, String zoneId) {
    }
    @Override
    //広告が閉じられた際の処理
    public void onClosedAd(String zoneId) {
    }
    @Override
    //広告クリック時に呼ばれる処理
    public void onClickedAd(String zoneId) {
    }
    @Override
    //エラー時に呼ばれる処理
    public void onFailed(FailNotificationReason reason, String zoneId) {
    }
});

// 広告を表示する
if(MaioAds.canShow(ZONE_ID1)){  //1枠の場合はMaioAds.canShow()
    MaioAds.show(ZONE_ID1);     //1枠の場合はMaioAds.show()
}
```

## 2. デリゲートで各種イベントを受け取る

  アプリにデリゲートを設定することで、 SDK からのイベント通知を取得することが可能になります。  
  デリゲートの設定方法に関しては、「1. 広告の表示方法」を参照ください。

  - 広告表示準備完了時に呼ばれるメソッド

    アクティビティ枚に一回呼び、 SDK の初期化を行います。

    ```java
    public void onInitialized(){
        // SDKの準備完了時の処理
    }
    ```

  - 広告配信可能状態の変更時に呼ばれるメソッド

    広告の配信可能状態が変更されたら呼ばれます。

    ```java
    /**
     * @param String zoneId 広告の配信状態が変更されたゾーンの識別子
     * @param boolean newValue 変更後のゾーンの状態。 trueなら配信可能。
     */
     public void onChangedCanShow(String zoneId, boolean newValue){
         // 変更時の処理
     }
    ```

  - 動画広告再生直前に呼ばれるメソッド

    広告が再生される直前に呼ばれます。  
    ※最初の再生開始の直前にのみ呼ばれ、リプレイ再生の直前には呼ばれません。

    ```java
    /**
     * @param zoneId String 広告が表示されるゾーンの識別子
     */
     public void onOpenAd(String zoneId) {
         //再生直前に呼ばれる処理
     }
    ```

  - 広告再生終了時に呼ばれるメソッド

    広告の再生が終了したら呼ばれます。  
    最初の再生終了時にのみ呼ばれ、リプレイ再生の終了時には呼ばれません。

    ```java
    /**
     * @param playtime Int 実際に再生された時間（秒）
     * @param skipped Boolean 動画がスキップされていたらtrue, それ以外なら false
     * @param duration Int 動画の再生時間（秒）
     * @param zoneId String 広告がクリックされたゾーンの識別子
     */
     public void onFinishedAd(int playtime, boolean skipped, int duration, String zoneId) {
        //再生終了時に呼ばれる処理
     }
    ```

  - 広告がクリックされた際に呼ばれるメソッド

    広告がクリックされ、 PlayStore や外部リンクに遷移した際に呼ばれます。

    ```java
    /**
     * @param zoneId String 広告がクリックされたゾーンの識別子
     */
     public void onClickAd(String zoneId) {
         // 広告クリック時に呼ばれる処理
     }
    ```

  - 広告が閉じられた際に呼ばれるメソッド

    広告が閉じられた際に呼ばれます。

    ```java
    /**
     * @param zoneId String 広告が閉じられたゾーンの識別子 
     */
     public void onClosedAd(String zoneId) {
       //広告が閉じられた際の処理
     }
    ```

  - エラー時に呼ばれるメソッド

    ```java
    /**
     * @param zoneId String エラーに関するゾーンの識別子
     * @param reason Enum エラーの理由を示す列挙値
     * https://github.com/imobile-maio/maio-Android-SDK/wiki/API-Reference#failnotificationreason-enum-1
     */
     public void onFailed(FailNotificationReason reason, String zoneId) {
         //エラー時に呼ばれる処理
     }
    ```
