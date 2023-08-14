Since AuthP version 6 when you set the AuthPermissionsOptions's `TenantType` and added `SetupMultiTenantSharding` method to register that the multi-tenant is using sharding, then the `SetupMultiTenantSharding` will register a called [IGetSetShardingEntries](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/AuthPermissions.AspNetCore/ShardingServices/IGetSetShardingEntries.cs) that provides ways to read / change the sharding entries, and other support methods. The typical things you might to do are:

- Managing the sharding entries 
- Reading the connection string names
- List the databases and their tenants

## Managing sharding entries

The `GetAllShardingEntries` method reads the information in the sharding entries. This is used internally but is also useful for the admin user to see what the sharding entries. The screenshot below comes from  `Example6.MvcWebApp.Sharding` web application. If you log in as an application admin user and click the Auth Admin -> List database info. 

![List sharding entries](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/docs/images/ListDatabaseInformation.png)

The code for these can be found in the `ShardingController` class of Example6 and Example7

### b) Methods to add, update, and remove a sharding entry 

These are simple to understand. They alter the sharding entries containing all the sharding entries.

- `AddNewShardingEntry(info)` - Adds a new sharding entry to the sharding entries.
- `UpdateShardingEntry(info)` - Updates the sharding entry with the given `Name`.
- `RemoveShardingEntry(name)` - Removes the sharding entry with the given `Name`.

##  Reading the connection string names

When to create a sharding tenant, then you need to get the connection strings that provide access to the database server to use - see this example of [creating a new tenant](https://github.com/JonPSmith/AuthPermissions.AspNetCore/wiki/Extra-help-for-shading-only-apps#create-a-new-shard-only-tenant). The `IGetSetShardingEntries` service provides a method called `GetConnectionStringNames`, which have one connection string (one single server), or many connection strings if you have multiple database servers.

_NOTE: The _mode_ (hybrid or sharding-only) you will affect what connection string names are shown - see [this section about modes](https://github.com/JonPSmith/AuthPermissions.AspNetCore/wiki/Configuring-sharding#4-select-which-mode-you-want-to-use) for more detail._

## List the databases and their tenants

In a hybrid multi-tenant application databases can have multiple tenants in one database. This means that a list of sharding entries doesn't provide all the information you need when changing sharding entries. Therefore the `IGetSetShardingEntries` service provides a method called `GetDatabaseInfoNamesWithTenantNamesAsync` which shows each sharding with a list of tenants in each database.

_NOTE: This method isn't very useful if you using the _sharding-only_ mode, because each sharding entry has one database, so the "list sharding entries" is a better list._ 

# Additional resources

- [[Sharding explained]]
- [[How AuthP handles sharding]]
- [[Configuring sharding]]
