A couple notes about priming and changing reservoirs while using Loop.

Loop uses event history and reservoir levels to determine how much insulin has actually been delivered through the pump, and correspondingly the Insulin On Board (IOB).  **If you manually prime your tubing WITHOUT changing reservoirs**, Loop will detect that prime as an insulin delivery and count it as IOB.  Therefore, here are some suggestions for priming, set changes, and reservoir changes with Loop in mind.

#Site Changes
*If you change sets and NOT reservoir, you can reuse your tubing to prevent having errant IOB reported in Loop.  Simply insert the new infusion set, undo the new infusion set's tubing and set it aside.  Detach your existing tubing from the old site, and attach to the new infusion set.  Perform a fixed prime to fill the new cannula and then make sure your pump screen is cleared back to normal after the prime. 

*If you change sets AND reservoir, don't worry so long as you are putting in a reservoir that has more insulin than the old one.  When Loop sees a rewind and an increase in reservoir volume, it will not count the tubing manual prime in IOB.

*If you change tubing but NOT reservoirs (as in your tubing got sliced open by your cat or caught in a sharp spot), you will need to go into Loop's reservoir history and delete 30 minutes of continuous reservoir history including the prime event.  By deleting 30 minutes of reservoir history, Loop will "reset" the IOB calculations and the manual prime will be removed from the IOB in Loop. Be careful not to delete a meal bolus within the 30 minutes of data.  (reference if you want to look the code up, LoopKit/InsulinMath.swift Line187)  If you cannot get the prime to clear from the IOB, operate in Open Loop mode until the insulin action duration time has passed.

#Prime Menu
When you finish priming on a Medtronic pump, please make sure to complete the priming menu.  In other words, finish all the prompts so that you get back to the (nearly blank) normal Medtronic pump screen.  If you don't finish the priming menu, the pump will not begin basal insulin delivery, nor does it alarm.  It is equivalent to the pump being suspended...but you won't be able to see any indication of that in Nightscout as a remotely monitoring parent.  Loop will not detect the prime screen issue and will keep sending temp basal messages...but the pump won't enact them.  On Loop, you could notice it by the active IOB continually going down and then eventually negative IOB, as the basal is not delivered and the reservoir level remains constant.  However, the temp basal graph will still show the bars from the temp basal commands loop has been sending.

So, remember to finish those prime menu screens through to the end.