Open App Ecosystem
==================

Robert
======
CommonsPub development has haulted
travis.yml to run the cucumber tests (yarn run ci, which call yarn run test, which runs cucumber
wants to merge `actorId` with `ID`
urls which are unique, identifiable, unbreakable https://github.com/Human-Connection/Nitro-Web/issues/193#issuecomment-467219881
could modify activitypub/users/renate-oberdorfer/outbox 
should we save as `activityUri`?
Maintain as `activityId` since that is common verbiage across activitypub 
could merge in the changes from `Mastercuber/Nitro-Backend` `activity-editor` branch to `master`
Armin’s code is a perfect example of cucumber testing without a browser


Armin
=====
Fediverse https://github.com/Mastercuber/Nitro-Backend
issue with async tests(works manually)
backend changes
- needed to add `activityId` for Posts
-  needed to add `actorId` to Users
wants to save the entire url as `actorId` for now
could generate it, but it might be more complicated so saving the full url would be better
can create unit test in jest for `createSignature` function 
activity

Matt
====
just listening in, taking notes, really impressed by Armin’s great code!!

Joseph
=======
understanding more about activitypub and what it’s all about
talking about use cases for cucumber
looking at the cucumber tests