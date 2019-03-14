# Introducing GraphQL
TOC
1. What is GraphQL?
2. Concepts
3. Building blocks
4. GraphQL Operations
5. GraphQL VS REST

# What is GraphQL?
it's query language for your API.
Developed by Facebook for internal use in 2012, but was release to the public in 2015. And in Nov 7, 2018 it was moved from Facebook to the GraphQL foundation.

# Concepts
An API defines how a client can load from a server.

Instead of having multiple "dumb" endpoints, GraphQL only has one "smart" endpoint that take in complex queries and then massage the output into whatever shape the client requires. This is exactly how Airbnb uses GraphQL: `UI-driven data fetching`.
GraphQL, unlike REST, is client-centered. It doesn't dictate the data (amount and type) that the client should receive, but rather lets the client choose the data it requires. (This is called `Declarative data fetching`)
 This is more difficult with a RESTful architecture because the backend defines what data is available for each resource on each URL, while the frontend always has to request all the information in a resource, even if only a part of it is needed.

In practice, a GraphQL API is organized into 3 main building blocks: `schema`, `queries` and `resolvers`.

# Misconceptions
- GraphQL is NOT a query language for databases.
An API provides an interface for an application to fetch data from a server, where that data is stored in a database.

# Queries
In a blogging application, we'd like to render titles for posts, and the last three followers of those users.
In REST, there are three endpoints:
```javascript
  > user data: `users/<id>`
  > user posts:  `users/<id>/posts`
  > user followers: `users/<id>/followers`
```

Here, we'd be making three round trips to the server! What's more, we'd be returning all the fields of a user, post and a follower.
But with GraphQL, we'll only make one request and then aggregate the results, like so:
```graphql
query {
  User(id: 1) {
    name
    posts {
      title
    }
    followers(last: 3) {
      name
    }
  }
}
```

This is one of the benefits of GraphQL: no over-fetching or under-fetching.
Another benefit would be: schema and type system.

## Schema
GraphQL uses a strong type system to define the _schema_ of an API. The syntax for writing GraphQL schema is called `Schema Definition Language`(SDL)

## Resolvers
A function on a GraphQL server that's responsible for fetching data for a specific field.


# GraphQL Operations
query - read

mutation - write

subscription - continuous read

### Development Environment
1. GraphQL IDE
2. Graphiql - an in-browser GraphQL IDE (comes bundled with the GraphQL gem)


## Nutshell, steps to use a GraphQL API
1. Define your types and the appropriate queries and mutations for them.
2. Implement functions called resolvers to handle these types and their fields.

## Tutorials
[howtographql](https://www.howtographql.com/basics/0-introduction/)

[graphql-ruby](https://graphql-ruby.org/guides)
