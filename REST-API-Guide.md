This web page has a REST API that follows the RFC 6750 standard.

This is a quick user guide.

# Login

Post to `/api/login` your username and password and you will get a header with the token in the form of:

`authorization: Bearer TOKEN`

The TOKEN is a 212 alphanumeric code. It lasts for 30 minutes.
All your queries should have that header.

# Query RESTFUL interface

* `GET /api/query`: lists all your queries
* `GET /api/query/{id}`: get a spefific query
* `POST /api/query`: add a query, returns the new added query
* `PUT /api/query`: modify a query, returns the updated query
* `DELETE /api/query/{id}`: delete a query

# Program interface

* `GET /api/program`: lists all your programs
* `GET /api/program/{id}`: get a spefific program
* `DELETE /api/program/{id}`: delete a program

# Result interface

* `GET /api/result`: lists all your results
* `GET /api/result/{id}`: get a spefific result
* `DELETE /api/result/{id}`: delete a result

# Analyzer interface

* `GET /api/analyze`: analyze a git hub repository