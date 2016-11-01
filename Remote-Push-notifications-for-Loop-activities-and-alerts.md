While Loop app currently sends notifications locally on iPhone, its desirable for parents and care givers to get those messages remotely on their phone (iPhone, Android, Windows and Windows Phone).

Although NightScout gives access to information such as Loop and Pump status its more practical to get important alerts (Bolus Failure, Low Reservoir or Low Battery) via push notifications remotely on caregiver/parent's phone.

Currently we can achieve this goal by:
 1. Using a paid service such as [Pushover](https://pushover.net)
 2. Using [Azure Notification Hub, Logic Apps and a simple native app [Loop Follow]](https://blogs.msdn.microsoft.com/alimaz/2016/09/22/azure-logic-apps-azure-sql-and-loop-better-together-part-ii/)

![](https://msdnshared.blob.core.windows.net/media/2016/09/20160921_044556000_iOS-169x300.png)

If there is enough interest from community this can turn into an official app [Follow App], including same graphs on Loop along with push notifications for all platforms.

We are working on creating a template so you can easily deploy required Logic Apps and Notification Hub on Azure if you are interested in option 2. For option 1 you can follow this [guide](http://www.nightscout.info/wiki/labs/pushover-in-funnel-cake)