Human Connection
================

Matt
----
* pairing session tues and thurs
* Worked with Faith on issues for mobile friendliness
* neo4j issues
  - not sure what to do with jar files? just put them in correct plugin dir

plan
- find other issues to work on

Robert
------
* neo4j issues too
  - update changed directories
  - APOC to be setup correctly—created a plugin folder

plan
- collective code ownership rather than total code ownership
--> means that anyone can start working on anyone elses code
--> trying to avoid blocking because someone else isn't working on something
--> sometimes good to leave in order to create successful education experience
--> everyone should always push their code

Joseph
------
* had been planning to work on mobile friendly - but matt and faith started

blocked
- need to wait for faith to get started

plan
- could create own branch and could finish the ticket
- robert recommends taking faith's branch and then building on top of that
- matt notes that that there is no work pushed up yet

Sam
---
* code of conduct

block
- need to review action items

plan
- contributing


Wolfgang
--------
* not blocked by neo4j
* Joseph, Federico, and Matt together got neo4j desktop seeded with data on the OSX
* Robert merged 2 of my PRs and answered at least one issue
  - one PR was about how to edit documentation

question: Should Neo4j Desktop link have a fixed version?
------ Or should we just link to the Download-Center and show it in a screenshot? Here are downloads for Windows and Linux as well
– Unfortunately I don’t know anything about the alternatives to Neo4j Desktop as there were:
  – hosted Neo4j Sandbox instance (has the same link as the old Neo4j Desktop link?)
  – many cloud options
  – spin up Neo4j in a Docker container
  – Neo4j from the Debian Repository
– Is there anything I should consider now?
  – Should I make 5 alternatives in a tab collection out of this all?
– Should there be instructions to seed and clear the database?
yarn run db:seed
yarn run db:reset
– I would say that makes pretty sense

In documentation: Add advice what to do if macOS has no yarn and/or brew command
– Because this can occur in Nitro-Backend and Nitro-Web may I should add a section „General“ and set a link to it on both locations?

* Robert says user is responsible for choosing the right version for neo4j
  - notes that in RFM he's just given notes about what versions he's using
  - also in dockerfile the version is pinned - and that's always the one that is supposed to work
    - currently 3.5.0.1
* Wolfgang notes he's on version 1.something of the community version which is different from the desktop version 
* Robert notes we are unsure of the relationship - and this kind of thing is confusing for new contributors
* Wolfgang - so maybe rather than linking to the download center - should link to a specific version
* Robert - add to the docs what you have as the particular version (present it as the author's choices)
* Wolfgang - can have fixed link to specific version and also the recent version
* Matt - immediate download might be surprising
* Robert shows README of RFM https://github.com/roschaefer/rundfunk-mitbestimmen/blob/master/README.md#local-installation
* Wolfgang - his system had no yarn, but needed to brew install (?) - maybe need to add to the documentation something about "adjusting" - link to any issue where you may need it
* Robert - don't advice to install package managers - homebrew is the missing package manager - don't understand why that's not used - but still don't tell users anything about package managers in the readme - saying if you don't know how to get these things installed then contact our friendly community in order to find out the answers
 

plan
- want to document how we got to that point
  - may work for windows/linux
- discuss questions in discord

notes from Robert:
 - all- feel free to request merges or answers to issues
 - when waiting for merge into master (but want to keep PRs small)
  --> recommends creating a pull request for each step
 - programming is also about thinking about other people - empathy for your co-workers
  - but what about when you are waiting for merge
  - solutions
    - 1) put 2nd PR into branch that the first PR is hitting - but requires update after merging
    - 2) prefer to leave exiting PR until it can be reviewed, and instead go and work on some other part of the codebase that is not impacted by the first PR


Faith
-----
question: when you want to pick a task - (find out priority) - is it in discord? is it in AV slack? --> Robert says you can always ask in discord - group channels are the best

Robert shares: https://app.zenhub.com/workspaces/nitro-embed-5c0154ecc699f60fc92cf11f/reports?report=home
Robert says the order of tickets are preserved in ZenHub and so check out the current milestones

Matt - question about who can work on ticket 100 --> Robert - might be exclusive to someone with admin permissions
Robert: notes greg just pushed this today: https://github.com/Human-Connection/Nitro-Deployment

Matt makes point that new stories will have to be taken off the "New Issues" and Robert says that's fine, if you don't like the first one, then you can take the next one.

Robert notes that everyone is invited to join the kickoff meetings

Robert - difference between "important" and "beginner friendly"

question: some stories are not so clear
question: how important is responsive testing?

fun finding out that responsive can be tested

Robert
------
* has set up integration tests for the backend - took only one and a half weeks - because of many wrong assumptions about where the errors were coming from
  - type in `yarn run test` - and node runs the server (some version of factory girl would be used in rails world) but we have a separate server doing that - and then you have your actual server - both servers share the same database - if you make a request such as give me my user account, then the server can check you are authenticated
* greg created the "report abuse" button, and auto-complete of geo-meta-data
* second interation is on time and has been going well

After Sam notes
===============
* Show progress, because user patience might be wearing thing.
* Marketing the progress would be helpful
  - progress toward new codebase
  - post to Alpha 
  -> Community meeting vs. User community meeting vs. DEVELOPER Community meeting.
* Getting to NITRO version would lift some of the burden.
* Going public would be a huge milestone
  - need more features first
    — moderating content features
      - disabling content
      - filtering content? (smart filters)
            —> users complaining of some of what they see
            -> user ability to blacklist content
      - view of questionable content
* Faith
  - To WIP or not to WIP—that is the question.
* Docker image size variability, depending on where it's hosted (dockerhub, locally, deployment)
 - what's going on?
*  Elixir Connection
  - Armin (@sensei) having trouble (commonspub in Elixir)
    - graphql to activitypub
  - Pair w/Federico (Robert & Armin)

Action Items
-----------

* (robert) connect Matt to zoom
* (sam) attend next kickoff, check with Robert about meeting formats - are we recording/sharing activity enough?


