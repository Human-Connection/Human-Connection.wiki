Security issue

@roschaefer currently giving very liberal access to collaborators on GitHub
- giving access to change encrypted variables
- DOCTL_ACCESS_TOKEN for example is sensitive
- set up meeting after meeting


Vue vs React
    • @alina-beck talked last week and decided to use Vue
    • does it change things that we know that it is maintained by one person Ethan Yue
    • @roschaefer, he is the only fulltime, financed by the community, not Facebook
    • @Wolle, what does that mean for us? Bus factor, will it continue to be supported?
    • @martinhc there are several core team members
    • @alina-beck, but there is really only one regular contributor, if you look at the insights
    • @matt-rider doesn’t change anything, I am supporting VueJS for this project to minimize the reliance on Facebook, and VueJS is supported by the community. 
    • @roschaefer what is the benefit, can see the cost, but what about the benefit
    • @alina-beck easier to write clean code, some developers have said they would be more involved if we used React, better maintained packages
    • @martinhc originally developed in PHP/mysql(?), moved because it doesn’t scale, moved to nodeJS/mongodb, then moved to graphql/neo4j, we should have a really strong, demonstrable improvement to change tech stacks again
    • @roschaefer best improvements are graphql, neo4j, styleguide, but neo4j has had difficulties implementing, styleguide difficult to maintain
    • 



Mapbox Token
    • @martinhc what to do about it? Data privacy officer(Niki) has flagged it… we are currently sending user data to mapbox
    • @roschaefer we can implement it to use a proxy at the moment, @Greg implmented it, but we don’t know the motives for using mapbox
    • @martinhc will get in contact with Mapbox to see about contracts
    • https://www.programmableweb.com/api/openstreetmap
    • https://leafletjs.com

Browser support
    • @alina-beck need to do manual testing, make list of what is not working
    • @martinhc will get the help of the community

Feedback from users
    • user 1-to-1 interactions (list of contact details, you decide who can see- everyone, friends, on request)
    • browser compatibility
    • language filter(country?)
    • forgot password is broken because of email casing(bug)
    • 

