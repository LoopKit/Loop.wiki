# Making it Your Own

You might open this app a lot. Make it the most personal app on your iPhone by changing the name and icon.

## Changing the Icon
1. Select the application asset library from the Project Navigator
2. Select the image set named AppIcon
3. Replace each image size with your own icon

[![Changing the app icon](https://github.com/loudnate/Loop/blob/master/Documentation/Changing%20the%20app%20icon.png?raw=true)](https://github.com/loudnate/Loop/blob/master/Documentation/Changing%20the%20app%20icon.png)

Below are some example icons from other Loop users:

[![Icon by Chris Hannemann](https://github.com/loudnate/Loop/blob/master/Documentation/User Icons/LoopingPump.png?raw=true)](https://github.com/loudnate/Loop/blob/master/Documentation/User Icons/LoopingPump.png)
[![Icon by Nate Racklyeft](https://github.com/loudnate/Loop/blob/naterade/Loop/Assets.xcassets/AppIcon.appiconset/76%402x.png?raw=true)](https://github.com/loudnate/Loop/blob/naterade/Loop/Assets.xcassets/AppIcon.appiconset/76%402x.png)
[![Icon by Jeremy M Lucas](https://github.com/jlucasvt/Loop/blob/master/Documentation/User%20Icons/60@3x.png?raw=true)](https://github.com/jlucasvt/Loop/blob/master/Documentation/User%20Icons/60@3x.png)
[![Icon by Nate Racklyeft](https://github.com/loudnate/Loop/blob/naterade/WatchApp/Assets.xcassets/AppIcon.appiconset/watch-86%402x.png?raw=true)](https://github.com/loudnate/Loop/blob/naterade/WatchApp/Assets.xcassets/AppIcon.appiconset/watch-86%402x.png)
![Icon by Ali Mazaheri](https://github.com/amazaheri/Loop/blob/dev/Loop/Assets.xcassets/AppIcon.appiconset/83.5%402x.png)

### Renaming the Target

[![Changing the target name](https://github.com/loudnate/Loop/blob/master/Documentation/Changing%20the%20target%20name.png?raw=true)](https://github.com/loudnate/Loop/blob/master/Documentation/Changing%20the%20target%20name.png)

In the Targets list, rename "Loop" to anything you like. This has the side-effect of changing the display name of the app as well, though you can choose to decouple those if you like later by reading more about Xcode target configuration.

**Note**: Changing the target name will change your bundle identifier and require new provisioning profiles. This may lead to unexpected build errors. These can be resolved by using the "Fix It" button when prompted, as well as toggling on/off items in the Capabilities screen.