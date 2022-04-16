# List of development rules and guidelines

* Branch `master` is owned by release managers
  * i.e. pull requests on `master` will be declined
* development takes place on branch `develop`
  * [[git-flow|https://de.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow]]-alike we'll keep a running and working code-base on `master`
  * exchanging not-yet-finished features shall be done on feature branches, if we haven't created one that's needed, please file an issue / send a message / use smoke signal or bush telegraphy before applying a pull request ;)
  * Send hotfix pull request for production/critical bugs to `master` and `develop` branches
* release managers decide, when (our) `develop` is ready to define a new `release/...` branch
* keep volatile or environment specific data or values out of repository
* don't commit generated, cache or runtime created files
* use `.gitignore` to prevent yourself and others from accidentally committing runtime files
* black and flake8 are __mandatory__