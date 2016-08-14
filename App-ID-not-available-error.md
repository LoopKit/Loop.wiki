If you receive the error message
```
An App ID with Identifier 'com.loudnate.Loop.watchkitapp.watchkitextension' is not available. Please enter a different string.
```
when attempting to run the app on your device, it may be due to `MAIN_APP_BUNDLE_IDENTIFIER` needing to be updated in a couple more locations. You can do this manually by opening `Loop.xcodeproj/project.pbxproj` and updating appropriately. Alternatively, you can use `sed`, e.g.:
```
sed -i '' -e '/MAIN_APP_BUNDLE_IDENTIFIER/s/com\.loudnate/com\.dugbg/' Loop.xcodeproj/project.pbxproj
```
replacing `com\.dugbg` with the regex-escaped version of your reverse-domain name. Commit and push the result to your fork.