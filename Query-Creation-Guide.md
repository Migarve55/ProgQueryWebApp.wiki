# Introduction

This is a feature that not many users will use since it needs I high understanding of the data model.

## Access rules

A query can be public or private.
Private queries can be shared among other users, however, they can only see them, you are the only one who can edit them.
Currently, there is no way to remove read access to a query once conceded to a user. This is not permanent.

## Return values

The information a query returns changes how it is represented in the report.

There are three ways to represent the error:

- Custom message: you decide what to return. Just return a msg.
- File error: the problem is located in one file: return just the file.
- Normal error: return the file, line, and column. This works for errors that can appear multiple times in a single file.

Note: if the msg is present in the return, it will ignore the other fields.

Some examples for the return statements:

Will formated as "{msg}"
> RETURN 'Custom message' as msg

Will formated as "{file}"
> RETURN enclosingCU.fileName as file, 'File level error' as msg

Will formated as "{file} ({line},{column})"
> RETURN method.lineNumber as line, method.column as column, enclosingCU.fileName as file
