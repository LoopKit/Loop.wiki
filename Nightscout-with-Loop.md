If you are new to Loop, chances are good that you will need to update your Nightscout page in order to have it properly integrate with Loop.  You will need to be running the "dev" branch of cgm-remote-monitor.  To check whether your Nightscout site is running the proper branch and version, go to your Nightscout site and pull open the site settings by clicking on the three horizontal lines at the top right of the screen.  Scroll down and see if you are running 0.9.1-dev-20161023 or newer (notice the branch is date stamped 0.9.1-dev-YYYMMDD).  

![](https://github.com/Kdisimone/Loop/blob/master/dev_branch.jpg)

If you aren't, you will need to follow these directions to update your site.

Copy, paste, and goto the following link [replace "yourgithubname" with your actual GitHub user name]
`https://github.com/yourgithubname/cgm-remote-monitor/compare/dev...nightscout:dev`


![](https://github.com/Kdisimone/Loop/blob/master/compare.jpg)

Then click the big green "create pull request" button.  Another screen will appear to create the pull request, and then you can "Merge" the update.

You will also need to add some settings to your Nightscout application specific to Loop.  Go into your Azure (or Heroku) portal and edit/add the highlighted yellow lines (these can appear in either the App Settings or Connection Strings...either will work).  You may also wish to add `IOB COB BASAL` to your ENABLE line.  They are not required to have Loop integration, but they are useful pills.

![](https://github.com/Kdisimone/Loop/blob/master/appsettings.jpg)

You do not need to erase prior entries you may have had in those lines (such as IOB or COB on the ENABLE line, or AR2 on the SHOW_FORECAST line).  Don't forget to SAVE the changes.

Once you finish, confirm that your site is running the new dev branch update by going back to your NS site setting and checking the version number, like you did in the first step.  IF that is not displaying 0.9.1-dev-20161023 (or newer), you will need to go into your deployment options and disconnect your deployment.  Choose the dev branch to deploy from and redeploy.

![](https://github.com/Kdisimone/Loop/blob/master/deploy.jpg)

Note:  The IOB, COB, and Basal pills will pull data from your Loop (they may have a slight delay, so the numbers may not exactly match across all devices/pills).  You will want to enter in your regularly scheduled basal program into the NS profile editor so that you can better visualize the increase/decreased temp basal settings Loop is setting.  You can turn on/off pills and such from the NS settings screen on the website.

![](https://github.com/Kdisimone/Loop/blob/master/loop.jpg)