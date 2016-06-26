# Overview

[Carthage](https://github.com/carthage/carthage) is used to manage framework dependencies. The framework versions specified in `Cartfile.resolved` are [checked in to the repository](https://github.com/loudnate/Loop/tree/master/Carthage/Build/iOS), and most users won't have a need to rebuild or update them.

# Building dependencies

If you haven't installed Carthage on your Mac before, [follow the installation instructions](https://github.com/carthage/carthage#installing-carthage).

Per [Nate](https://github.com/loudnate), you need to have the Carthage package installed, but do not need to run `carthage update`.

If the included frameworks are incompatible with your environment (e.g. you've just installed a new version of Xcode or Swift), run `carthage bootstrap` to rebuild the dependencies locally.

If you change the `Cartfile` to add a new dependency or update an existing one, run `carthage update` fetch the source and build the dependencies.