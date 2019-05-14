HC KickOff
==========

Martin: way of organising meeting to ensure things are not getting left from one sprint to the next

Ulf: had a meeting yesterday to communicate the ZenHub to the team - this issue with things dragging them from one sprint to the other is that items are not assigned to anyone.  I recommend not filling up the sprint, and only having things in there that people are committed to.  It's not a problem if the sprint is not full - things can be added later.  I trust people to do the right things.   Then we can re-prioritise during the sprint.

Sam/Matt/Robert: sounds good

Martin: then we'll do so - now we have the next milestone (Kali - 14th - 26th May) 

Ulf likes emoticons

Ulf: recommend reducing the number of points - e.g. 100 so that we can get successful sprints - better to underestimate

Robert/Sam/Matt: agreed

Martin: now filtering out unassigned issues

Ulf takes over screen

Robert: am currently writing to neo4j about the ability to back up the database without taking it offline  
Ulf: I want that every developer who can access all the data that takes into account the data privacy issues - we need a strategy to migrate all the data (anonymized as appropriate)  
Martin: I think it's not a big deal - I can give you a data dump - you don't access to the running system.  You can build something from that dump - Robert will that work? or do you need live access to the running system?  
Robert: you could have a locally running mongodb - you can do JSON exports with a command line tool  
Ulf: I know how to do that - to have access to the huge asset so that we can analyze the current performance issues  
Martin: there are data privacy issues - can't give these things out  
Ulf: we need a solution to censor the data to make it okay - we need a running system with access for all  
Martin: there are lots of other things that could identify people - normally all the data is public, but at the moment it is currently not allowed - migrating to another database we would have to get permission from the users  
Robert: can we have access for Ulf and Wolfgang since they are full time and have signed NDAs  
Sam: why not have everyone sign the NDA?   
Martin: we should be able to generate seeding data that is sufficient  
Robert: so then lets start with access for Ulf and Wolfgang - seed data can take a long time to generate

Robert/Ulf work on assigning and unassigning   
Ulf wants to close, but Robert says leave it as we do it later

Matt: there's a ticket I want to work on with Armin - and I started working on uploading UserProfile image  
 - issue with a viewclick library that hasn't been updated in two years
Matt: I like to get input on tech decisions  
Ulf/Robert: we'll help  
Matt/Ulf: reviewing remaining tickets assigned to Matt  
  - some questions relating to bug occurring only in the dev environment	
Ulf: will remove from sprint and see how Armin responds  

Wolfgang/Ulf: reviewing Wolfgang's outstanding tickets  
sam: looking for "good first issues" and which are critical path and which are not

Ulf: I need new issues  
Ulf outlines the new issues he's planning including getting the linting set correctly

Robert: recommends diving into a feature, and in particular features that are on the critical path  
Robert: happy to help you wherever needed and want to get you familiar with as many parts of the code base as possible

Ulf: sure - so now we have a sprint with a reasonable number of estimated points  

Some discussion of the ease of deleting user data and how it's an important part of critical path

Ulf puts all the items in the sprint

