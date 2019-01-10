Human Connection
================

Armin
-----
* Activity Pub https://activitypub.rocks/ W3C standard jan 23, 2018
  - protocol for decentralized social networking
  - involves inboxes and outboxes
  - social API for content publishing
  - federated server implementation 
  - trying to solve the problem of silos of information in different social networks
  - activity pub implemented by mastadon https://github.com/tootsuite/mastodon
    - different networks and different instances of the same network 

* visualization of different federated social networks
  - https://kumu.io/wakest/fediverse#known-network

* activity pub implementation
  - explored express server and wants to implement
  - now possible to create account on mastadon
    - not yet tried to send post to mastadon, but it should work 
      - don't want to trash the production data (as no delete)
      - would like to add delete functionality

* coding on Bachelor thesis and considering open source
  -  [discussion] why open source is good and we shouldn't be embarressed
  - trying to find a common definition - authenticity
  - diaspora enforces signatures - activity from outside thus can't be shown
  - look at http signatures - measure and look at that topic in activity pub standard
    - lacking a definition of authenticity in the standard 

https://github.com/dariusk/express-activitypub <-- example of?

Matt
----
* tuesday and thursday morning pairing slots
  - has been good - lots of people joining (mike, faith, joseph, wolfgang)
* working on multi-stage dockerfile
  - the nitro web and backend are both dockerized (allows apps to run in virtual machine)
  - first time Matt has seen docker images being built inside Travis CI (cloud Continuous Integration) - files deployed to dockerfile - there is a kubernetes deployment (worked locally minicube, but not in production?)
  - dockerfiles currently being used in production
  - greg got kubernetes set up for digital ocean
  - [robert] wants kubernetes in production deployment pipeline --> need to talk to Greg
  - working on Greg's ticket
    - multi-stage build reduces the size of the image
    - can target just the essentials needed for production
    - was working for backend - now focusing on frontend
    - pairing with AV member koustubh - matt has it now passing the build
      - some open ended questions
         - in travis it's using node production env
    - pleased on getting image size down to a third
    - waiting for code review and looking for something else to work on  

https://github.com/Human-Connection/Nitro-Web/pull/115

Wolfgang
--------
* just listening in

Joseph
------
* solution for neo4j setup (secret) - wants to take credit for Wolfgang's work
* wanted to ask more about ActivityPub and CommonsPub (<-- Moodle working on this)
  - https://gitlab.com/CommonsPub/Server/
  - CommonsPub allows simple connect up to activityPub
  - built with Elixir - Mayur is 

Mikael
------
* just listening in

Federico
--------
* Wolfgang doing incredible work with the documentation
* lots of pairing with Matt, Joseph, Wolfgang getting started etc.
* Wolfgang putting in PRs for docs - well done
* daily code kickoffs at 1:30am UTC streaming to twitch
  - everyone welcome - very open

Sam
---
* meeting organisation
* action items review
* wiki
* code of conduct
  - user community <-- maybe take this new CoC and put that into the dev community
  - developer community  'convenant' was prior to user community one
* contributions.md
* access to zoom

Okoth
-----
* just listening in

Robert
------
* testing the backend the last two items
  - have a basic problem regarding the authorisation (compared to authentication - who are you) - authorisation - are you allowed to do something, e.g. only you are allowed to see your own email address
  - currently authorisation test is not working
  - https://github.com/Human-Connection/Nitro-Backend/pull/109
* nodejs backend testing is in an early testing - if interested - then join Robert for pairing 
* when can folks pair with Robert
  - 10am UTC until 5pm UTC every working day
* had open app ecosystem meeting - 1pm UTC thursdays (currently biweekly)
  - video at https://www.youtube.com/watch?v=PcXTGvkbyR0
  - using rocket chat for cross social chat network https://chat.communecter.org/channel/oae

=====================================

there was a sprint kick off on monday

what can folks work on?

good first issue
 - mobile friendlyhttps://app.zenhub.com/workspaces/human-connection-nitro-5c0154ecc699f60fc92cf11f/issues/human-connection/nitro-web/122
 - could work with Daksh on his PR
 - could work with Robert on authorisation

can't save the burn down chart as it is at the end of the sprint - once the unfinished items are moved over the chart changes --> ask zenhub on this

 - [robert] integration tests for backend are a real pain 
 - [robert] greg needs help on cypress to make his tests more automatic (and be stubbed out) - needs some way to reset the database
   - (wolfgang, joseph, matt) planning to look at SO post to see about different databases

Action Items
-----------
* (matt/robert/sam) get matt connected to zoom
* (all) anything that can be shared/published should be sent to the marketing team
  - e.g. snippets of videos, blogs etc.
* (all) ensure that we have ongoing report of what is coded on
* (sam) sync of the codes of conduct https://alpha.human-connection.org/pages/code-of-conduct 
  - do a diff







