AuthP's multi-tenant uses the enum [TenantTypes](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/AuthPermissions.BaseCode/SetupCode/TenantTypes.cs) to define what type of multi-tenant you want to use. By default all the tenant's data is stored in one database, with a `DataKey` to select each tenant's data. See [Multi-tenant explained](https://github.com/JonPSmith/AuthPermissions.AspNetCore/wiki/Multi-tenant-explained) documentation for an overview of the multi-tenant options.

But if you add the `SetupMultiTenantSharding` method to your registering of the AuthP code, then an extra `TenantTypes` called `AddSharding` is added, which adds the **extra** ability for a tenant to store its data in its own database. This means that you have two ways to build your multi-tenant app:

![TwoWaysAuthPHandlesSharding](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/docs/images/TwoWaysAuthPHandlesSharding.png)

This means that when the `AddSharding` enum is added, then for each HTTP request from a _tenant user_ (i.e. a user that is linked to a specific tenant) the multi-tenant code must select a database so that they can access the tenant's data. The AuthP does this via two parts

### 1. Getting the database **server** from the connection strings

Anyone that uses ASP.NET Core will know that the appsettings.json file contains a `ConnectionStrings` section that holds connection strings. These connection strings usually everything you about a database (database name, server name, authentication, etc.) you want to use. But for AuthP sharding code uses the connection strings to access the server name, authentication, etc. but it will add the database name. 

If you look at [Example6's appsettings.json](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/Example6.MvcWebApp.Sharding/appsettings.json) you will see that the first connection string (called "DefaultConnection") has the normal format, i.e with the database name included, but the other connection string don't have a database part, which means only defines the server. 

So, how do we get the database name? See below.

### 2. Getting the database **name** from the sharding entries.

AuthP holds a list of the entries (known as _sharding entries_) that provides the data needed to create a complete connection string. Each sharding entry contains

| Name              | Value |
| ----------------- | ------------- |
| `DatabaseName`    | The name of the database |
| `ConnectionName`  | The name of the connection string defining the server  |
| `DatabaseType`    | The EF Core's short name (e.g. SqlServer) of the database type to use |
| `Name`            | This is the unique key to this entry |     

So the AuthP tenant user (`AuthUser` class) is linked to the AuthP's `Tenant` class which hold the `Name` of the sharding entry to use to obtain a complete connection string 


Because the _sharding-only_ approach is a popular choice, the AuthP version 6 provides various features / services to help developers who want to build a _sharding-only_ 
