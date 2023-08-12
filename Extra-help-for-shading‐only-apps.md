The version 6 of AuthP was designed to make it easier to code a multi-tenant application where each tenant is stored in their own database - referred to as _sharding-only_ (see [[Sharding explained]] for about sharding-only). The new features are:

- The ability to define a sharding-only mode - see [Configuring sharding > sharding-only mode](https://github.com/JonPSmith/AuthPermissions.AspNetCore/wiki/Configuring-sharding#sharding-only-mode)
- The [[Sign up for a new tenant, with versioning]] now works with sharding-only mode. See the "Sign up" [DemoShardOnlyGetDatabaseForNewTenant](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/AuthPermissions.SupportCode/DemoShardOnlyGetDatabaseForNewTenant.cs) for more information.
- A [`IShardingOnlyTenantAddRemove`](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/AuthPermissions.AspNetCore/ShardingServices/IShardingOnlyTenantAddRemove.cs)

Of all these its the last one, `IShardingOnlyTenantAddRemove`, that will be covered 