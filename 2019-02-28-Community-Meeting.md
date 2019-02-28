Human Connection
================

Sam
---
* attended kick off and retrospective
  - retrospective <-- client meeting
* talking to Robert about the high level challenges of the project
  - wants to do more documentation and pairing to help others make progress
  - feeling pressure to deliver features - sometimes works solo
    --> classic "retrospective"?
* connected robert with some experts on apollo

block
- neo4j working locally
- bit confused about discord channels
  - there are different roles, e.g. "developers", "testers", "member", "designers", "translators" and then they have access to different channels --> Lala (akatsuki) set these all up and she is the owner of the discord server
    - would fewer channels be better?
    - Wolfgang said knowing who the mentors were was helpful

plan
* documentation PR needs to be done
* should we get AV mobs on vuejs and similar?


Matt
----
* robert joined the Friday AV retrospective
  - notes from that 3-way pairing session might be a little obscure
  - mike felt that more resources should be available that could be used before jumping into pairing sessions (e.g. vuejs course ?)
* frustrated with lack of progress on HC search stuff unit tests/component tests
  - setting the value of the input field and expecting some other value to change together with that value, but that was when the search was not working
  - greg stepped in to get the search working, but now the ds-select can't be interacted with in the same way for the test
  - got a bit stuck burning time trying to get that to work
* worked on cypress test for the search and got that passing 
  - maybe need to take Robert's refactoring suggestion into account
  - cypress was working and then wasn't and fixing that with help of Robert took quite a lot of time
  ---> need to ensure to run a series of steps before running cypress
  ---> maybe need to document this somewhere better
* not enjoying vuetestutils compared to enzyme in react and the documentation is not great
  - not many working examples in the code base
  - concerned about lack of unit tests
  - feel like progress is slow
* enjoyed pairing with Robert on his thing

plan
- we have a pairing session coming up
  - having trouble double booking self
- thinking about adding test coverage to the repo
 --> Robert suggests first implementing the automated deployment via/on kubernetes
 --> maybe needs access to push images to dockerhub?
- hoping to pair with greg
- be open for more pairing sessions
- could HC get donated courses on relevant topics

Robert
------
* authentication fix
* refactoring the resolvers
* testing
  - since tuesday working on "disabling posts"
  - there was a PR for backend test for not being able to see disabled posts for user, but moderator can see
  - created a cypress test for this
  - checking slug of disabled post gives a 404 error message
    - armin suggested 404 rather than a active page with message or icon

block
- (greg working on) really dirty hack in order to send 404 status code you have to check if there is a slot for that post and if you can't find it, then send 404 and so had to instruct the server to get the post of the backend and it's rendering content, and there is an issue with the styleguide tree that breaks, and the hack is to have a property ready that will be fulfilled after 50ms - so first you see nothing and then you get rendering after 50ms and it works - but hopefully greg will work around it
- not sure of the correct order of the graphql shield permissions order - tricky to get order right, i.e. when does the resolver get called (also discussing with greg) 

plan
- available to help on search feature tests


Wolfgang
--------
* great help from robert last week - started to create reports new on the backend and the tests for the reports, and have just started something similar with getting friends
  - questions about tests for the friends code
  - questions about whether friending is different from following?
  - robert saying maybe "friend" could be a function of people following each other
  - is state the root of all evil?
* very happy to get the cypress tests running
  - very often pairing with matt we end up in dead-ends relating to devops?
  - there is learning, but sometimes feel progress is too slow
* paired with Greg (on Zoom) (discord did not work)
  - integrated the styleguide into the general build of the front end with an npm package
* started on docs about how to use github

plan
- more work on the styleguide npm package for the front end
- spread pairing to more people out in the community

===================================================================
Discussion
----------
* back end tests are okay to setup (Matt and Robert agreeing)
* Cypress tests
  - there are many of these and few unit tests
  - is this a problem?
  - Matt enjoying using enzyme for react
* how to check all is working
  - ensure that seed works
* Matt feels the features are growing quickly, but maybe not as fast enough for Robert

note there is a developer meeting every week thursday 11am German time? - could this be a retrospective? 



Action Items
------------
* (???) documentation for test setup
* (???) automation for test setup
* (???) changing time of meetings to help matt


