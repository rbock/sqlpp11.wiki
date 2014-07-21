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

# Obtaining potential NULL values from a select
First of all, each result column has a `.is_null()` method. So you can check whether a value is NULL. That is the easy part.

But then there are several schools of thought, when it comes to interpreting potential NULL values returned from a select statement, e.g.

   * Accessing the value of NULL should be prevented by `assert`
   * Accessing the value of NULL should be prevented by an exception
   * Accessing the value of NULL should return the trivial value of the type of the column, e.g. `""` for string-like values or `0` for numbers

sqlpp11 supports these through settings in the connector library or in the column types.

By declaring a combination like the following in the connection class, you can control the behaviour.

```C++
struct _tags
{
   // Do not assume that NULL represents the trivial value
   using _null_result_is_trivial_value = std::false_type;

   // Use assert instead of an exception when a NULL value is accessed
   using _assert_result_validity = std::true_type;
};
```

The default for both tags is `false`, meaning that an exception is thrown when a NULL value is accessed.

Alternatively, you can also define a tag in the column like this:

```C++
struct _column_type
{
   using _can_be_null = std::true_type;
   using _trivial_value_is_null = std::true_type;
};
```
The second tag indicates that NULL is to be interpreted as the trivial value for this column.


## Alternatives:
One often discussed alternative would be boost::optional or (in the future) std::optional. There are two drawbacks (correct me if I am wrong, please):

   * `optional` cannot be used for binding result values because it is unclear whether there already is a value to bind to
   * `optional` requires the call of `value()` or `value_or()` which adds a lot of clutter, especially if you are in a situation where you do not need to distinguish between NULL and the trivial value.

# Handling NULL in statements
When adding potential NULL values to a statement, you have two options:

## Manually
```C++
auto s = dynamic_select(db, all_of(tab)).from(tab).dynamic_where();
if (i_do_have_a_decent_value_of_alpha)
  s.add_where(tab.alpha == alpha);
else
  s.add_where(tab.alpha.is_null());
```

## tvin()
`tvin()` is a free function that can be used with `std::string` and build-in types like `int` or `float` or `bool`. `tvin` stands for Trivial Value Is NULL. It is used in combination with `operator==()`, `operator!=()` and `operator=()`. These operators will behave the way they should, e.g.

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
insert_into(tab).set(tab.alpha = sqlpp::tvin(a));
```

This will evaluate to 

```SQL
INSERT INTO tab (alpha) VALUES(7);
-- OR
INSERT INTO tab (alpha) VALUES(NULL);
```

_`optional` might very well replace `tvin` some day._

## Using Column Type
Like to accessing values in select results, setting values can be controlled via the column type:

```C++
struct _column_type
{
   using _trivial_value_is_null = std::true_type;
};
```
With this tag, you do not need to use `tvin()` for operators `=`, `==`, `!=`. It is used automatically. It translates operator `!` into `IS NULL`.

**Hint**: Please be aware that neither tvin nor _trivial_value_is_null work with parameters in prepared statements.