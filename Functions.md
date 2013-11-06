sqlpp11 offers equivalents for quite a few SQL functions. It also has some additional functions to make the developer's life easier, see [Misc Functions](#Misc-Functions).

If functions can be used as select columns, the column's name is the name of the function. You can use `.as()` of course to give it another name, see [Select](Select).

# Member Functions
## in
## not_in
see also value_list
## is_null
## like

= Aggregate Functions =
The following aggregate functions are supported
  * avg
  * count
  * max
  * min
  * sum

For example:
```C++
for (const auto& row : db.run(select(tab.name, avg(tab.value))
                             .from(tab)
                             .where(tab.id > 17)
                             .group_by(tab.name)))
{
   std::cerr <<  row.name << ": " << row.avg << std::endl;
}
```

# Text Functions
## concat
Just use the + operator :-)

# Sub-Query Functions
## exists
##any
##some

# Misc Functions
## value
## verbatim
## flatten
