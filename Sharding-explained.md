AuthP's multi-tenant uses the enum [TenantTypes](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/AuthPermissions.BaseCode/SetupCode/TenantTypes.cs) to define what type of multi-tenant you want to use. By default all the tenant's data is stored in one database, with a `DataKey` to select each tenant's data. See [Multi-tenant explained](https://github.com/JonPSmith/AuthPermissions.AspNetCore/wiki/Multi-tenant-explained) documentation for an overview of the multi-tenant options.

But if you add the `SetupMultiTenantSharding` method to your registering of the AuthP code, then an extra `TenantTypes` called `AddSharding` is added, which adds the **extra** ability for a tenant to store its data in its own database. This means that you have two ways to build your multi-tenant app:

![TwoWaysAuthPHandlesSharding](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/dev/docs/images/TwoWaysAuthPHandlesSharding.png)

This means that when the `AddSharding` enum is added, then for each HTTP request from a _tenant user_ (i.e. a user that is linked to a specific tenant) the multi-tenant code must select a database so that they can access the tenant's data.

Because the _sharding-only_ approach is a popular choice, the AuthP version 6 provides various features / services to help developers who want to build a _sharding-only_ 
