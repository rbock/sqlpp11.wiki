# Introduction
_This page explains static select statements. If you want to learn about constructing select statements at runtime, you should still read this page first and then move on to [dynamic select statements](DynamicSelect)._

Lets assume we have a table representing

```SQL
CREATE TABLE foo (
    id bigint,
    name varchar(50),
    hasFun bool
);
```
(This is SQL for brevity, not C++, see [here](Tables) for details on how to define types representing the tables and columns you want to work with)

Lets also assume we have an object `db` representing a connection to your [database](./Database).

# A Basic example
This shows how you can select some data from table and iterate over the results:
```C++
for (const auto& row : db.run(select(foo.name, foo.hasFun)
                              .from(foo)
                              .where(foo.id > 17 and foo.name.like("%bar%"))))
{
    if (row.name.is_null())
        std::cerr << "name is null, will convert to empty string" << std::endl;
    std::string name = row.name;   // string-like fields are implicitly convertible to string
    bool hasFun = row.hasFun;          // bool fields are implicitly convertible to bool
}
```
So, what's happening here? Lets ignore the gory details for a moment. Well, there is a select statement.
```C++
select(foo.name, foo.hasFun)
.from(foo)
.where(foo.id > 17 and foo.name.like("%bar%"))
```
It selects two columns `name` and `hasFun` from table `foo` for rows which match the criteria given in the where condition. That's about as close to _real_ SQL as it can get...

The select expression is fed into the `run()` method of the connection object `db`. This method sends the select statement to the database and returns an object representing the results. In the case of select statements, the result object represents zero or more rows.

One way of accessing the rows is to iterate over them in a range-based for loop.

```C++
for (const auto& row : ...)
```
Ok, so the variable row is an object that represents a single result row. You really want to use `auto` here, because you don't want to write down the actual type. Trust me. But the wonderful thing about the `row` object is that it has appropriately named and typed members representing the columns you selected. This is one of the utterly cool parts of this library.

# The Select Statement
## Select Flags And Columns
## From
## Where
## Group By
## Having
## Order By
## Limit
## Offset

# Running The Statement
Includes compile time check if this query is valid for the connection object.

# Accessing The Results
## Range-based For Loops
## Function-based Access
