#Introduction
sqlpp11 is a library mainly for constructing queries and interpreting results. It does not know how to talk to a database on its own. It needs database connectors for that. Depending on the database you want to use, you can use an existing connector (e.g. [MySQL](https://github.com/rbock/sqlpp11-connector-mysql) or [sqlite3](https://github.com/rbock/sqlpp11-connector-sqlite3)) or you have to write your own connector.

The api is documented [here](https://github.com/rbock/sqlpp11/blob/master/database_api/api.h).