Notes on Project Setup
-----------------------
* 2 week sprints going forward
* first sprint was longer
* using ZenHub (to get estimate the times - not provided by GitHub)
  - https://app.zenhub.com/workspaces/human-connection-nitro-5c0154ecc699f60fc92cf11f/boards?repos=152252353
  - upforgrabs links to github project https://github.com/orgs/Human-Connection/projects/10?card_filter_query=label%3A%22good+first+issue%22
  - ordering on ZenHub not necessarily reflected on GitHub projects
  - in ZenHub priority items at the top of columns

* Tue/Thu pairing sessions at 10:30am UTC each week

* core team
  - all the people who is hired by HC non-profit corporation
  - 9 people
    - 2 core developers (Robert and Frank)
    - 3 marketeers Jasi, Hardy and Sensi
    - Martin head of IT and former data privacy head
    - Victor doing accounting
    - Nicolas is the community manager (reviews content in the network) reflects community opinion back to the core team

* new folks should ideally work together with an existing developer
* ask in tickets

![](https://dl.dropbox.com/s/vbmcihkduy9dhko/Screenshot%202019-01-03%2015.50.11.png?dl=0)


Robert
------
* was busy with talks over the break
  - https://media.ccc.de/v/35c3-9567-lightning_talks_day_3#t=5180
  - https://media.ccc.de/v/35c3-9568-lightning_talks_day_4#t=1156
* at conference spoke to three core developers of diaspora
  - https://diasporafoundation.org/
  - not implementing activitypub
  - along with mastadon it is one of the main open social networks
  - dennis schubert mozilla - not implementing open standards right now
  - activitypub is too weak a standard - not strict enough
    - does not support signing - needed to avoid identity theft
* was working on how to set up tests for the back end
  - already have full stack tests with cyprus 
  - this is acceptance tests that test both front and back together
  - want to have integration tests for the back end - struggling with this a little
* continued on Joseph and Matt's branch and that was very helpful
  - branch (test database is being deleted) is a bit of a block (build is failing, not closing the connection properly - erroring out after 10 mins)
    --> maybe need some division between test and development
* reported to core team how helpful AV has already been
* should keep report of what is being done somewhere (even if not immediately shared)
  - need to be able to share with folks that are donating in order to demonstrate that progress is being made on the code for the community 
* is running a tech video blog
  - adding to playlist doesn't get a notification
  - can we re-post the AV videos to the HC youtube account to reach the HC community

Federico
--------
* holidays prevented any HC work
* working on translation for Spanish
  - will be done by the end of the next sprint
* added tickets for docs
  - https://github.com/Human-Connection/Nitro-Documentation/issues/4
  - https://github.com/Human-Connection/Nitro-Documentation/issues/3
* thought that Mikes' explanation of forking vs cloning was great

Toby
----
* planning to look at the documentation issues
* wanting to work out how to set up with docker

Joseph
------
* no current task
  - looking for one
* will robert finish the ticket he's on?

Sam
---
* creating accounts on my local machine
* how do we contact the marketing team?
* process for assigning tickets --> overview of the workflow
* clarification of AV's role

Matt
----
* any pairing sessions and meetings should be posted in the discord? channels (current-alpha)
* will be adding all the pairing videos to a playlist
  --> maybe add to HC video

Action Items
------------
* (all) anything that can be shared/published should be sent to the marketing team
  - e.g. snippets of videos, blogs etc.
* (sam) share the meeting notes DONE 
* (matt) will poll folks about other pair programming times
* (robert) invite sam to zoom chat (to talk to marketing team "Jasi, Hardy and Sensi")
* (sam/matt) get a high level contributing and code of conduct into the top level
  - https://github.com/Human-Connection/WebApp/blob/develop/CODE_OF_CONDUCT.md is the legacy one
  - can we get a high level org wide CoC into all sub groups
  - ensure that we have ongoing report of what is coded on