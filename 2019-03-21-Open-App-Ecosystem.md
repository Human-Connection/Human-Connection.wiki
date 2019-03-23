Human Connection Open App System

## Robert
* not atomic tests, some tests expects seeds
* Martin will write article on ActivityPub compliance
* Robert: not able to do a code review effectively(?) FOSSA? Lines of code large!! 100s of files changed
* Robert:build server timing out(http signatures for signing posts) when creating a user, create public rsa, disabled for seeders
* not deployed yet, Robert will handle
* back end proxies all requests to `human-connection/api`… webfinger needs to be `./`, ie human-connection.org/.well-known… does it interfere with ACME
* front end doesn’t know how to handle requests form `webfinger`
* put everything dealing with ActivitPub in the activityPubMiddleware.js

## Armin
* webfinger general directory
* create issue to proxy from front end to back end `./well-known`
* webfinger not part of ActivityPub, but can be used together