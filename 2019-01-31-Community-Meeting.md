Human Connection
================


High level items
===============


Wolfgang
--------
* all running on docker - local and remote 
* received help from robert on git PRs
* have a link for a general description from github that might be added to the docs?
  - is this a good instruction? https://gist.github.com/Chaser324/ce0505fbed06b947d962
* with Matt started the first programming
  - web app for searching started
* lots of videos - should these be added to the documentation?
  - see - https://stackoverflow.com/questions/4279611/how-to-embed-a-video-into-github-readme-md
  - can also add playlists

Note: https://github.com/Human-Connection/Nitro-Documentation/pull/17/files

Harshdeep
---------
* setting up lxd to support multi-node kubernetes setup
* going to look at vuejs front end

Robert
------
* was working on kubernetes deployment
  - language and spec for how to deploy docker apps into the cloud
  - allows you to do that locally
  - learnt alot about persistent volumes
  - get ssh keys from matt
* reviewed wolfgangs PR
  - hoping to merge that - but have some nitpicks (Wolfgang doesn't mind)
  - if you clone a repo you create a sub-directory - git remote will not remote unless you `cd` in - so that needs fixing
* had a hacking attack on the alpha version
  - script injection on mon/tues
  - have blocked that person
  - have to be careful about security going forward (Harshdeep has some expertise that he can offer to help here)

![example of script attack](https://dl.dropbox.com/s/1i36ss8png4miet/Screenshot%202019-01-31%2015.53.40.png?dl=0)

  - very important to sanitize all inputs from users
  - we're interested in security tests being made on our staging system - hoping to get rid of legacy system because of security vulnerabilities, but do need to fix these

  - legacy system can be tested below (mongodb and REST interface, feathersjs - has been error prone and hard to maintain)

staging.human-connection.org
logins are test2 and test3 and test3de password 1234

[Harshdeep] - maybe use helmjs? helmetjs?

Sam
---
* code of conducts in all the remaining repos
* CONTRIBTING <-- more info

* retro 9am UTC Mon
* kickoff 9am UTC Tues

question: motivation for splitting documentation into separate repo ...

* https://github.com/Human-Connection/Nitro-Documentation/blob/master/SUMMARY.md

* [Robert] can see all docs at gitbook https://docs.human-connection.org/nitro/
  - legacy docs at https://docs.human-connection.org/documentation/

Gordan (first time)
------
* interested in Devops for sure, backend my main background is php and little bit of python would go into nodejs backend and devops

Chris (first time)(from slack, but also on discord) 
-----
* nodejs specialist  - https://github.com/mojo706
* has been studying graphql
* would like to make contributions
  - particularly the nitro backend
* also looking for things to level up on - just ping him
* would like a beginner friendly issue on back end

question: do I have to have nitro-web? or can I just start with the backend?
robert - not required, but having the FE allows you to have a better experience - note frontend does not have so many dependencies - setting up the backend is the harder nut to crack

Matt
----
* with wolfgang started on a cypress test for the web search bar
* regular pairing sessions now on Tue/Wed 10am UTC and now also 8pm UTC on Mondays - on the commonspub elixir stuff
  - https://www.w3.org/TR/activitypub/
  - [robert] hoping to make HC a federated system, but not getting responses to opening issues on the github site
    - raises questions about degree of collaboration - maybe want to implement our own endpoint in javascript?
    - idea of separate container is nice, but if we are alone on that we will not follow that path
* blocked on kubernetes
* onboarding a new member dami (vuejs specialist)

block - cannot add videos to the playlist
 - https://support.google.com/youtube/answer/6109639?hl=en-GB&ref_topic=3030072

* concern about not being able to finish tickets in 2 week sprints
  - [Robert] not to worry - we have shared code ownership - volunteers can take as much time as they need
    - note that sometimes even the contracted developers will be unable to meet the sprint goals and that's okay too - there are often extenuating circumstances

Event schedule update
---------------------
* week 1
  - Monday - retro 09:00 UTC (matt, robert, greg, martin)
  - Monday - pairing (activitypub) 20:00 UTC (matt + floripa folks)
  - Tuesday - kickoff 09:00 UTC (matt, robert, greg, martin, joseph)
  - Tuesday - pairing 10:30 UTC (matt + ?)
  - Wednesday - pairing 10:30 UTC (matt + ?)
  - Thursday - Open Apps Ecosystem) meeting 13:00 UTC (matt + robert + others)
  - Thursday - community meeting 15:00 UTC (matt + sam + robert + many)

* week 2
  - Monday - pairing (activitypub) 20:00 UTC (matt + floripa folks)
  - Tuesday - pairing 10:30 UTC (matt + ?)
  - Wednesday - pairing 10:30 UTC (matt + ?)
  - Thursday - community meeting 15:00 UTC (matt + sam + robert + many)



Review of previous actions items
--------------------------------
* (sam/robert) can we give open access to the repo so folks wouldn't have to be added as contributors DONE
  - upstream is the parent main repo DONE


Action items
------------
* (matt) provide yt username to robert
* (lala owner of discord server) try out discord-slack integration (sam to follow up)
* (?) how can we run the documentation locally (used to be possible)
* (sam/matt) ensure to reach out to people who are joining on the discord channel 
* (sam) greeter bots for HC channels?







