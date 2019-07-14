# Query related problems

## I can not create a query

Most likely the name is not correct.

Name your queries like a Java package, for instance:

* test.query
* TEST.query_1
* Test.query.example_3

As a counterexample, these queries are not correct:

* test..query
* .test
* test%.qury

# Project analyzing related problems

## My project is not compiling

So far there are two ways to compile a program:

* Java: this works only for very simple projects.
* Maven: this is the best one since Maven is in charge of the dependencies. 

I highly recommend the second option, it works most times, whereas the java one will not work if a complex classpath is required.

# Result related problems

## Why does the message "The query was deleted by the user, there is no description available" appear?

If the creator of a query deletes a query, the description of that query is no longer available.

## My line and column field do not appear

This happens with the java compilation option, mainly because of the classpath.
Try using the maven option.

Also, try checking the return expression.