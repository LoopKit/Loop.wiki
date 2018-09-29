## Xcode Workspace for Loop

1. Start with a clean clone of the [LoopKit/Loop repository](git@github.com:LoopKit/Loop.git).
1. `carthage update --use-submodules --no-build`
1. You can now go into the `Carthage/Checkouts/*` directories and check out branches you're wanting to work on.
1. Open Xcode, and select File -> New -> Workspace, and create a workspace named "Loop" in the directory you cloned to.
1. Add the Loop project and the .xcodeproj files for the other projects within the Carthage/Checkouts directory.
1. Run `carthage build`
1. Build and run in Xcode!

