From AuthP version 6 and above you have the opportunity to select how the tenant's data. In the [[Sharding explained]] document explains the two modes, hybrid or sharding-only, and information to help you to select the mode that works for your project. This document then tells you:

1. How to select a mode
2. The changes the mode makes to your app
3. What is the result of being this mode?

Here is a list of what they do, and want is the result of being in each mode.

## Hybrid mode

### 1. How to select the hybrid mode?

When you add the `SetupMultiTenantSharding` method to the AuthP you must provide a new `ShardingEntryOptions` with its `hybridmode` ctor parameter to `true` as shown below. 

```c#
   .SetupMultiTenantSharding(new ShardingEntryOptions(true))
```

_NOTE: See the [Example6's Program](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/Example6.MvcWebApp.Sharding/Program.cs) for a multi-tenant app using hybrid mode._

### 2. The changes that hybrid mode makes to your app

- The "DefaultConnection" connection string, which provides the database use by AuthP's to hold its data, is shown in the list of connection strings available to add sharing tenants.
- On the first deployment of your multi-tenant application to a new web server, then a default sharding entry (see the [[How AuthP handles sharding]] document on sharding entries are) is added to the sharding entries and linked to the "DefaultConnection" connection string. This default sharding entry allows you immediately add sharing tenants to the database defined by the "DefaultConnection" connection string.

### 3. What is the result of being in Hybrid mode?

When in hybrid mode the first deployment the application sets up connection strings and a sharding entry that allows a new shared tenant without need to manually set up a sharding entry. This also me to create a example of using sharding in the AuthP repo called [Example6](https://github.com/JonPSmith/AuthPermissions.AspNetCore/tree/main/Example6.MvcWebApp.Sharding), which you can run to try it out, including demo users and tenants via AuthP's [Bulk load](https://github.com/JonPSmith/AuthPermissions.AspNetCore/wiki/Bulk-Load-admin) feature.

## Sharding-Only mode

### 1. How to select the sharding-only mode?

The `SetupMultiTenantSharding` method will default to sharding-only mode. 

```c#
   .SetupMultiTenantSharding()
```

_NOTE: See the [Example7's Program](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/Example7.MvcWebApp.ShardingOnly/Program.cs) for a multi-tenant app using sharding-only mode._

### 2. The changes that sharding-only mode makes to your app

- The "DefaultConnection" connection string is not listed in the connection strings available to add sharing tenants, **unless** the "DefaultConnection" connection string is the only connection string. This useful because:
   - If you add connection strings linked to different servers, they are shown and the "DefaultConnection" connection string isn't (see Example7's [appsettings.json file](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/Example7.MvcWebApp.ShardingOnly/appsettings.json).
    - But only want one server, found by the "DefaultConnection" connection string, then this will work without providing any other connection strings.
- On the first deployment of your multi-tenant application to a new web server the list of sharding entries is empty. 

### 3. What is the result of being in Sharding-Only mode?

Because you have sharding-only tenants and the [[Shard-only tenant service]] its very easy to create / delete tenants. Therefore its better to NOT have pre-configured like the hybrid mode and on first deployment the application. This means you application starts there will no tenants orsharding entries (see the [[How AuthP handles sharding]] document for sharding entries), but it is very simple to add a new tenant.

# Additional resources

- [[Multi tenant explained]]
- [[Sharding explained]]
- [[How AuthP handles sharding]]
- [[Shard-only tenant service]]
