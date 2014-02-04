# Introduction
Database NULL is a strange beast. It can be compared to anything but that comparison never returns true. It also never returns false, it returns NULL. Even

```SQL
NULL != NULL    -> NULL
NULL = NULL     -> NULL
```

A value like that would be pretty unusual in C++. Especially since fields in a result could be either a decent value or NULL. And this can change from result row to result row.

Also, in `where` or `having` conditions, you have to change the expression (not just parameters) if you want to NULL instead of a value:

```SQL
a = 7
a IS NULL
```

# The Usual SQL Behaviour
You can have the SQL NULL feeling with sqlpp11. If you want to. Like this

```C++
for (const auto& row : db.run(select(tab.alpha).from(tab)))
{
   int a = row.alpha; // an assert will fail if row.alpha is NULL, similar to boost::optional
}
```

Similarly, you can create queries like this:

```C++
auto s = dynamic_select(db, all_of(tab)).from(tab).dynamic_where();
if (i_do_have_a_decent_value_of_alpha)
  s.add_where(tab.alpha == alpha);
else
  s.add_where(tab.alpha.is_null());
```

Same with insert or update:

```C++
auto i = dynamic_insert_into(db, tab).dynamic_set(tab.beta = "hello");
if (i_do_have_a_decent_value_of_alpha)
  s.add_set(tab.alpha = alpha);
else
  s.add_where(tab.alpha = sqlpp::null);
```

# Alternative behaviour
Sometimes, there is no real need (other than technical needs in the database) to differentiate between 0 and NULL or between "" and NULL, e.g.

* A column `A` is a foreign key to an auto-incremented id in another table and you know for a fact that there is no id 0. Then the database `requires` to use NULL to express that `A` does not point to anything. But the value 0 would carry the same information.
* A column `B` represents some user input and you don't require to differentiate between the user entering and empty string or nothing at all. It might be better for database performance or storage to store NULL, but in your application you would not want to deal with this technicality in the complex way as shown above.

sqlpp11 offers two methods to help you dealing with NULL values:

## .nit()
Fields have a member function `.nit()`. nit stands for **N**ULL **I**s **T**rivial.

```C++
for (const auto& row : db.run(select(tab.alpha).from(tab)))
{
   int a = row.alpha.nit(); // a will be 0 if row.alpha is NULL
}
```

## tin()
`tin()` is a free function that can be used with `std::string` and build-in types like `int` or `float` or `bool`. `tin` stands for **T**rivial **I**s **N**ULL. It is used in combination with `operator==()`, `operator!=()` and `operator=()`. These operators will behave the way they should, e.g.

```C++
select(all_of(tab)).from(tab).where(tab.alpha == sqlpp::tin(a));
```

This will evaluate to 

```SQL
SELECT tab.* FROM tab WHERE alpha = 7;
-- OR
SELECT tab.* FROM tab WHERE alpha IS NULL;
```

Similar with insert:

```C++
insert_into(tab).set(tab.alpha = sqlpp::tin(a));
```

This will evaluate to 

```SQL
INSERT INTO tab (alpha) VALUES(7);
-- OR
INSERT INTO tab (alpha) VALUES(NULL);
```

_sqlpp11 might offer a way to specify that the call to .nit() is implied in the conversion operator, if the developer wants that. Whether that will be a per-statement or a per connection decision still has to be decided. _