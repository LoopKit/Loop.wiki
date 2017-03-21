While these issues are discussed in the Loop's Guide and elsewhere, there are some safe practices that are worth highlighting as part of your Loop use.

## Bolus Failures
On occasion, you will receive notification that a bolus may have failed. In some of these cases, the bolus actually will begin delivery. Therefore, you should always check the pump screen to verify the bolus status before attempting to redeliver a failed bolus.

## Priming and Active IOB
Loop will count prime events as delivered insulin (and therefore active IOB) when priming happens without an associated refill/change of a reservoir.  Loop measures insulin deliveries based on reservoir volume drops read from the pump on a regular interval.  Only if Loop determines the reservoir readings are "not continuous" will it use Event History to determine insulin deliveries.  "Not continuous" is defined as 30 minutes or more between reservoir readings.  So, if you prime without a reservoir change, you will need to delete 30 minutes of reservoir history which include the prime event.  Please see the wiki page [Priming and Site Changes](https://github.com/LoopKit/Loop/wiki/Priming-and-Site-Changes) for more information.

## Prime Menu
When you change sites and/or reservoirs, you MUST remember to finish the prime menu on the medtronic pump.  Meaning, finish all the prompts and end up back at the relatively blank main screen on the pump.  If you do not, Medtronic pumps will not resume basal insulin deliveries nor will the pump or Loop alarm to the situation.  Loop will continue to send temp basal commands, but the medtronic pump will not implement them.  This can result in basal deliveries being suspended without any obvious indications.  Please see the wiki page [Priming and Site Changes](https://github.com/LoopKit/Loop/wiki/Priming-and-Site-Changes) for more information.

## 3rd Party Carb apps
Loop uses the iPhone's Health app to store carbohydrate data for its calculations.  Other 3rd party apps, such as MyFitness Pal, can also write carbs to the Health App.  In order to avoid potential confusion or double entry of carbs, it is recommended to turn off Loop's ability to read other apps' carbohydrate data from HealthKit. You are asked if you want to enable this when loop is first installed.  After installation, you can also go to the Settings App -> Privacy -> Health -> Loop and turn off Read Data for Carbohydrates.

## BG Momentum
Part of Loop's predictions for future BG changes include a component called BG momentum.  Loop looks at the previous three BG readings and calculates a best-fit-straight-line for those three points.  In other words, it tries to draw a future trend line using the last three BG data points.  Loop extends that line 30 minutes into the future and gives a fair amount of weight to that component of the BG prediction.  In instances of rapidly changing BGs, BG momentum may overestimate the rise/fall of BG.  Therefore, please be cautious giving corrective boluses using Loop recommendations during times of rapid change.  

BG momentum can also be a consideration when you calibrate a sensor that may have been significantly out-of-calibration.  For example if your sensor was reading 100 mg/dl but you enter a calibration of 160 mg/dl, Loop may incorrectly read this as a +60 rise in BG instead of a simple datum shift.  If you enter a calibration point that will result in a significant jump of BG, best practice would be to put the Loop into "open loop" for about 15 minutes until the BG momentum has equilibrated with the calibration point.   

## Pump Basal Settings
In the OpenAPS system, every basal is set...even those that are regularly scheduled basal.  However, Loop is different.  When Loop calculates that no temp basal needs to be set, it cancels any running temp basal and the pump will default to the basal pattern programmed IN THE PUMP.  It does not default to the basal rate you have programmed in the Loop app.  Therefore, please remember to update your pump settings to match Loop app.  Not only will you have better Loop results, but it will be safer in the event Loop fails that your pump defaults to the settings you have been using.

## Carb entries
If you enter a carb entry, press save, and then decide during the bolus screen that you'd like to change something about the carbs...you must go back and EDIT the original carb entry.  Do not simply press "cancel" on the bolus screen and start with a new carb entry.  Once you press "save" on a carb entry, it is saved and will be a part of Loop calculations for temp basals and boluses unless you edit/delete it.

## Endocrinology Appointments
While not a "safety" issue exactly, your endocrinologist may be concerned about the lack of data s/he is able to download from your Looping pump.  Typically, Loop pumps only hold about 3 days worth of data.  Your doctor may not feel like they have enough information to feel comfortable with the system.  Therefore, you may want to print out Nightscout reports to bring with you to endocrinology appointments so that your doctor's concerns about data and safety are addressed.

## mmol units
If you use mmol units, double check that you have used decimal points for your BG targets.  Don't enter 55 when you really wanted 5.5 mmol

## Lipo batteries
RileyLink uses lipo batteries.  Keep the battery protected from puncture or damage.