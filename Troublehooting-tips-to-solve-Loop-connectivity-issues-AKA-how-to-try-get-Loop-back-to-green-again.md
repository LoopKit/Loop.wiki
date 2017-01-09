# A couple of ways to wake up Loop and get it back to green again

You might be able to get Loop back up again with these instructions if you are having trouble with RileyLink disappearing from Loop app, Loop staying yellow, red or gray, Dexcom sensor losing connection or Loop app not getting BG values from Dexcom app despite Dexcom being connected to sensor correctly. 

Our setup is MM 515, iPhone 6S Plus, Dexcom G5, 5 days old pre-assembled RileyLink and master branch built Loop app. Your DMV, so may your setup, but these instructions are mostly related to the Loop app, Dexcom app and Bluetooth Settings on the iPhone which are all the same across devices. I don’t know how they differ with G4, xDrip or other setups.

I've tried to create repeatable process steps for e.g. people at school to be able repeat and to get Loop running if it fails and taken a first stab of writing these down. Or for not yet experienced loopers who don't know yet how to troubleshoot their once working setup.

General Loop issues 
It is normal to have 5-20 mins blackouts of Loop not being able to complete a loop and the Loop circle on the top left in the HUD to be yellow, red and even gray. Always make sure that PWD, iPhone, RileyLink and pump are close enough before doing any refreshes or restarts or before thinking that something is actually broken. Below are a few common cases with steps to remedy them in most cases where the issue is purely based on lost connections between any of the devices.

So always first make sure devices are in proximity and look for the culprit. is it Dexcom, RileyLink or the Pump that seems to be disconnected? Most of the time Loop picks everything back up by itself, but you try to wake it back up actively by reconnecting the devices 

If nothing seems to help in getting it back up, double check Pump battery level if it is 1/4 or 2/4 bars in the pump that might cause comms to fail. Replace pump battery and restart Loop. If that doesn't help, Dexcom sensor battery might be an issue. If you've done refresh, restart loop, restart phone and then open Loop app and Dexcom app and have a fresh pump battery, then there are two more options, either the RileyLink is out of battery or something is actually broken. If you have a mini-USB cable handy, you can put RileyLink to charge and then restart Loop to see if that was the issue. If that doesn't help, then the person most knowledgeable about the setup needs to look at the whole system to see how to fix it. You can also ask for help from Looped on FB and Gitter.


## Dexcom Reboot:

If you have a yellow exclamation mark in the BG reading at the top of the screen HUD in Loop app but RileyLink is connected in the Loop app and Pump is receiving commands you can try rebooting the Dexcom app:
1) double click home button

2) swipe up Dexcom app

3) press home button

4) press Dexcom app

5) if sensor is connected go back to Loop app, wait 5 mins, if BG doesn't update to Loop, follow Restart Loop procedure

6) if sensor is not connecting, follow Restart Loop procedure

7) if sensor doesn't still work after a while when you've restarted Loop, then restart phone (long press power button and swipe “slide to power off”)

8) start Loop app, start Dexcom app

9) wait 5 mins, if it doesn't help. try Refreshing Loop

## Refreshing Loop (try this before trying restarting Loop)

If loop has been yellow for more than 10-15 mins and you want try to get it online to be able make treatments here's how you can try to refresh it:

Side note if you have a yellow exclamation mark in the BG reading at top of the screen, Dexcom app might be the issue. First do Dexcom reboot, before trying refreshing Loop. 

1) in Loop app click the settings gear icon at bottom right

2) Click RileyLink

3) Scroll down

4) click Send Button Press

5) if success then good you can back out to settings and continue to next step, if not success, redo Send Button Press, if still not successful, go back to  RileyLink menu and click Tune radio, then try Send Button press, if still not successful move to Restarting Loop

6) if you get a successful button press, back out to Loop Settings, open Loop, press done

7) go back to settings and Close loop, press done

8) wait 5 mins

9) if Loop doesn't succeed, try Restarting Loop

## Restarting Loop

If Loop hasn't completed a Loop in a while and the circle is red or gray, here's the best way to try to restart everything:
> The order is important

1) double tap home button, swipe up Loop app and Dexcom app to kill both

2) go to Settings Bluetooth, turn off Bluetooth, count to 3, turn on Bluetooth

4) start Loop app, press home button

5) start Dexcom app, press home button

6) go back to Loop app and wait 5 mins to see if it turns green

7) if not redo from step 1 or try Refreshing the Loop or Dexcom Reboot depending on what is not connected to the Loop app

8) sometimes you may have to do a couple of restarts to get Loop back to green and sometimes Loop doesn’t turn green right away but will pick up later

9) if loop doesn’t turn green after a couple of restarts, you can also try restarting the phone and then restarting Loop and Dexcom and wait to see if that helps

10) while you patiently wait at any step, it is a good time to spend making sure everything physically seems to be in order with the pump, sensor and RileyLink. Pump doesn’t have low battery or errors. Sensor is not loose. RileyLink’s battery is still well connected. Note RIleyLink doesn’t need to have any lights on to still be functional. It will show a solid green once properly connected, but even with no lights it doesn’t mean that your issue is related to the RileyLink

11) Be patient and try to think through the steps while you are doing them to build a knowledge of what you’ve done so that once you do get everything back up and running, you know how to do it the next time and how to advise others to do it as well

Good luck looping!

Please edit the WIKI if something doesn't make any sense and/if something is wrong and could be clarified or changed to make these more beneficial for non-expert loopers out there.