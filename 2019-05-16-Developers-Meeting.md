Human Connection
================

Matt
----
* user profile image upload 
  - now able to set the avatar as a background
  - still need a set-computed to set the background image
  - not completely happy with solution so far - css feels a bit hacky
  - don't want to spend too much time on CSS when there is ambiguity on the vuedropzone library
  - ulf says focus on the front end
  - planning to get it to send something to the back end
  - however long term need some decisions about where to store the images
* 6:45am too early for Matt to attend for the audio standup

Ulf
---
* upload image stuff needs clarification
  - needs to be a system in place and this is quite large 
  - maybe can't solve this week, will take some time - involves a lot of good decision to ensure maintainability etc.
  - maybe mock for the time being?
  - matt wonders how this got to the point of being assigned without having needed features
  - ulf says that he did not anticipate that this part of the system was not currently implemented
    --> finishing just the front end is fine for the time being
* problem in front of mountain of issues/tasks/things-to-do
  - have decided to focus on things I can get done

Mike
----
* refactoring task pointed out by matt
  - some image is not loading
  - matt suggests that it is very similar in the PR that Robert already merged
    - https://github.com/Human-Connection/Human-Connection/pull/594
  - instead of using the image component we can use the static image
* not yet able to set a time to meet with wolfgang
  - wolfgang has an interesting PR in with unit tests

Sam
---
* agile meetings document
* plan for AV/HC collaboration for next month

plan
- code-review document

=======================================

### Code Review

* Github setting in place - at least one review is required to merge 
  - in principle anyone (who is not the PR owner) can review
  - core developers (Robert, Ulf, Greg, Wolfgang?)
  - once there is a review, and presuming no requested changes, PR opener can merge

* CI/tests
  - the CI needs to pass 
    - linting  <-- autofix?
    - tests (unit, feature) (backend, frontend)
    - codecoverage


Matt/Mike prefers a 3rd party to do the actual merge
--> maybe require two reviews?
--> some core developers keen to get things merged, others not so much
--> personally not in a big rush to get things merged
--> maybe we can refactor later, but how often do we go back and actually change those things?  - then again we don't want to go too slowly
--> be careful about giving reviews based on styles (promises vs async/await)
  - in other projects maybe when we have consistent styles should stick to them

Ulf
--> reviews should be focused on checking on CI/Test is passing and then only major issues 
- should minimize the code reviews and have more rolling development
- Robert thinks differently - prefers extensive reviews
- danger is in expanding scope of the PRs
- code styles should be enforced in linting systems

Ulf/Matt: Robert reviews can be helpful
- easier to get automated feedback about coverage, tests and styles




