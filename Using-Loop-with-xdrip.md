**US-Dexcom Account - Currently working:**

*Requirements:*
* a US-dexcom account -- set up using a VPN if outside the US **Note**: a clarity account doesn't work 

*Setup:*
* add dexcom account under dexcom share upload in xdrip+
* make sure to select the checkbox - upload to Dexcom Servers in xdrip+ 
* add dexcom account details in loop, under settings -> services -> Dexcom Share
* make sure 'G4 share receiver' is off

*Misc:*

To check if the data upload is successful you can use a US version of the follow app and add yourself as a follower in xdrip+.

**non-US Dexcom account - Untested**

**Note:** this requires compiling own version of xdrip+ and altering loop code

Update:

This version of [xdrip+] (https://github.com/NightscoutFoundation/xDrip/tree/609f35bd1c9c42f0041da567ed6163fc7a81c717) has an option under 'dexcom share server upload' to select region if using a non-US dexcom account uncheck the 'Dexcom USA based account box'. This update is slated to appear in the next xdrip+ nightly.


*Requirements:*
* a non-US-dexcom account
* Android studio or someway to build xdrip+

*Setup:*
* In `xDrip-plus/app/src/main/java/com/eveningoutpost/dexdrip/ShareModels/ShareRest.java` change the variable `SHARE_BASE_URL` from `https://share2.dexcom.com/ShareWebServices/Services/` to `https://shareous1.dexcom.com/ShareWebServices/Services/`
* compile and install xdrip+
* add dexcom account under dexcom share upload in xdrip+
* *optional*: install a non-US version of the follow app and invite yourself to see if uploading is successful. This can take 5-10 minutes.

**NOTE: the remaining steps are untested**
* In `Loop/Loop/Managers/KeychainManager+Loop.swift` change `DexcomShareURL = URL(string:https://share1.dexcom.com")` to `DexcomShareURL = URL(string:https://shareous1.dexcom.com")`
* compile and install Loop as normal
* add dexcom account details in loop, under settings -> services -> Dexcom Share
* make sure 'G4 share receiver' is off

*Misc:*

This is untested. Also there may be an update to xdrip+ which will have the option to switch between the `share2` and `shareous1` variables within the app.

