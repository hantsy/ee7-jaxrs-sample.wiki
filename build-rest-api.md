#Create RESTful APIs

In Java EE 7, Jaxrs is the standard specification for building RESTful API. In Jaxrs 2.0, a new Client API was introduced which it is easy to consume RESTful API, also provided an approach to test RESTful API.

What is REST? Please read [the dessertion from doctor Roy Thomas Fielding](https://www.ics.uci.edu/~fielding/pubs/dissertation/top.htm).

## Overview of API design

There are much debate between **Contrat First** or **Code First** when you design APIs. I do not want to express which is right. But use either of the approaches, you have to have a hight level plan for your APIs.

For the operations of blog posts, you should provide APIs for:

1. create new post.
2. update existing post.
3. query posts by inputing keyword.

|Uri|Http Method|Request|Response|Description|
|---|---|---|---|---|
|/posts|GET||200, [{'id':1, 'title'},{}]|Get all posts|
|/posts|POST|{'title':'test title','content':'test content'}|201|Create a new post|
|/posts/{id}|GET||200, {'id':1, 'title'}|Get a post by id|
|/posts/{id}|PUT|{'title':'test title','content':'test content'}|204|Update a post|
|/posts/{id}|DELETE||204|Delete a post|