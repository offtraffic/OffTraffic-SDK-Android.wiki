**This is the official OffTraffic.io Android SDK**

In order to download the latest .aar file go here:

_Instructions:_
* Import the offtraffic.aar file
* Write in your gradle file

Code:
* _//use this function to initialize the sdk_
* OffTraffic.Initialize(getApplicationContext(), publisher_id, other_id);
* _//use this function to download interstitials locally_
* OffTraffic.downloadInterstitials();
* _//use this function to show an interstitial_
* OffTraffic.showInterstitial();