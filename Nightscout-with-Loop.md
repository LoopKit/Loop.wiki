Work in Progress Page

If you are new to Loop, chances are good that you will need to update your Nightscout page in order to have it properly integrate with Loop.  You will need to be running the "dev" branch of cgm-remote-monitor.  To check whether your Nightscout site is running the proper branch and version, go to your Nightscout site and pull open the site settings by clicking on the three horizontal lines at the top right of the screen.  Scroll down and see if you are running 0.9.1-dev-20161023.  

![](https://github.com/Kdisimone/Loop/blob/master/dev_branch.jpg)

If you aren't, you will need to follow these directions to update your site.

Go to the following link [replace "yourgithubname" with your actual GitHub user name]
https://github.com/yourgithubname/cgm-remote-monitor/compare/dev...nightscout:dev

![](https://github.com/Kdisimone/Loop/blob/master/compare.jpg)

Then click the big green "create pull request" button.  Another screen will appear to create the pull request, and then you can "Merge" the update.

You will also need to add some settings to your Nightscout application specific to Loop.  Go into your Azure or Heroku portals and adjust the highlighted yellow lines.

![](https://github.com/Kdisimone/Loop/blob/master/appsettings.jpg)




