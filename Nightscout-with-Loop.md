If you are new to Loop, chances are good that you will need to update your Nightscout page in order to have it properly integrate with Loop.  You will need to be running the "dev" branch of cgm-remote-monitor.  To check whether your Nightscout site is running the proper branch and version, go to your Nightscout site and pull open the site settings by clicking on the three horizontal lines at the top right of the screen.  Scroll down and see if you are running 0.9.1-dev-20161023.  

![](https://github.com/Kdisimone/Loop/blob/master/dev_branch.jpg)

If you aren't, you will need to follow these directions to update your site.

Copy, paste, and goto the following link [replace "yourgithubname" with your actual GitHub user name]
`https://github.com/yourgithubname/cgm-remote-monitor/compare/dev...nightscout:dev`


![](https://github.com/Kdisimone/Loop/blob/master/compare.jpg)

Then click the big green "create pull request" button.  Another screen will appear to create the pull request, and then you can "Merge" the update.

You will also need to add some settings to your Nightscout application specific to Loop.  Go into your Azure (or Heroku) portal and edit/add the highlighted yellow lines (these can appear in either the App Settings or Connection Strings...either will work).

![](https://github.com/Kdisimone/Loop/blob/master/appsettings.jpg)

You do not need to erase prior entries you may have had in those lines (such as IOB or COB on the ENABLE line, or AR2 on the SHOW_FORECAST line).  Don't forget to SAVE the changes.

Once you finish, confirm that your site is running the new dev branch update by going back to your NS site setting and checking the version number, like you did in the first step.  IF that is not displaying 0.9.1-dev-20161023, you will need to go into your deployment options and disconnect your deployment.  Choose the dev branch to deploy from and redeploy.

![](https://github.com/Kdisimone/Loop/blob/master/deploy.jpg)

A short note about NS site's pills:  The IOB, COB, and BASAL pills (aka little information boxes) are pulling from settings in your NS profile editor.  They are NOT pulling or presenting current information from Loop, therefore many Loop users click those pills off in the NS settings.  Information about current Loop IOB, COB, and temp basal settings will be found by hovering or clicking on the Loop pill itself.  You will probably want to enter in your regularly scheduled basal program into the NS profile editor so that you can better visualize the increase/decreased temp basal settings Loop is setting.

![](https://github.com/Kdisimone/Loop/blob/master/loop-pill.jpg)