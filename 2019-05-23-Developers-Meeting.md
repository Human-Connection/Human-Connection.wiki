Human Community Meeting
=======================


Ulf asking about how he could improve in terms of making issues

Matt saying he needs to go back to look at them, but the introduction of templates for PR, issue? etc. was a big improvement

Ulf saying he did things via screen rather than feature.

Ulf is handing off the creation of requirement engineering to Martin

Sam suggests to encourage Martin to use templates going forward

Matt points to the azure upload issue could have had more work on the ticket done up front to get clarity on the ticket, but perhaps that thought process is part of working on the ticket

Ulf saying yes it was a difficult ticket

Sam suggests the possibility of creating "research ticket"

All, agree to start the meeting

Ulf
---
* decided with Robert that will be responsible for data transfer to the nitro system
  - planning to have live data available in a nitro instance
  - going to use that to generate issues for more requirements
* has a linting issue - getting stricter
  - didn't merge it because it will touch every file - want to avoid too many conflicts

Matt
----
* user image upload working (sends mutation to the backend) - thanks to Robert
  - felt able to help
  - hesitant to drive forward as maybe Robert will scrap and re-do in another way
  - unclear about whether small issues like hover showing an image etc. are blocks for merging
  - difficulties in unit testing - difficult to test third party library - test coverage has dropped

  SAM: important for human's to over-rule automated metrics when appropriate  
  ULF: you can also add instructions to the system to ignore individual issues, and then 
       also turn them back on later

  - waiting for a PR review

  ULF: prefers things merged as early as possible (related to his linting update)  
  MATT: concerned about merging things in too fast, might cause problems down the line  
    - likes to have thorough reviews of his PRs
  ULF: doesn't feel he has a good overview (there are maybe 3 related PRs) --> maybe Matt should discuss with Robert
    ---> and then Ulf can make issues for them

* looking for another ticket to work on
* concern about code creep
  - maybe need a conversation about that (in relation to Wolfgangs ticket)

  MATT: code creep (additional refactorings and feature dev) can make a PR more difficult to review and can delay 
        getting that merged in, and so an alternative is to open another issues for the related refactorings and
        features and working on them separately  
  ULF:  asked Wolfgang to do the refactoring and happens to be particularly important in this situation  
  MATT: good to be pragmatic rather than dogmatic 


* did not merge in the dependency updates that I was planning to do
  - will get to that later today (hopefully one day slip not a big deal)
* upgrading one library breaks out linting
  - looks like someone closed it

Sam
---
* meeting style document
  - more feedback from wolfgang
  --> blog
* Ulf feedback for the kick off meeting
* away next week - doing a contract in June, so not available that month

=========================================================================

Action Items
------------
* matt and ulf to meet up to review the image upload feature










