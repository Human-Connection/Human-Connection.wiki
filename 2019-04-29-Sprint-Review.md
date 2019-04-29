Monday morning HC Meeting
=========================

Robert: Alex joined - need people to speak in English slowly (particulary Sam)

Sam: Need to ensure that the "sprint review" is completed before we do "retrospective" Work  --> Martin should moderate today

Review
------
* last sprint was Inana
* Have done maybe half the things in the sprint

Ulf: did not complete tasks - perhaps related to the hackathon
Ulf: if we do hackathons we should do it full time?
Robert: got stuck on several tasks e.g. database import
Robert: we measure ourselves in the "retrospective" in order to improve

![](https://dl.dropbox.com/s/9p4akd72r9ovlnt/Screenshot%202019-04-29%2012.10.29.png?dl=0)

Matt: retrospective is about improving on our processes.  My ticket on the comments is done, but needs to be merged.  That is ready for review?

Martin/Robert: items are marked closed (on github)

[Robert audio is poor - Ulf, Robert and Alex are co-located and can hear each other clearly, but they are sharing a microphone]

[unable to move "closed" column to earlier in pipeline]  BLOCK?

Working through issues
* Refactor maintenance-worker docker image 
  - completed, but didn't have desired effect
  - greg says 
* Restore Neo4J backup to Kubernetes cluster
  - completed
* Generate a link from @-mention in editor
  - needs refactoring
* Notifications
  - clicking on post does not remove notification
  - Martin says yes, mark explicitly that something is read
* refactor follow, unfollow
  - Wolfgang moved the code to a different file
* Don't expose private RSA key
  - ongoing

------------------------
Matt demo's  the comment feature
  - double posting issue
  - robert asks for reasoning behind minimum three characters

Sam: what's the process for merging?
Robert/Ulf: we merge things
Ulf: asks matt about competing comment designs?
Matt: justifies the existing design
Ulf: will provide lots of alternate designs, and wants those working on it to work out this process
Robert: recommends that Ulf pairs with Matt on this
Robert: suggests removing the character limit
Robert: PRs need a single approving review in order to be merged

Wolfgang: has been working on the documentation and will do more of this today
Wolfgang: how do we get things merged before tomorrow
Robert: get a code review from Alex 

Ulf: encourages breaking out new issues, merging things in proactively

------------------------

Suggestions
* don't have client review refactorings? (but good to hear from Wolfgang on what he did)
* what's the procedure for merging?  why wasn't Matt's PR merged in?