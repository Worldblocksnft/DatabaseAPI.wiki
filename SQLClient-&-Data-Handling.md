The API features a number of methods for handling data. \

***

**Instantiating the SQL Client** \
_It is recommended to make the SQL client a global variable, so it only needs to be instantiated once._
```java
SQLClient sqlClient = new SqlClient(bukkit plugin, ip, port, dbName, user, pass);
```
**Creating a table** 
```java
//This creates a table with 2 columns called example, with a UUID datatype, and a JSON datatype.
this.sqlClient.createTable(
      "example",
      new PostgresColumn("uuid", PostgresType.UUID),
      new PostgresColumn("data", PostgresType.JSON)
);
```