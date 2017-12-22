* merge all to develop branch
* update dependencies in develop branch to newest
* create release branch from develop
* test mail generation `MailFormatter.main`
* deploy release branch on test - `mvn appengine:update -P test`
* clean datastore