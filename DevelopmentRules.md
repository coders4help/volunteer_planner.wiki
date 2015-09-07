# List of development rules and guidelines

* Branch `master` is owned by release managers
  * i.e. pull requests on `master` will be declined
* development takes place on branch `develop`
* release managers decide what's merged from (our) `develop` to `master`
* keep volatile or environment specific data or values out of repository
* don't commit generated, cache or runtime created files
* use `.gitignore` to prevent others from accidentally committing runtime files
* PEP8 is __mandatory__