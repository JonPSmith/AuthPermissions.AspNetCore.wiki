This document tells you how the AuthP's sharding feature works internally, updated to AuthP version 6 and above. You don't need to read this to create a sharding multi-tenant application, but knowing how sharding works inside might help you build a better app.

## Simple summary of how the correct database is found

Once you add the `SetupMultiTenantSharding` method to the registering of the AuthP, then you are some from of sharding multi-tenant application. At this point (irrespective of whether its [hybrid or sharding-only](https://github.com/JonPSmith/AuthPermissions.AspNetCore/wiki/Sharding-explained)) accessing a tenant's data is a lot more complex over the default "all tenants share one database" approach.

The "all tenants share one database" approach uses a connection string that provides all the information to access a database. But a sharding multi-tenant app needs to dynamically create a connection string to get the a) the correct database server, and b) the correct database on that database server. This creates the complete connection string by combining the two parts:

1. Get the database **server** from the appsettings file (See note later about using Azure databases)
2. Get the database **name** from the sharding entries.

A user linked to a tenant will have the index to get ????????????????????????????   

The combined connection string is then injected to the tenant's DbContext and uses EF Core's `Database.SetConnectionString(string connectionString)` to set the 
    