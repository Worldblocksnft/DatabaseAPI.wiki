This page covers details about how the playerdata handler works in the Database API. \
First, you have to instantiate the playerdata handler, preferably make this a global var in the main class. 
```java
//SQL Client which auto-reconnects, takes Bukkit plugin info & Postgres data.
SqlClient sqlClient = new SqlClient([plugin], 
                                    [database ip], 
                                    [int port], 
                                    [database name], 
                                    [database username], 
                                    [database password]);

//Caches values associated with players UUID.
PlayerDataHandler handler = new PlayerDataHandler(sqlClient, 
                                                  [string table name for player data]);
``` 
Then, we have a few options for player data. You can store text values, or you can fetch them. It is recommended to store data in the .json format. 
```java
//Fetching Data (Obtains from a database if doesn't exist)
Object o = handler.getCachedData([uuid / player]).getData("key");

//Setting & Updating Data (Automatically Synced to Postgres)
handler.addValueToPlayer([uuid / player], [string key], [object value]);
```
Something we've also added, is the ability to make data automatically poll from the database at a set interval. Mainly used for multi-server games.
```java
//Should be set once on players joining, each call of the method starts a new update task and may lead to db strain.
handler.getCachedData([uuid / player]).setUpdating([org.bukkit.plugin.java.JavaPlugin plugin], 
                                                   [SqlClient client], 
                                                   [string table], 
                                                   [int period]);
``` 