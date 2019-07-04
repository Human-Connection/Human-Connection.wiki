Human Connection Developer's Community Meeting
=======================
## Wolle
* ### Hashtags!!!
* pairing sessions yesterday(bring user mutation under control, hashtags), discussions(hashtags) with @roschaefer
* how to manage click on link to search for Hashtags
* reviewed meticulously user mutation `PR` by Robert and approved
* pairing with @ogerly on his outstanding `PR`s where they were reviewed and merged
### plans
* code the plan discussed with @roschaefer
### blockers
* not at the moment

## Matt
* bit of a funk on Tuesday afternoon and Wednesday morning
* embeds and maintenance mode
* not super confident how to do
* still kind of finding it difficult
* wanted to work the coverImg for user profile(optional?) - greg said we shouldn’t do(?) should we remove it from the release(?)
* teaser image on posts not working on mobile
* requirement engineering(?)
* started working on filter posts by categories
### plans
* pair lots with Wolle, and hopefully others

### blockers
* not really

## Alex
* a lot has happened since last hangout
* closed `PR`s!!! 957, 961, large(tall) image saved, breaks the css, set maximum height!, mobile-friendly navbar
* 968 open `PR`, polish language translations… Ulf, we had an issue why polish didn’t work properly with our library :woman_shrugging:
### plans
* navbar css issue with width of search results
* 806 contribution form not disabled by default
### blockers
* general questions about Vue

## Ulf
* emotions model import
* one attribute, which does not work with neo4j-graphql-js
* new possibilities with neode
* need to decouple graphql from models
* organisations and emotions import https://github.com/Human-Connection/Human-Connection/pull/944 https://github.com/Human-Connection/Human-Connection/pull/950 :thumbs_up:

### plans
* make a detailed schema of the issues to bring up to neo4j-grahql-js and hope to contribute
* finish data import(pair with Matt?)
* important to import everything we can, even if we can’t display it yet
* make graphic of current state of software, display systems we have in place, where we are going(roadmap), useful for being able to make decisions
* implementing things without planning brings issues down the line
* document as retrospective on way out, analysis of HumanConnection, what’s going well, or not, to give a chance to address, discuss, give feedback

### blockers
* neo4j-graphql-js
* what is happening(plan) for the migration to nitro
* user recruiting, etc…
* NO PLAN!!!??
* struggling with motivation since we don’t seem to be learning from past iterations
* no detailed planning

## Mike
* `PR` opened on `VueJS Mob Saturdays at 3pm UTC` https://github.com/Human-Connection/Human-Connection/issues/760
* [Feature] Author (self) + last active in Create Post #760
* on currentUser being displayed on ContributionForm, `CreatePost`
* last active(?) it is in the alpha, but there is no ticket for it, should we add it to nitro? Nitro enhancements?

### plans
* organize pairing session before the Mob

## how can we get to production for nitro
* Ulf: we need to finish the data import first, it’s ok to have data, which does not have UI feature functionality, but we need consistent modeling between alpha and nitro
* emotions modeling which is ideal is not supported by neo4j-graphql-js