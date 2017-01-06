### Can I open loop, i.e. can I watch recommendations and act on them by hand if I'd like? 

Yes. Simply leave the `Closed Loop` setting turned off and you will see recommendations. You can tap the recommendations provided in Loop to enact the recommended temp basal.

### Do I need the RileyLink iOS app to run Loop? 

No. The functionality needed to communicate with your pump and CGM are embedded in Loop. Only one application can connect to a RileyLink via Bluetooth at one time, so you are better off not running the RileyLink app if you are running Loop; most if not all of the features in the RileyLink app are embedded in Loop so you may only need Loop.  

### If I am a G5 user, do I need the Dexcom G5 iOS app to run Loop? 

Dexcom G5 users will want to run the Dexcom G5 App along with Loop.

### Why do I often see no recommended basal. Is it working? 

When Loop calculates a recommended temp basal change, and the `Closed Loop` setting is enabled, it will try to enact that change automatically.  If `Closed Loop` is turned off or if Loop has trouble enacting the change, the recommendation will show up in the recommendation row.

### Why does Loop sometimes pop up the bolus screen after entering carbs, but other times it does not? 

For safety reasons, if your BG is predicted to be below the target glucose range you've specified it will not recommend that you bolus. If you want to learn how to customize code, you could change this setting by following the instructions in the Guide listed to the right of this FAQs.

### Does Loop pull or use settings (basal profile, ISF, insulin-to-carb ratios) from the pump?

Loop does not pull your pump's basal profile, ISF, or insulin to carb ratios from the pump.  Therefore, users should make sure pump settings match the settings entered in Loop.

### What is Amplitude? How can I find out more?

It is a mobile analytics solution ([amplitude.com](http://amplitude.com)) that some users have used to track things like how often the loop completes successfully, how often reservoir and battery changes occur, how often the app is launched, and more. This is not required unless you'd like to keep track of that type of data.

### Do I need to pay for an account with the Apple Developer program to build and run Loop? 
No.  You can install apps you build on your own device without a paid account. However, if you do not have a paid Apple Developer account ([$99/year](https://developer.apple.com/support/compare-memberships/)) the provisioning on your app will only last for 7 days, and you will have to rebuild and reinstall it weekly. 

### How often do I need to have an Apple computer to run Loop?

An Apple computer is only needed during the initial build of the Loop app onto your iPhone.  After that, Loop can run without the need of the Apple computer.  HOWEVER if you wish to update your Loop app when new features are added, you will need access to the computer again to rebuild (i.e., update) the Loop app.  We highly recommend you have some form of regular access, at a minimum, to a compatible Apple computer in case a safety-related update is released for Loop.

### My Loop is not working properly.

Check the wiki page to the right for "Loop Fails to Turn Green" to find troubleshooting steps.  Additionally, in the "Nightscout with Loop" wiki page, there are troubleshooting tips to help restart Loop if it fails.

### Does Loop work in mmoL as well as mg/dl?

Loop uses your preferred unit as set up in Apple Health. Open the Health app on your iOS device. Find Blood Glucose, then unit. You can switch this to your preference (regardless of the format used by the device that is sending BG to your phone). Once that is done make sure to have your Loop Target Range set to your targets in mmoL. If you were previously using mg/dl, go into Target Range under your Settings (in Loop) and delete them. Go out and then back in again and it will allow you to add your ranges as mmoL.

### What is the yellow exclamation point that sometimes appears next to my BG value in Loop?

If you see this it means that you Dexcom is indicating that it needs attention. This could mean one of a few things including a request to calibrate. You can click on the BG value in Loop and it will open the Dexcom app. Once there you will be able to see what the alert is for specifically.

# Extra Loop UI Features

### If you click on the charts you can drill down to more detail. 

Examples: Tap on BG opens more details around predicted glucose and the retrospective correction. Tap on Active Carb graph to view and edit past carb entries. Tap on insulin delivery or active insulin to view entries received from your pump today.

### Carb entries can be edited. 

Decided to eat at a different time than you thought when you pre-entered your carbs (as a pre-bolus)? You can change the time, amount and even absorption time after the fact.

### Bolus Failure Notification Retry

If you receive a Bolus failure as an iOS push notification you can swipe the notification to retry your bolus right from the notification screen.

### Recommended Basal Enact 
You can press on a recommended basal to enact it immediately. Helpful if you are open looping.

### Have more than one RileyLink? 

You can go in and edit the name of your RL by clicking on the name. Be sure to wait ~5 seconds after setting and saving for it to take effect.

### Enter Carbs and Bolus on Apple Watch

A force touch on the BG screen on your Apple Watch will allow you to enter a bolus or carbs from your wrist.

### Carb Entry from other Apps

Carbs are read/write from Carbs in HealthKit. You can use a different app such as myfitnesspal to enter your meals and carbs. They will carry over into Loop automagically. Note, if using a 3rd party to write carbs you will not be able to edit them from within Loop to make subsequent edits.

#Safety Tips for Using Loop

### Empty Reservoir

Loop will always attempt to calculate Insulin Effect and IOB (insulin-on-board) from the pump's reservoir units remaining. If the reservoir data is sparse, or if the reservoir reaches 0, it will fall back to using the pump's event history. It is still recommended that you change your insulin cartridges on or before reaching 0 units.

### Bolusing and Priming

Primes are differentiated from boluses by the speed of reservoir drop (>6.5 U/hour). For additional safety, pump event history is used for Insulin Effect and IOB calculation for a period of time (the Insulin Action Duration) after a rewind. If after that time any primes are visualized as boluses, reservoir entries (pre-prime) can be deleted by tapping Edit or swiping left in the Insulin History table.