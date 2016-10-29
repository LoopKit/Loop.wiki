Some users have asked how they might go about making customizations to the code to make things work better for them. Here are a couple of examples.

## I want to be able to bolus despite being below the bottom of my target range

For safety, Loop does not allow you to bolus when you BG is currently below the bottom of your target range. Some people however have expressed interest in bolusing ahead of a meal even if they are below that range. There is an  where a solution might be in the works, but you can also use this example code modification if you'd like to set different minimum BG where a bolus is allowed.

In this case you would want to locate the code where we are recommending a bolus to see what cases the code may choose not to recommend a bolus. Head over to Loop/Managers/DoseMath.swift and take a look in the function recommendBolusFromPredictedGlucose at line 163. You can see the code is moving forward with a recommendation if your BG is at or above the bottom of your range.

        guard minGlucose.quantity.doubleValue(for: glucoseTargetRange.unit) >= minGlucoseTargets.minValue else {
            return 0
        }

If you were using mg/dl then you could change this to a number you feel comfortable with a bolus being recommended. For example if you wanted to use 75, you could modify the code as follows

        guard minGlucose.quantity.doubleValue(for: glucoseTargetRange.unit) >= 75 else {
            return 0
        }

## I want the graphs to go father back in time

In this case you would want to locate the code where the history is set and modify it to show father back in time or less into the future (or both). Head over to Loop/Loop/View Controllers/StatusTableViewController.swift and take a look at line 142. 

This keeps track of how many hours to display in total and how far into the future to display on your graphs. For total hours it does a calculation (in line 141) based upon your screen size and how granular to display between each segment. For how far forward to display, it currently uses your Insulin Action Duration setting to determine this (and if that number is missing for some reason it defaults to 4 hours). Here are a couple of ways you could modify line 142.

Old 142:

    let historyHours = totalHours - (dataManager.insulinActionDuration ?? TimeInterval(hours: 4)).hours

I want double the amount of total hours shown: 

    let historyHours = (totalHours * 2) - (dataManager.insulinActionDuration ?? TimeInterval(hours: 4)).hours

I only want 1/2 of my Insulin Action Duration to show in the future:

    let historyHours = totalHours - ((dataManager.insulinActionDuration / 2) ?? TimeInterval(hours: 4)).hours

I want 2.5 x the total time and only 2 hours forward within that:

    let historyHours = (totalHours * 2.5) - (TimeInterval(hours: 2)).hours
