When building if you get the following error

```
No matching provisioning profiles found: 
None of the valid provisioning profiles allowed the specified entitlement: 
com.apple.developer.healthkit.
```

The Fix:

1. Select the Project root from the Project Navigator
1. Select the app target from the Targets list
1. Select the Capabilities tab
1. Scroll to HealthKit and flip the switch off, then on again.