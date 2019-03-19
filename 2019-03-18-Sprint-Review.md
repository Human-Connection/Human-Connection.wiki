Greg sick with flu.

burn down chart does not look good, but looks better if you look at "in progress"

discussion of individual issues that are done or not done (backend-tests, )

lack of cypress token causing docker build to fail
Lala removed one token which was supposed to fix it, but no joy
Maybe merging Robert PR will fix?
Robert asks Sam how to represent things here?  Can we close issues that have these litle tiny blocks
Sam: no, ideally issues are not completely closed until user is happy with feature on production (a la Pivotal Tracker)  
Sam: must make either fixing or eliminating issue that is blocking merge top priority for next sprint - it's a smell that something is not doing it's high level job  

Even taking into account the largely finished items last sprint we still only made 50% progress, which is not satisifying

Martin: can we split the backend and frontend tasks to give us more granularity of the progress  
Robert: we can do that with epics  
Dennis: can we get numbers on the progress towards releasing the alpha graphql switch over - we are losing a few hundred euros a month in losing donators  

Robert: explains epics to dennis (components of a task are collected together)   
Robert: could do the same thing with the list of things of switching alpha to nitro  
Martin: depends on having all tasks estimated  
Sam: yes  
Robert/Martin: we don't talk about dates  
Sam: surely we can talk about dates?  
Dennis: we have too many folks interpreting dates as prophecies, so have to be very careful with dates  
Robert: would it be helpful if we say that "search" and "moderation" features are completed  
Dennis: yes, getting that from Martin, but yes, so any news about problems, new ideas etc. and Martin will summarise it and pass it on to the marketing team  
Wolfgang: do we agree there should be an epic?  
Martin: yes, will do it, but maybe I can't decide which are the critical tasks, but I'll try it out  

Agreement - use epics to give a sense of overall progress towards releasing nitro version  

Robert: now we have some new work to sort out the new? user features, estimating them  

Robert shows Martin how to create an epic   

Martin: so for planning the next sprint - how about 40 story points  
Robert: it's a bit sad that we're only achieving 50% in several sprints  
Matt/Sam: actually the problem is the estimation  
Robert: ah yes  
Matt: we are putting in the hours, last week we had a sprint and did 6/8 hours per day and it can be demotivating  
Martin: it's not a problem - it's just a sign that we need to change our planning   
Sam: there are also changes we can make to improve our process (meeting organisation and code sharing)  
Martin: also, it's a new team and it takes time to onboard everyone, and they are learning new tech and this takes time as well - from the last three sprints we can now learn to improve our estimations  
Robert: shall we keep with 80 story points, and just re-estimate all the stories  
Robert/Martin: adjust to 50 story points  
Matt/Robert: so lets double estimate sizes to take into account what we learned  

Martin: some support coming from an NGO in Brazil - he did a load of interface translation for us into Portugese

Robert: former professor/supervisor wants to get involved ...




Action Items
------------

* (Martin) will populate the issues for the release epic
* (Robert) will double the existing issues, and will create sub-tasks for items in the second level of the epic