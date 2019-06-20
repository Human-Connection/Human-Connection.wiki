Human Connection Developer's Community Meeting
=======================
## Wolle
* Lala rang and has exams hahah
* alpha is not running
* still working on Hashtag feature/started with Greg
* was good to pair because gave clarification on the design
* similar to mentions
* refactored mentions since hashtags don’t work the same
* seen some issues on tiptap where some have gotten it working
* asking maintainer how to do it in February without reply
* @roschaefer showed how to get it working in the backend, but not implemented yet
* pairing with Alex
* @roschaefer will give lecture at Neo4j meeting… rehearsed earlier for others in the team

### plans
* pairing with Alex
* tiptap


## Robert
* PasswordReset, would like to discuss security improvement best practices, if there is anything not thought about, mobile phone, default browser
* Will show how HC uses Neo4j… only one hour available.. to short to tell everything
* talk about backups for community edition
* better maintenance neo4j-graphql-js

## Alex
* 2 `PR`s fixed and merged
* automatic scroll to comments
* Add translations
* prevent multiple reports from same user to same resource
* needs to fix specs/pairing with @Wolle…
* issues from Martin… Filter bubble description
* issue Martin created about mapbox token… to make location available… not reproducible locally, but still a problem on production
* all resources in HC will use a location
* limit for api requests mapbox
* needs to be optimized, limit the number of api requests
* location is stored in our database, so maybe we should query our database first and only hit the mapbox api when there are no results
* Robert suggests waiting till we actually having a problem before providing a solution

## Ulf
* holiday today in some places in Germany and in Brazil
* data import throws Ulf off because of all the limitations
* contribution types, deleted, can Do, Post
* deleted tag on posts that might or might not be present
* causing bug where there are posts not being shown
* cannot enforce data integrity
* still no solution for (how to set value, but have backup for Null, Robert says we can use Coalesce)
* can we use Coalesce with filters(?)
* making small steps and pushing improvements
* found many more problems with data import
* not sure what we can and cannot import
* problems without solutions because database we use limits amount of restrictions, community edition supports less features
* models generated from graphql, but we cannot use them in the app itself, only from the outside
* meeting today on Neo4j 5:00pm CEST, 3:00pm UTC, 12:00 BST in English
* will discuss refactoring neo4j-graphql-js

## Matt

* VueJS Mob programming sessions Saturday `3pm UTC`
* Vuex to avoid global event listeners
* I believe has been merged
* worked on tags, closed the `PR` in favor of @Wolle

### plans
* Kubernetes stuff 
* pair with people
* PR reviews
* looking for another feature to take on



**Neo4j difficulties/data import**
* Robert: Ulf tackling really difficult tasks, suggestion: hand over of current tasks, with issues(data import)
* maybe it needs a fresh pair of eyes
* steep learning curve
* sometimes we don’t need the data, for example we probably don’t need to import notifications
* next sprint Robert handles data import(?)
* Ulf: it’s not a problem of his understanding, it’s a problem of the limitations of the library(neo4j-graphql-js)
* no data integrity
* will run into problems sooner or later
* Robert: for example?
* Ulf: limitations of neo4j cannot use data integrity methods because of a lack of schema
* our data is modeled incorrect
* Posts should be Contribution with sub-...(?)
* Robert: any other issues you foresee?
* Ulf: we need to be able to enforce data integrity
* we need to write in a complicated way
* COALESCE has limitations with filter
* Robert: the first problem is solved… we already have unique constraints when Neo4j starts
* Contribution should be broken up and not used as an umbrella term
* we can have Posts, Can-Do, Pros & Contras
* Ulf: we still need an umbrella term to query numbers of contributions
* Robert: no we don’t, we can use cypher query to ask for labels of nodes, which returns an array that can be counted
* burning a lot of our resources, lots of discussions, not enough solutions
* suggests giving Ulf a break from it
* Action Item for Ulf… list problems he sees to give Robert 


**Mapbox**

* Robert: how many api calls can we make with mapbox?
* Alex: just a sec… we have 600 requests per min default for Geocoding API
* https://docs.mapbox.com/api/?language=Swift
* https://docs.mapbox.com/api/search/#geocoding
* Ulf: limit on how many incoming and outgoing (Berlin referenced by lots of people, we can run into limit for possible edges) on database (64k limit)
* https://neo4j.com/blog/neo4j-3-0-massive-scale-developer-productivity/
* Robert: that is fine
* we should take the approach of waiting till we run into the problem before solving
* Wolle: if a user stops typing for 1.5 sec an api requests goes out maybe unneccesarily
* Matt: I agree with Robert to wait to solve it until it’s clear whether it’s an actual problems
* Ulf: cannot have more than 64k of types, not relationships
* https://dzone.com/articles/flight-search-with-neo4j
* Wolle: Alex and I will research how the results/lists are generated, for example Hamburg, Germany there are two options.
* Robert: it’s alright, we can take the more specific… what shows up in the dropdown menu?


**Password Reset**
* Robert: an email with always be sent even if it’s not a valid email, to prevent giving users a list of valid and invalid emails
* should we be asking for a username or email?
* Wolle: maybe they have forgotten their username
* Ulf: agrees
* Matt: can we send their email from the url instead of requiring the user to type it again?