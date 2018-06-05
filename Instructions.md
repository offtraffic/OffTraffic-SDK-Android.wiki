This is the official OffTraffic.io Android SDK

In order to download the latest .aar file go here:

Instructions:
Import the offtraffic.aar file
Write in your gradle file

Code:
//use this function to initialize the sdk
OffTraffic.Initialize(getApplicationContext(), publisher_id, other_id);
//use this function to download interstitials locally
OffTraffic.downloadInterstitials();
//use this function to show an interstitial
OffTraffic.showInterstitial();