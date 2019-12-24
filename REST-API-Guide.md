This web page has a REST API that follows the RFC 6750 standard.

This is a quick user guide.

# Login

Post to `/api/login` your username and password and you will get a header with the token in the form of:

`authorization: Bearer TOKEN`

The TOKEN is a 212 alphanumeric code. It lasts for 30 minutes.
All your queries should have that header.

# Query interface

* `GET /api/query`: lists all public queries
* `GET /api/query?userId={userId}`: list all queries of the user that you can see.
* `GET /api/query/{id}`: get a spefific query

Note: if you are able to see a query, this does not mean that you can edit it.
Only the owner of a query can modify it. 
You can see a query if either you are the owner, it is public, or it is private but the 
creator has shared it with you.

* `POST /api/query`: add a query, returns the new added query

```
{
    name: "name",
    description: "description",
    query: "query",
    isPublic : true,
    shared: ["user1@email.com", "user2@email.com"]
}
```

* `PUT /api/query`: modify a query, returns the updated query

```
{
    description: "description",
    query: "query",
    isPublic : true,
    shared: ["user1@email.com", "user2@email.com"]
}
```

* `DELETE /api/query/{id}`: delete a query

# Program interface

* `GET /api/program`: lists all your programs
* `GET /api/program/{id}`: get a spefific program
* `POST /api/program`: upload a new program. It does not analyze it.

```
{
    url: "https://github.com/user/repoName.git",
    compOpt: "maven/java", //Optional, defaults to maven
    args: "..." //Optional
}
```

* `DELETE /api/program/{id}`: delete a program

# Result interface

* `GET /api/result`: lists all your results
* `GET /api/result?programId={programId}`: get all the results from a program
* `GET /api/result/{id}`: get a spefific result
* `POST /api/result`: analyze a program an create a result

```
{
    program: "programId",
    queries: ["queryId1", "queryId2", ..., "queryIdn"]
}
```

* `DELETE /api/result/{id}`: delete a result