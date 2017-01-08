While Loop app currently sends notifications locally on Loop user's iPhone, parents and caregivers likely want those messages on their phones, too.

Currently we can achieve this via 2 options; Pushover service or using Azure notifications

##Pushover

Pushover is a paid service (but has a free 7-day trial period).  The cost is currently $4.99 flat, one-time fee per platform.  You can use it across all your personal devices (iPhones, iPads, etc) for the one fee per platform .  Android and iPhones and Desktop computers are on separate platforms.  So if your house has both Androids and iPhones that you wanted to receive notifications on, you would have to pay two flat fees.  

You can follow this [guide](http://www.nightscout.info/wiki/labs/pushover-in-funnel-cake) for general Pushover setup with NS.  You will have to make some specific modifications for Loop-related alarms.

1. Signup for a [Pushover Account](http://pushover.net)
2. Verify your account from the email they will send you
3. Download the Pushover App to your iPhone or Android and allow notifications from the app
4. Add "pushover" to your existing ENABLE line on NS connection strings
5. Add any alerts you'd like to your connection strings (Azure) or config vars (Heroku), if you haven't already. (see "Nightscout for Loop" wiki page for guides on adding Loop- and Pump- specific alerts to NS)
6. Add the USER key and API keys from your Pushover account to the lines in your connection strings in order to determine what types of notifications you would like to receive.  Screenshot below has a brief description of the various alerts you enable by having the line populated...you can customize as you wish.  The example shows the PUSHOVER_USER_KEY line as being populated, but for Loop users this means you would get a notification every time a temp basal is set by Loop.  Most Loopers would probably get notification fatigue by that...so if you leave that line blank, you will not get those notifications.

 ![](https://github.com/Kdisimone/Loop/blob/master/pushover.jpg)

![](https://github.com/Kdisimone/Loop/blob/master/warn.jpg)
 
##Azure Notifications

To use this option, you need an app to register with an Azure notification hub and modify your Loop repo to send notifications directly to an Azure endpoint (API APP) as outlined here:
[Using Azure Notification Hub, Logic Apps and a simple native app [Loop Follow]](https://blogs.msdn.microsoft.com/alimaz/2016/09/22/azure-logic-apps-azure-sql-and-loop-better-together-part-ii/)

![](https://msdnshared.blob.core.windows.net/media/2016/09/20160921_044556000_iOS-169x300.png)

If there is enough interest from community this can turn into an official app [Follow App], including same graphs on Loop along with push notifications for all platforms.

We are working on creating a template so you can easily deploy required Logic Apps and Notification Hub on Azure if you are interested in this option.

**Update:**

We are working on configuring push notification capabilities by leveraging a shared instance hosted on NightScout Foundation Azure subscription and a universal app for NightScout being developed by @aditmer:

[https://github.com/aditmer/NightscoutHybridMobile](https://github.com/aditmer/NightscoutHybridMobile)

Both [master and dev branches](https://github.com/amazaheri/Loop) have the changes to send push notifications for:
* successful bolus
* Loop notifications (Bolus failure, Low Battery, etc.)
* Temp basals, current BG and eventual BG