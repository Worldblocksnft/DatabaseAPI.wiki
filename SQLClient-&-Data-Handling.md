The API features a number of methods for handling data.

***

**Instantiating the SQL Client** \
_It is recommended to make the SQL client a global variable, so it only needs to be instantiated once._
```java
SQLClient sqlClient = new SqlClient(bukkit plugin, ip, port, dbName, user, pass);
```
**Creating a table** 
```java
//The FIRST column entered here is always the primary key of the table.
//This creates a table with 2 columns called example, with a UUID datatype, and a JSON datatype.
//The builder for this statement has a dupe check, feel free to call this on plugin boot to ensure table creation.
this.sqlClient.createTable(
      "example",
      new PostgresColumn("uuid", PostgresType.UUID),
      new PostgresColumn("data", PostgresType.JSON)
);
```
**Inserting Data (No Key Exists)**
```java
sqlClient.insertData(
      "example",
      new PostgresData("uuid", UUID.randomUUID())
);
```
**Checking if a Key Exists In A Column**
```java
sqlClient.keyExists("table name", "column id", "column value to check");
```
**Updating Data (Key Does Exist)**
```java
sqlClient.updateData("primary key table name", 
                     "primary key data value", 
                     "table name", 
                     new PostgresData(key, data), 
                     new PostgresData(key, data));
```