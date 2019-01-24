Human Connection - Developers Community Meeting
================

Meeting organisation

previous action items
---------------------

* (all) anything that can be shared/published should be sent to the marketing team
  - e.g. snippets of videos, blogs etc.
* (all) ensure that we have ongoing report of what is coded on

* (robert) connect Matt to zoom DONE
* (sam) attend next kickoff, check with Robert about meeting formats

Matt
----
* good to rotate meeting roles
* good HC pairing session this morning	
  - faith is learning vue.js wants to pair on HC
  - [robert notes] "writing web component tests would be a great way for Faith to learn and contribute at the same time"
* trying to schedule sessions with elixir and common pub
* some nice comments
* pulled down neo4j repo - bit unclear about kubernetes install
  - there are a lot of different options on ubuntu
  - there's an article "the top 12 kubernetes distributions"
  - greg said do "minicube" to get started <-- robert used this (and showbox driver) Robert notes: "there is folder in NitroBackend called `kubernetes` detailing the setup (might be out of date) - remove that and update and move to `deployment` repo - Marcus also added instructions for ubuntu (Robert is using archlinux)" --> https://github.com/Human-Connection/Nitro-Backend/tree/master/kubernetes - was originally having a section for digital ocean and other providers
  - matt notes there are other canonical distributions for ubuntu e.g. microk8s
  
plan
  - pairing with robert and greg tomorrow on kubernetes
  - planning to push up work on 

Harshdeep
---------
* how to start container on kubernetes from within docker
  - kubectl run ???
  - full states from kubernetes?  stateful deployments?
  - stateful states https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/ (new thing for us to learn)  - Robert unclear what problem stateful sets are solving --> we discuss how we need databases need state persisted and this might be one approach, but maybe there others
  - Robert notes "all we have is a bunch of files and we do kubectl -F"

plan
  - wants to join pairing session tomorrow on kubernetes - 1pm UTC
  - wants to learn more about the project BLOCK

Joseph
------

block
  - working on ticket (build is failing after creating PR)
    - [fix mobile friendliness for post](https://github.com/Human-Connection/Nitro-Web/pull/145)
    - CI failing after updating to master

plan
 - want to work on [List Social Media Accounts](https://github.com/Human-Connection/Nitro-Web/issues/125) but forget implementation steps - haven't integrated with human connection front end
  - hoping to pair with Robert on this 
    - note from Robert "ping me whenever you need"

Robert
-------
* since last thursday -created another container to help import data from the legacy application into the container
  - creates tunnel to old server and imports data into neo4j
  - old system has mongodb, so have to do some transformation
* doing analysis on old remote database - marketing team requested some stats. e.g. #contriubutions for calendar day
* now working on commonspub (had meeting time today) - need help on that (if you want to work on elixir)

plan
 - matt, elixir, harshdeep, greg and self will do deployment by kubernetes
   - another service needs to be added to the deployment repository

Wolfgang
--------
* PR for docs on neo4j install for desktop
  - collabing with Robert
* have got docker nitro back end to run
  - learned alot about github and git

plan
  - want to intall nitro web docker
  - make open documentation on this on HC side, how to make that all on docker
  - want to learn vue.js - would like to join those meetings

Sam
----
* Meeting organisation
* code of conduct
* [CONTRIBUTING.md](https://github.com/Human-Connection/Human-Connection/blob/master/CONTRIBUTING.md)
* AV sprints
* review of meetings

* 2 week HC sprints

- week 1
  - Monday - retro 09:00 UTC (matt, robert, greg, martin)
  - Tuesday - kickoff 09:00 UTC (matt, robert, greg, martin, joseph)
  - Tuesday - pairing 10:30 UTC (matt + ?)
  - Thursday - pairing 10:30 UTC (matt + ?)
  - Thursday - Open Apps Ecosystem) meeting 13:00 UTC (matt + robert + others)
  - Thursday - community meeting 15:00 UTC (matt + sam + robert + many)

- week 2
  - Tuesday - pairing 10:30 UTC (matt + ?)
  - Thursday - pairing 10:30 UTC (matt + ?)
  - Thursday - community meeting 15:00 UTC (matt + sam + robert + many)

===========================================================================

* Joseph's blocks
  - Robert identifies that something is failing on the backend
  - complexity of having multiple repos ...
  - challenge of full stack tests across multiple repos
    - full stack tests are running in the Nitro-Web repo
    - in travis there are a couple of env vars
    - if you are developing a feature the branch in the front end has to match the branch in the back end
  - robert thinks that the back end failure is due to selection of wrong back end branch
  - recommends that Joseph runs Cypress (free service) locally (they create a video that you can check)
  - Joseph says github told him his branch was up to date so he updated and then everything broke https://dashboard.cypress.io/#/projects/qa7fe2/runs/496/specs - click through on the test failures matchin the branch\
    ---> we watched video and saw general "server error" unrelated to any specific changes
    ---> seems like master itself might be broken
  - Robert says might be combination of their and Joseph's changes caused something to break
    - failing test is related to the avatar menu (drop down from user icon in top right corner)


  
* checking for schedule for pairing sessions
  - Friday 1pm UTC mob on kubernetes
  - vue.js (Faith, Matt, Wolfgang) will happen at some point ... prob next Tues if not before

  - matt suggesting open pairing session moves from Thursday --> Wednesday
    - or later on Thursdays

  - robert notes - "I just have a biweekly workshop on Wednesday at 2pm and the RFM meeting every week at 6pm"

* helping matt (notes added in his section above)

* Robert - going from docker-compose to kubernetes - Robert asks why kubernetes has to be so complex? :-)

* Harshdeep asks if we use config-maps
   - https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/
   - Robert no
   - Matt shared https://github.com/Human-Connection/Nitro-Deployment


* Robert raises issue of someone new who has just made a fork - and then the question of them avoiding handling remotes for beginners

  - https://github.com/Human-Connection/Nitro-Backend
  --> fork  https://github.com/tansaku/Nitro-Backend
  --> git clone to local machine
  --> file was updated on the master

  - Matt says that saying set the remote to upstream would have been helpful when he first joined AV
  - Matt walked through that with Wolfgang in session and Wolfgang said this was helpful
  - Wolfgang says he should have checked for synchronization - was not aware that he should always be doing that
  - Matt thinks it is important to have this in their documentation
  - Robert suggests the problem is because remotes have an arbitary name - when he refers to `origin` it is alway the repo that it is cloned from 
    ---> could have something in the documentation you could ask the developer to always to set origin to one particular thing
    - Matt asked if someone has git cloned as a first step then origin is auto-set to wherever they cloned from
    - Robert says use `git remote -v` and then have origin point to HC repo

git clone --> origin set to the cloned repo
--> fork ... 
git remote add upstream https://github.com/Human-Connection/Nitro-Backend


synchronization
a) to remote repo
b) to parent/upstream repo

another approach is to use branch protection on the main repo, e.g. https://github.com/Human-Connection/Nitro-Backend --> and then everyone calls it origin

Action Item
-----------
* (sam) can we give open access to the repo so folks wouldn't have to be added as contributors





