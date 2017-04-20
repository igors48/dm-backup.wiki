pre conditions

* all tickets in develop branch
* develop branch is tested

release process

* create pull request develop -> master
* merge pull request develop -> master
* create release
* publish release
* deploy release to prod instance - `mvn appengine:update -P prod`


post release process 

* bump version in develop branch
* review tickets
* update dependencies in develop branch