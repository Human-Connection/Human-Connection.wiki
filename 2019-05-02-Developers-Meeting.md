Community Developer Meeting
===========================

Matt
----
* be good to decide which teleconference to use (zoom, hangout)
  - Robert says we have too many people with objections for somethings
  - Robert says hangouts has the best option for streaming video
  - Robert says other options all have a variety of limitations
  - Matt concerned about retirement of hangouts, and excluding Greg, Lala
  - Ulf thinks we should use tool that works
* hackathon review and chat about organisation issues

- another session for Ulf https://www.agileventures.org/events/human-connection-pairing-session-d73747d9-d920-415f-9597-24d3acbf1ca5

Robert
------
* BLOCKed by performance issue
  - success in importing production data
  - mongodb exporting line by line JSON object
  - performance on index page is the problem (Greg taking care of this)
* hoping to pair with Dominic on backup
* available for TDD pairing with anyone
* deletion of users, documentation etc.

Ulf
---
* talk with Matt for frontend testing today and what time for that
  - https://www.agileventures.org/events/human-connection-component-testing
  - 15:00-16:00 (CEST) Europe/London
* hope to be clear if everyone knows what to do

Wolfgang
--------
* introduced Alex to the project on Tuesday
* working on deleting social media links
* documenting the mono-repo

Joseph
------
* would like to know what to work on 
  - Ulf suggests: https://github.com/Human-Connection/Human-Connection/issues/377

  - can look for issues via EPIC on github https://github.com/Human-Connection/Human-Connection/issues/414  --> than can drill down to sub-epics, and then down to individual tickets in github
  - or come in via the zenhub board https://app.zenhub.com/workspaces/nitro-5c0154ecc699f60fc92cf11f/board?filterLogic=any&repos=112590397 and take anything off the "next up" or "backlog" columns - don't worry about sticking to sprint if you couldn't take part in sprint planning

* hackathon review

Sam
---
* URL rewriting ticket - process

Dom
---
* will be working with Robert 
  - Robert suggests these docs to get started https://docs.human-connection.org/human-connection/deployment/minikube


Agenda
-------
1) assigning folks
2) url https://github.com/Human-Connection/Human-Connection/pull/499
3) hackathon review

Overview of the Hackathon in Stuttgart (Ulf was there for a week)
----------------------------
* took on a chat for the network (a one to one chat, and also an end to end chat (groups))
* wanted to explore possibilities
* wanted to invite remote team, but turned out to be very difficult (sorry about that)
  - it was a live event, with lots of standing up
* implemented a rocket chat thing via iframe
  - paired HC users with rocketchat users
  - noticed a lot of problems with rocketchat
    - lots of cross-origin errors
    - makes us think rocketchat probably won't be the best choice
    - also problems with end to end encryption
  - thinking about alternate libraries
* there is a rocketchat branch on the repo
* Lala has an alternate chat that she wrote, so maybe that's a better alternative
* did a presentation in English about HC and the chat

Robert suggests selfchat - asks about others experiences
Matt/Joseph have done a chat client for briar
Greg suggests Matrix

Matt thinks back that maybe we could have had a plan B to sprint on something else, or do a different approach with an alternative chat client

Sam implement own chat?
Robert feels that we don't have resources to roll our own and there must be a library that can help us
Robert: chat is not a blocker for the alpha
Robert: but there are features that would become easier if we had it
Ulf: chat important for social systems - also sharing voice recordings, video etc.
Ulf: important to not re-invent the wheel
Matt: so Joseph could work on the chat?
Ulf: there are some specifications to follow if so


====================================================

Action Items
------------
* (all) reach out to non-googlers about joining hangouts
* (???) get Dom access to the board
