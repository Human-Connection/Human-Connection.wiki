Human Connection
================

Action Items

* (???) documentation for test setup
* (???) automation for test setup
* (???) changing time of meetings to help matt

Robert
------
* working on the moderation feature [PR](https://github.com/Human-Connection/Nitro-Backend/pull/207)
  - more tests than production code
* fedeverse
  - commonspub no longer being maintained
  - we will be able to merge Armins' work which will give us a REST API proxy endpoint for the graphql
  - [notes from meeting](https://github.com/Human-Connection/Human-Connection/wiki/2019-03-07-Open-App-Ecosystem)
* finding neo4j graphical framwork is very hard
  - missing activerecords power and flexibility

block
- want to get object rather than string from neo4j

plans
- get the moderation feature finished
- then move on to the frontend UI maybe?


Joseph
------
* working on the ticket 212 (change password)
  - backend tests

plan
- front end forms for change password

Robert: offers help to write custom mutations in the backend
- suggests writing a test that the password change should always involve more than one step, i.e. at least one mutation
- framework is generating graphql needed for the change password 

Matt
----
* went to OAE meeting
  - [notes from meeting](https://github.com/Human-Connection/Human-Connection/wiki/2019-03-07-Open-App-Ecosystem)
* went to developers meeting

blocks
- PRs getting rather aged --> should merge in sooner\
  - stack not split is not a function
  - traced this problem back to the styleguide

Robert asks: is this blocking writing component tests? 
Matt says: no
Robert: not keen on style guide - seems to be blocking the styleguide
  - vuetestutils are usually working as expected
  - not clear why we need a CSS framework
  - surely there is a CSS framework that would be meet most of our needs and not block us in other areas
  - only greg can maintain the styleguide and kirk/jirg? who is the author of the styleguide and friend of greg
  - do we need to scrap the styleguide?
Matt: unclear about which component tests are needed - getting blocked on merging things in is not ideal
Robert: write component tests to check the behaviour of things
  - one component has multiple sub-components
Wolfgang: greg should pair with everyone who is blocked by the styleguide
Robert: writing a CSS framework is hard
  - I'd like more people to write component tests
  - cypress tests are fine, but they are very slow
  - if components are hard to test that's an indication of over dependency between items and that is hard
Wolfgang: perhaps that's a discussion for the next developer meeting
  - I'm keen on asking open questions in pair programming sessions

plans
- pairing with wolfgang
- reaching out to other community members to get them involved in pairing 
- creating events for the AV Human Connection sprint next week


Sam
---
* got system all running locally
  - need to know the logins associated with the seeds
* Sprint on Human Connection
  - onboard as many other new folks
* meeting styles
  - retrospectives
* meeting timings (added to the wiki)
  - https://github.com/Human-Connection/Human-Connection/wiki/Meeting-Overview
* AgileVentures objectives
  - measurements and metrics

block
- clarity on meeting times and formats

plans
- nail down meeting times
- sprint
- continue the conversation about meeting structure and agile process

Wolfgang
--------
* worked on lots of back end testing
  - e.g. rewarding badges to users (spent several hours)
  - understanding much more now - spent time pairing with Greg
    - tried to write a mutation to reward badges to users
    - not easy to understand how the mutation connects with the js
* greg had some solutions for the full text search

block (just learning really)
- how does mutation connects with the js

Robert: return awarded array of badges and give it a relation annotation, this will generate resolvers for you including `add_badge_to_user` and `remove_badge_from_user`
Wolfgang: have done all this, but want to add extra information such as who awarded the badge, reason etc.  martin needs information for administration
Robert: you could change the schema documentation 
Wolfgang: we are on the way, but maybe not easy (involving cypher)
Robert: I saw in the documentation and it didn't look that hard, I will share the link


plan
- pairing with matt later
- go on holidays

======================================

Robert tells Joseph that for change password must require the user know their old password

Matt wondering about more specifics for the search component
- maybe a list of features?

Robert replies he cannot say what should be tested, since he hasn't spend time on it.  However note that component test is not just for testing, it's to check that the component doesn't have too many dependencies.  Greg says for driving you need to check that you can drive, but I counter with the point that sometimes it's important to pull out the tire and check it separately.  It's all about ensuring the code is properly modular.

Wolfgang - use cypress to test the UI as the user would use the system
Matt - could we be adding coveralls to help Matt check he's tested everything
Robert - prefers not to use those tools - prefers intuition, so happy for it to be used

SOGO groupware has a calendar - set up by Victor
 --> hc email allows access to this


Action items
------------
* (Robert) share info on docs for wolfgang issue
  - https://grandstack.io/docs/neo4j-graphql-js.html#relationships-with-properties
* (Matt) make schedule for HC sprint so that others can see the schedule
* (Sam) get to the bottom of meeting times and formats
  - put in a proposal for meeting structure changes
* (Matt) arrange pairing with greg 
* (Matt) adding coveralls 






