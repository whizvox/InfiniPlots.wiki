Here's a quick rundown of the version schema used for this project:

`major.minor.revision-type` (i.e. `1.2.3-alpha`, `0.1.2-dev`, `1.0.1-stable`)

* `major`: This is the major version number. While this project is in the early stages, this should be a 0. After a point where this project is fully feature-complete and tested, this should be set to 1. If a major code rewrite occurs such that any other plugins relying on this one will break, or previous configurations and/or databases are incompatible, this should be increased by 1.
* `minor`: This is the minor version number. Begins at 0. If a minor breaking change is made or a new major feature is added, this should be increased by 1. If the major version is increased, this resets back to 0.
* `revision`: This is the revision number for the corresponding `major.minor` version. Begins at 0. If any change whatsoever is made, this should be increased by 1. If the minor or major version number is increased, this resets back to 0.
* `type`: One of four possible strings: `dev`, `alpha`, `beta`, or `stable`. This dictates the "stability" of the build.

## Type
* `dev`: Anything marked with this should *never* be used in production. This should only be used in limited development environments. Expect frequent crashes, bugs, and incompleteness. Any builds past this will likely contain breaking changes. These builds will never be distributed as official binaries.
* `alpha`: Marks the introduction of an experimental new feature or feature set, most likely incomplete and unstable. Should only be used in production with extreme caution. From this point on, these will be available as official binaries.
* `beta`: Marks significant development of a new feature set. While not fully tested, at this point, the plugin should be nearing production-level stability.
* `stable`: Should be able to use this with confidence in a production environment. Should strive to use the latest stable build on a real server.

It's possible that beta and stable builds can potentially include critical issues that aren't found until after release. If a critical issue is found, the build will be deleted from the list of downloadable builds, and any plugins running in the wild will notify server admins about this, prompting them to download the updated version.