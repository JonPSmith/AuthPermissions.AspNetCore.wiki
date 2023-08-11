From AuthP version 6 and above the `SetupMultiTenantSharding` extension method optionally takes in a [`ShardingEntryOptions`](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/AuthPermissions.AspNetCore/ShardingServices/ShardingEntryOptions.cs) class via its `defaultShardingEntry` property. The `ShardingEntryOptions` class has a boolean property called `hybridMode` in its construction that allows you select **Hybrid mode** via a `true`, or **Sharding-Only** mode  if `false`. 

If the `SetupMultiTenantSharding`,s `defaultShardingEntry` is null, then it create a sets the `hybridMode` to `false`, thus selecting sharding-only mode (See [Example7's Program class](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/Example7.MvcWebApp.ShardingOnly/Program.cs). If you want to select hybrid mode, then you need to provide a new `ShardingEntryOptions` with the `hybridMode` to `true` in the constructor.

# What do the hybrid and sharding-only mode do? 

Here is a list of what they do, and want is the result of being in each mode.

## Hybrid selected (hybridMode == true)

- The "DefaultConnection" connection string, which provides the database use by AuthP's to hold its data, is shown in the list of connection strings available to add sharing tenants.
- On the first deployment of your multi-tenant application to a new web server, then a default sharding entry (see the [[How AuthP handles sharding]] document on sharding entries are) is added to the sharding entries and linked to the "DefaultConnection" connection string. This default sharding entry allows you immediately add sharing tenants to the database defined by the "DefaultConnection" connection string.

### What is the result of being in Hybrid mode?

When in hybrid mode the first deployment the application sets up connection strings and a sharding entry that allows a new shared tenant without need to manually set up a sharding entry. This also me to create a example of using sharding in the AuthP repo called [Example6](https://github.com/JonPSmith/AuthPermissions.AspNetCore/tree/main/Example6.MvcWebApp.Sharding), which you can run to try it out, including demo users and tenants via AuthP's [Bulk load](https://github.com/JonPSmith/AuthPermissions.AspNetCore/wiki/Bulk-Load-admin) feature.

## Sharding-Only selected (hybridMode == false)

- The "DefaultConnection" connection string is not listed in the connection strings available to add sharing tenants, **unless** the "DefaultConnection" connection string is the only connection string. This useful because:
   - If you add connection strings linked to different servers, they are shown and the "DefaultConnection" connection string isn't (see Example7's [appsettings.json file](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/Example7.MvcWebApp.ShardingOnly/appsettings.json).
    - But only want one server, found by the "DefaultConnection" connection string, then this will work without providing any other connection strings.
- On the first deployment of your multi-tenant application to a new web server the list of sharding entries is empty. 

### What is the result of being in Sharding-Only mode?

Because you have sharding-only tenants and the [[Service for shard-only tenants]] code its very easy to create / delete tenants. Therefore its better to NOT have pre-configured like the hybrid mode and on first deployment the application. This means you application starts there will no tenants orsharding entries (see the [[How AuthP handles sharding]] document for sharding entries), but it is very simple to add a new tenant.

# How are you going to manage your multi-tenant application?

In my article "The (long) journey to a better sharding multi-tenant application" ??LINK?? I talk about two types of multi-tenant applications that might help you to decide how you want to manage (also known as _administration_). In this article I characterises the management two multi-tenant types as:

1. The organisation who owns the multi-tenant applications takes control of the administration of the user, tenants, etc. This approach typically creates a more secure application, but you need hire people (referred to by _app admin_ users) to administration the application. A bank app is a obvious version of this approach.
2. Certain tenant users (known as _tenant admin_ users) are give control over the tenant they are in, e.g. adding / remove users, changing the users capabilities (AuthP roles) etc. This approach needs you to hire lot less _app admin_ users, but he downside is the multi-tenant administration code is more complex. However AuthP has built-in solutions to most of them - see the article called ["Building ASP.NET Core and EF Core multi-tenant apps – Part2: Administration"](https://www.thereformedprogrammer.net/building-asp-net-core-and-ef-core-multi-tenant-apps-part2-administration/) covers all the ways to manage tenants, users, roles etc. 

I suggest you "this section" ??LINK?? to "The (long) journey to a better sharding multi-tenant application" for a much longer description of these two types of administration. 

# Additional resources
