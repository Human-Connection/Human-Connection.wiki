## Robert
* 4 people in Daily Scrum, which did not make it to this meeting
* Deleting 2 users, who requested it.. 4 in total… 2 missing, Ulf will take this task to disseminate knowledge
* Notifications, cypress tests… sign in as 1 user, mention a 2 user, sign out, sign in as 2 user, see notification, click on it, marked as read
* when clicked on, marked as read in css styling, but still not finished due to css issues
* mention is merged
* Hackathon, assigned organisation of challenge to ulf (maybe chat?), might only be HC team, (not suitable for everyone) due to need for developer skills
* can we do it somewhat remotely (Matt), (Robert) we can do it 

## Martin
* Should share content of the meeting
* holiday tomorrow, and Monday

## Matt
* Comments… blocker for associated a post with a comment
* blocker- comments not showing up automatically, need to rerender
* write cypress, which will fail until this feature is implemented
* https://akryum.github.io/vue-apollo/guide/apollo/mutations.html#server-side-example
* https://www.apollographql.com/docs/react/


## Armin
* Sunday will finish thesis, after will recover a bit, then can start working on back end
* May 12 can start
# 
## Q&A about ActivityPub
* (Martin) can you provide overview of AcitivityPub implementation? Server to server?
* (Armin) Server to server… federated… is it possible for one instance to communicate directly to another? 
*  (Robert) yes, this is how Mastodon does it, no need for proprietary or custom solutions
* (Martin) each user in the network is an actor, on level of writing articles, comments are federated
* (Armin) Needs to work on tokens on demand, every actor has one, which needs to be authenticated with backend
          possible to federate articles, notes, shouts, follow, unshout, unfollow, delete node
* (Dennis) does this create a local copy(?) 
* (Robert) yes, which is relevant for moderating… can be disabled/deleted on one instance ie Human Connection, 
           but not on another
           Can send a request to delete across other instances
* (Martin) If you write a Post, is it already federated
* (Armin) Not yet, it is possible, but not implemented
          Needs more testing, work through kinks 
* (Dennis) What about the law?
* (Dennis) Probably need to adjust the Post form to make it a knowledge post need to adjust to law to maintain 
           charitable status
* (Robert) there are ways to mute instances, etc.
* (Armin) There are block activities, which means a user cannot interact with your activity
          Mastodon just has nodes, for example.. they don’t have Articles
          needs consideration when developing
          Activity streams vocab exists, some predefined, but can be extended
* (Martin) read post about mastodon, how much development put into moderation
          sit and discuss what’s missing for ActivityPub
* (Robert) how would pro contra features look in other instances(networks), which do not have
          can they look like other posts(?)
          understanding is that we can implement it in our vocab, but others could see it in with their 
          implementation/interact? (open question)

### action items
* (matt) pitch weekend_collaborations on participation in Hackathon