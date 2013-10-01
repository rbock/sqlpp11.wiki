Needs to be written, but here is an appetizer from the README:

```
for (const auto& row : db.run(select(foo.name, foo.hasFun)
                              .from(foo)
                              .where(foo.id > 17 and foo.name.like("%bar%"))))
{
    if (row.name.is_null())
        std::cerr << "name is null, will convert to empty string" << std::endl;
    std::string name = row.name;   // string-like fields are implicitly convertible to string
    bool hasFun = hasFun;          // bool fields are implicitly convertible to bool
}
```