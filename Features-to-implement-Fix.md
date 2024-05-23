* Update release workflow to support patch versions
* Update release workflow so if there are patch versions then they are set to `0` when incrementing minor versions
* Make installation with `go install` work (will need to set the package to `v2` I think as well)
* **FIX GO IMPORTS SO THAT IT USES THE `MAJOR.MINOR.PATCH` VERSION IN GO.MOD**