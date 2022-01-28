## User Documentation
For building and using Loop, please go to [loopdocs.org](http://loopdocs.org)

## Developer Documentation

If you wish to make additional code changes to Loop beyond what is included in the standard releases, here are some things that might be useful.

* Most users build from [`LoopWorkspace`](https://github.com/LoopKit/LoopWorkspace), which uses [git submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules) to tie together all the repositories that make up Loop. This allows most users to clone and build from a single repository, without having to bother with tools like [`carthage`](https://github.com/Carthage/Carthage) to manage dependencies.
* [`LoopWorkspace`](https://github.com/LoopKit/LoopWorkspace)'s submodule commits are updated periodically, separate from changes to individual repositories. The upshot of this is that having a PR merged into [`LoopKit`](https://github.com/LoopKit/LoopKit)'s `dev` branch does not make it immediately available in [`LoopWorkspace`](https://github.com/LoopKit/LoopWorkspace)'s `dev` branch.
* If developing directly in a non-workspace repository (e.g., [`LoopKit`](https://github.com/LoopKit/LoopKit)), you will need to install [`carthage`](https://github.com/Carthage/Carthage) `0.36.0` and then run `carthage bootstrap`. Instructions are on [LoopDocs](https://loopkit.github.io/loopdocs/build/step7/). On Intel Macs, [this workaround](https://github.com/Carthage/Carthage/blob/master/Documentation/Xcode12Workaround.md) from the Carthage project also currently works.
* Most development should happen in the `dev` branch of each repository, with the `master` branch acting as the release branch for the current version.
* DIY Loop and [Tidepool Loop](https://www.tidepool.org/automated-insulin-dosing) are both being worked on independently, with commits generally being merged in both directions. More often than not changes are first merged from Tidepool into DIY Loop and then back into Tidepool, but not always.

To submit a change, the following best practices are recommended:
* Start from an up-to-date copy of the branch you wish to make changes against, usually `dev`.
* When ready, commit your changes locally, and push to a branch on your fork, e.g.:
  * `git push https://github.com/<user>/LoopKit bugfix/<bug number>`
* The previous command will emit a GitHub URL where you can review your branch's changes against the source branch.
* If further changes are needed, either make more commits and repeat the previous command to push them to your branch, or amend your commit with `git commit --amend` and update your branch with `git push --force`.
* When happy with your change, open a [PR](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests).
* Once reviewed, your Pull Request will be merged by a user with write access.
  