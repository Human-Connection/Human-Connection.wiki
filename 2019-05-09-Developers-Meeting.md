Human Connection Developer Community meeting
--------------------------------------------

Wolfgang
--------
* finished deleting social media - PR ready for review
  - made additional issues for other things related

block
- looking for things to do - matt suggests https://app.zenhub.com/workspaces/nitro-5c0154ecc699f60fc92cf11f/issues/human-connection/human-connection/399
- docs not working (Robert found a workaround using a pattern in github integration - had same problem as wolfgang, have given ulf, matt and wolfgang the admin permissions to fix this)

plan
- looking for new things to do (and working on docs)
- use lintfix (sam recommends adding lintfix to the package.json)

Sam
---
plan
- reviews and retrospectives difference
- code review document

Robert
------
* busy with devops of the past week and code reviews
* discovered performance issue on the index page
* fixed perf on import

block
- disaster recovery tool behaving unreliably
  - https://github.com/Human-Connection/Human-Connection/pull/573
- perf on index page - there is a dependency that needs updated
  - https://github.com/neo4j-graphql/neo4j-graphql-js/issues/239

Ulf
---
* apologies for last meeting absence/late
* implementing coverage
  - requires PRs to be updated
* PR review discussion with Robert
* assigned a lot of issues to myself (feel free to ask to take over)

block
- coverage of the back end tests are not working properly 
  --> config issue?
  --> temporarily disable backend coverage checks
- Wolfgang's PR has a small coverage decrease and if that test can't be fixed, then maybe disable it?
- console errors on tests - do not fail the tests - will make an issue
- zenhub allows us to assign values of all kinds (should do that to track progress) - ensure things are assigned to sprints


Matt
----
* image component approved - please merge
* delete post approved by Robert (great work from someone in UTC-7)
  - some related issues from copy and pasting on tests - follow up?
* Matt will take lead on merging dependabot PRs
  - wants clarification of best time to do this
* there's a PR to downgrade - need advice on testing the editor
* helped on ulf's PR which is ready to merge 
  - ulf suggests trying to remove the individual test and then if okay, then merge 
  - looking for Roberts input on cypress test 
* thanks to wolfgang for creating issues on the comment form

block?
- want to know status of yarn workspaces - needs rebasing
   - https://github.com/Human-Connection/Human-Connection/pull/461
   - allows us to have some shared dependency management of the different projects within a mono-repo
   - Ulf: lots of re-configuration required?
   - Robert: probably okay, but questions about interaction with travis/docker etc.
   - Ulf: documentation would need to be updated
   - Matt: might be too much work in the middle of the new alpha
- thinking of taking over username to empty string - want to know the deal there

Mike
----
* created a ticket to add configuration for cypress

block?
* image component PR 
 - The images on the login and logout will be affected though
when the path is /api/path the images cant be found

Dom
---
* set up local kubernetes cluster using mini-kube
  - had a problem where the neo4j was in a loop

Robert suggests making a screenshot from the dashboard

Action Items
------------
* (ulf) temporarily disable backend coverage checks
* (matt) close the yarn workspaces PR
* (matt) create an issue with all the information on pros and cons from this meeting





