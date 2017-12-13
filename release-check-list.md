pre conditions

* all tickets in release branch
* release branch is tested

release process

* create pull request release -> master
* merge pull request release -> master
* create release
* publish release
* deploy release to prod instance - `mvn appengine:update -P prod`
* switch traffic to new version
* delete uneeded old versions


post release process 

* create new version milestone
* bump version in pom file `<version></version>` in develop branch
* update dependencies in develop branch to newest
* review tickets
