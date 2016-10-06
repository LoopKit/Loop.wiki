# Making it Your Own

You might open this app a lot. Make it the most personal app on your iPhone by changing the name and icon.

## Changing the Icon
1. Select the application asset library from the Project Navigator
2. Select the image set named AppIcon
3. Replace each image size with your own icon

To make it easy to generate the correct sizes of icons you can use a site like [appicon.build](http://www.appicon.build) and just drag and drop your source image. It will email you a zip file and you can just replace the entire **AppIcon.appiconset** folder under Assets.xcassets

[![Changing the app icon](https://github.com/loudnate/Loop/blob/master/Documentation/Changing%20the%20app%20icon.png?raw=true)](https://github.com/loudnate/Loop/blob/master/Documentation/Changing%20the%20app%20icon.png)

Below are some example icons from other Loop users:

[![Icon by Chris Hannemann](https://github.com/loudnate/Loop/blob/master/Documentation/User Icons/LoopingPump.png?raw=true)](https://github.com/loudnate/Loop/blob/master/Documentation/User Icons/LoopingPump.png)[![Icon by Jeremy M Lucas](https://github.com/jlucasvt/Loop/blob/master/Documentation/User%20Icons/LoopBlueDrip.png?raw=true)](https://github.com/jlucasvt/Loop/blob/master/Documentation/User%20Icons/LoopBlueDrip.png)


## Changing the app name
1. Open `Loop.xconfig`
2. Find `MAIN_APP_BUNDLE_IDENTIFIER`
3. Change the `Value` from "com.loudnate" to your custom app name. Such as com.yourname

