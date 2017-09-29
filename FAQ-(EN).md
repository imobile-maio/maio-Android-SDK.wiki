## Vocabulary
<dl>
<dt>Media</dt>
<dd>App that will run ads</dd>
<dt>Zone</dt>
<dd>A zone is a virtual spot that ads will be displayed in (multiple zones possible). Can be divided by category, position etc.</dd>
<dt>Frequency/Recency limit</dt>
<dd>Cap used to determine how many times in a set period to show a user an ad, and how long to wait before showing the same ad.</dd>
</dl>

## Ads are not displaying
  It takes a little bit of time for the SDK to initilialize. 
  Also another way of troubleshooting is checking for error codes(https://github.com/imobile-maio/maio-Android-SDK/wiki/API-Reference-(EN)#failnotificationreason-enum-1)

## zoneID 
  zoneID is the id of the which ads will be displayed.  

## Listners are not being called.

  Check the following links to make sure you have set them up correctly [maioAdsListener](https://github.com/imobile-maio/maio-Android-SDK/wiki/API-Reference-(EN)#maioadslistener-class-1)
  [1. Displaying Ads](https://github.com/imobile-maio/maio-Android-SDK/wiki/Implementation#1-%E5%BA%83%E5%91%8A%E3%81%AE%E8%A1%A8%E7%A4%BA%E6%96%B9%E6%B3%95)

## Supported version

  Android 4.1+

## What happens to unsupported devices.

  When an unsupported device is used [canShow](https://github.com/imobile-maio/maio-Android-SDK/wiki/API-Reference-(EN)#canshow) will always return false.

## Creating a new mediaID/zoneID

  New media and zone ids can be created from our publisher dashboard.
 
## How long does it take for the SDK to finish initializing?
SDK needs to download the video ad to display in order to initilialize. 
Depending on the throughput of the CDN and assuming a Wifi environment it takes about 3 seconds.
On a mobile only network the amount of time is highly variable.
