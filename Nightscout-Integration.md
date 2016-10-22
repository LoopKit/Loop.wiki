With [Nightscout](https://github.com/nightscout/cgm-remote-monitor) integration, Loop will upload predictions and actions, temp basals, boluses, reservoir levels, pump battery, and phone battery to Nightscout.

### Nightscout configuration

 * You must be running the [dev branch of Nightscout](https://github.com/nightscout/cgm-remote-monitor/tree/dev)
 * Loop does not upload BG data; you should configure the bridge plugin if you are using share.
 * Configure the following variables:

| Variable              | Action                                   |
| --------------------- | -----------------                        |
| ENABLE                | Add `loop pump`                          |
| SHOW_PLUGINS          | Add `loop pump`                          |
| DEVICESTATUS_ADVANCED | Set to `true`                            |
| SHOW_FORECAST         | Set to `loop ar2`                        |
| PUMP_FIELDS           | Set to `reservoir battery clock status`  |

### Loop Configuration

* Configure the Nightscout service in settings with your Site URL and API Secret
* Set Preferred Data Source in settings to `Event History`

### Nightscout data use

If you are curious how much data looping uses with Nightscout integration, a full month of looping under Azure's free hosting plan is approximately 1.4 GB of the 5 GB included in the monthly plan.  [This included frequent use of the Nightscout iPhone app to remotely follow a t1d teenager.]  So, looping with Nightscout integration should still safely remain under the free data quotas even with frequent use. 