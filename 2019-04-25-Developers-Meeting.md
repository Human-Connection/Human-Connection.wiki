Human Connection Developer Meeting
==================================

High Level Overview
-------------------


Sam
---
* blog on tech team collaboration https://medium.com/agileventures/efficient-team-collaboration-4f98bf1d65d8
* HC url rewriting ticket (Mike)
* confirming meeting times/composition
  - https://github.com/Human-Connection/Human-Connection/wiki/Meeting-Timings-Overview
  - joining scrums
    - 9:45am UTC daily scrum  mon-fri - 15-> 30 mins
* should finish 10 before the hour to be at AV scrum on time

Matt
----
* comments functionality 
  - potential BLOCK cypress testing tiptap
    - we can see in cypress open that something is there
    - but empty string is being sent to the back end
--> Robert recommends debugging the app with the vuejs inspector
  --> may be an issue related to different sorts of events being fired
  - we find editor.state.doc is where vuejs is storing the comment as it is typed in
  - console logging shows the comment being update but still empty string being sent to the back end ...

  - might be blocking other things as well
* upcoming hackathon over the weekend (starts on Friday)  potential BLOCK

Ulf
---
* hackathon - need planning BLOCK
* need to learn more testing 
  - potential help from Wolfgang, Joseph, Matt, Robert
* Introducing Alex

Joseph
------
* looking forward to hackathon


Robert
------
* wondering how restore a previous volume in kubernetes and still have access to the day
* velero - backups for kubernetes <-- would love input on this
  - https://heptio.github.io/velero/v0.11.0/get-started
  - dom potential input on devops issues
* Lala interested in a discord bot that would work like AV
  - input on project pages on AV - there is also our project page that's pointing to an outdated README @sam and @matt https://www.agileventures.org/projects/human-connection



Hackathon
---------
* AV has weekend collaborations
  - have done hackathons before
  - #weekend_collaboration slack chat
  - Joseph, Matt and Mike Aono will definitely be involved
* start 6pm CEST Friday --> 4pm UTC --> 1pm Brazil  (discord)
  - majority of time will be spent on Saturday
  - unclear about internet at the hackathon location
  - but could be in another location that has good internet - Ulf inviting everyone - lots of German team will be co-located
  - Lala and Robert will join
* some other organisation in Germany is doing a hackathon (Messe? FairTrade)
  - Ulf suggested task for implementing chat functionality
  - need a single task for the weekend, chat needed for the system
* Ulf made a presentation about the challenge suggested

Matt wondering if the main task can be broken down into sub-tasks

Ulf says will be planned and will be divided


Action Items
------------
* to join hackathon be available 6pm CEST Friday --> 4pm UTC --> 1pm Brazil 
  --> use discord to plan
* create virtual snacks



Notes
------------------
* Alex new developer (German speaker - not so much English)
  - does prototypes - hacks things together
  - trying to get him involved in the team


