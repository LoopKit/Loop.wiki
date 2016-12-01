While Loop app currently sends notifications locally on iPhone, its desirable for parents and care givers to get those messages remotely on their phone (iPhone, Android, Windows and Windows Phone).

Although NightScout gives access to information, such as Loop and Pump status, it's more practical to get important alerts (Bolus Failure, Low Reservoir or Low Battery) via push notifications remotely on caregiver/parent's phone.

Currently we can achieve this goal via 2 options; Pushover service or using Azure notifications

##Pushover

Pushover is a paid service (but has a free 7-day trial period).  The cost is currently $4.99 flat, one-time fee per platform.  You can use it across all your personal devices (iPhones, iPads, etc) for the one fee per platform .  Android and iPhones and Desktop computers are on separate platforms.  So if your house has both Androids and iPhones that you wanted to receive notifications on, you would have to pay two flat fees.  

You can follow this [guide](http://www.nightscout.info/wiki/labs/pushover-in-funnel-cake) for general Pushover setup with NS.  You will have to make some specific modifications for Loop-related alarms.

1. Signup for a [Pushover Account](http://pushover.net)
2. Verify your account from the email they will send you
3. Download the Pushover App to your iPhone or Android and allow notifications from the app
4. Add "pushover" to your existing ENABLE line on NS connection strings
5. Add Loop extended settings (see image) 
6. Add the appropriate USER key and API keys from your Pushover account to the lines in your connection strings.  Screenshot is an example for Loop users...you can customize as you wish.

 ![](https://github.com/Kdisimone/Loop/blob/master/grilledcheese.jpg)

 ![](https://github.com/Kdisimone/Loop/blob/master/pushover.jpg)

![](https://github.com/Kdisimone/Loop/blob/master/warn.png)
 
##Azure Notifications

To use this option, your NS site should be hosted on Azure platform.
Using [Azure Notification Hub, Logic Apps and a simple native app [Loop Follow]](https://blogs.msdn.microsoft.com/alimaz/2016/09/22/azure-logic-apps-azure-sql-and-loop-better-together-part-ii/)

![](https://msdnshared.blob.core.windows.net/media/2016/09/20160921_044556000_iOS-169x300.png)

If there is enough interest from community this can turn into an official app [Follow App], including same graphs on Loop along with push notifications for all platforms.

We are working on creating a template so you can easily deploy required Logic Apps and Notification Hub on Azure if you are interested in this option.