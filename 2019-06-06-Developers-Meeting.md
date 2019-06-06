Human Community Meeting
=======================

## Robert

* found a much better solution for filtering by followed users
* updates on what has been working on(pain points)
* June 20th online Neo4j meeting CEST 5:30pm

## Alex

* Pairing with Wolle, understand vue better, dynamic load (?)
* questions for the group about dynamic loading
* talked to Martin about employment July 1st

## Ulf

* tried import(problems, lots)- cannot import all data, data structure way too complex to use a single/db constraints
* working for a day or so on how to separate graphql from database model in hopes of ditching neo4j-graphql-js, which gives lots of headaches and functionality
* need to decide as a team whether it’s worth it or not
* graphql layer between database and server
* would like to have an ORM
* graphql and neo4j is non-compatible(?)
* graphql is asynchronous, neo4j is not

## Wolle

* pairing session with Alex, successful :)
* started creating issues for Create Post functionality
* planning to make more issues!!

## Matt

* very happy to be full-time!!!!
* yesterday was a bit difficult
* too much time working on one issue
* let’s talk about how to avoid frustration?
* About the strategy for avoiding location.reload()
* Wolle and I were looking for issues
* hover effect user profile image
* would like to work on issues blocking us from going to production
* working on the delete user account(?)
* refactor out the pages post query
* found the source of the weird toast error, deletePostCallback being called…
* why won’t someone merge https://github.com/Human-Connection/Human-Connection/pull/732


### discussion on neo4j-graphql-js
* Wolle: maybe delays deploy to production by a month
* Matt: will it actually block the deploy
* Robert: it shouldn’t, no… let’s do incrementally
* Ulf: would most likely cause problems down the line, will spend some time investigating and report… problems with data model!

### How to userprofile tab
* Robert: how to filter to see the shouted posts, etc…
* can remove filterBubble all together
* can filter for nested attributes
* relationships
* Ulf, this approach will be very non-performant
* Robert: it might not be beautiful, but it is a solution and it will help Alex finish his PR
