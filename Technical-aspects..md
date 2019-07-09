This document aims to describe the inner workings of this project.

## You can describe three layers:

From front-end to back-end:

### Spring boot layer

This is simply a presentation layer.

### Analyzer layer

This middleware layer is used by the Spring services to analyze a program in a different thread:

The idea is to launch a thread that does the following four steps:

1. Prepare the environment
2. Compile using ProgQuery
3. Create the report
4. Clean the environment

This can take up to several minutes, so it cannot be handled by a simple HTTP request.
This whole layer is based around the [Future Task](https://docs.oracle.com/javase/7/docs/api/java/util/concurrent/FutureTask.html) class in java.
Each analysis option is a different implementation of the [Callable](https://docs.oracle.com/javase/7/docs/api/java/util/concurrent/Callable.html) Java interface, which is plugged to the task and the executed in a thread pool.

### ProgQuery plugin layer

This layer was not implemented by me. This is just a java compilation plugin. For more info of how it works, go to the following [repository](https://github.com/OscarRodriguezPrieto/ProgQuery).
