pre conditions

* all tickets in develop branch
* develop branch is tested

release process

* create pull request develop -> master
* merge pull request develop -> master
* create release
* publish release
* deploy release to prod instance - `mvn appengine:update -P prod`
* switch traffic to new version
* delete uneeded old versions


post release process 

* create new version milestone
* bump version in pom file `<app.version></app.version>` in develop branch
* bump version in pom file `<version></version>` in develop branch
* update dependencies in develop branch to newest
* review tickets
