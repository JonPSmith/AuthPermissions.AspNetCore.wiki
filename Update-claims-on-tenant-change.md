The AuthP's multi-tenant code contains two commands that change the user's tenant claim(s). They are:

- Move sub-tenant (hierarchical) - see the [Moving a hierarchical Tenant](https://github.com/JonPSmith/AuthPermissions.AspNetCore/wiki/Hierarchical-Multi-Tenant#moving-a-hierarchical-tenant) section of the Hierarchical Multi-Tenant document.
- Move database (sharding). See the [[Sharding: Move Tenant to database]] document.

When one of these commands are run, then the user's tenant claim(s) are now out of date. This document describes the optional code that can update a user's tenant claim(s) on a change of a tenant data is changed. Example 4 contains the "update on change" feature and code shown in this document comes from there.

The diagram below explains this feature works:

![Update Claims On Tenant Change](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/docs/images/UpdateClaimsOnTenantChange.png)

_NOTE: At this time this approach **doesn't work** for applications using JWT Bearer Token. If you need this to work with JWT Bearer Tokens, then raise a issue about this and I can suggest some things you could do to make it work with JWT Bearer Tokens._ 

This is an optional feature, so you need to register the various services for this feature. The code below shows the three parts you need to add to the ASP.NET Core `Program class`. Once all the code is registered, then it automatically updates a tenant's claims on a change.  

## 1. Intercept the Authorization stage

To change a user's claims you need to intercept the Authorization stage and run some code that will update the user's claims an create a new Authentication cookie. The code below shows how to do this when using individual user accounts authentication - if you are using other approaches like OAuth2 or OpenId, then see [this section](https://www.thereformedprogrammer.net/advanced-techniques-around-asp-net-core-users-and-their-claims/#1-adding-extra-claims-on-to-authentication-handlers-on-login) on one of my articles.  

```c#
builder.Services.ConfigureApplicationCookie(options =>
{
    //all the logged-in users will have their claims checked 
    options.Events.OnValidatePrincipal = 
        TenantChangeCookieEvent.UpdateClaimsIfSomethingChangesAsync;
});
```

_NOTE: You can see the code that updates the user's claims when using individual user accounts authentication in the [TenantChangeCookieEvent](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/AuthPermissions.SupportCode/DownStatusCode/TenantChangeCookieEvent.cs)._

## 2. Adding the FileStore distributed database

The "update on change" feature needs to set a value to say that something has changed at time T. As this value has to be read on every HTTP request it needs to be fast, and in version 3.4.0 I used my [FileStore distributed cache](https://github.com/JonPSmith/Net.DistributedFileStoreCache) library which has read times of ~25 ns. The code below registers the FileStore cache in your Program class.

```c#
//This is used to set app statue as "Down" and tenant as "Down",
//plus handling a tenant DataKey change that requires an update of the user's claims
builder.Services.AddDistributedFileStoreCache(options =>
{
    options.WhichVersion = FileStoreCacheVersions.Class;
}, builder.Environment);
```

We also want the FileStore cache to work like a database, that is the data should not be lost on the redeployment of the application. By default if the computer that deploys your application has a json file exists with the same name as the FileStore cache file it would overwrite the FileStore cache file. You can make sure this happens by adding a "copy never" command to the ASP.NET Core .csprog file - see the extra `<ItemGroup>` part to be added.

```xml
  <ItemGroup>
    <Content Update="Example4CacheFileStore.Production.json">
      <CopyToOutputDirectory>Never</CopyToOutputDirectory>
    </Content>
  </ItemGroup>
``` 

_NOTE: The FileStore distributed cache (in database mode) is also used in the [["Down for maintenance" feature]]._ 

## 3. Register the services

The code below registers the two services to manage the "update on change" feature. Note that the [`TenantKeyOrShardChangeService`](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/AuthPermissions.SupportCode/DownStatusCode/TenantKeyOrShardChangeService.cs) class detect changes to the `Tenant`'s properties that effect a tenant user's data claim(s), but this could detect any database 

```c#
//triggers the "update claims on a change" feature
builder.Services.AddSingleton<IDatabaseStateChangeEvent, 
     TenantKeyOrShardChangeService>();
//used for "update claims on a change" feature
builder.Services.AddSingleton<IGlobalChangeTimeService, 
     GlobalChangeTimeService>();   
```

Once you have registered all three listed the update is triggered by the database change. That is, a change to the Tenant's DataKey or Sharding DatabaseInfoName properties will cause every logged-in user with claims older than the last database change will be updated to the correct claims. 

## 3. Add the `AddGlobalChangeTimeClaim` claim

You must register `AddGlobalChangeTimeClaim` claim, which contains the DateTime when the claims were updated. **If you forget to add this claim your application will work, but will be VERY SLOW** because user's claims will be recalculated on every HTTP request.

The code below shows how to register the `AddGlobalChangeTimeClaim` claim.  

```c#
builder.Services.RegisterAuthPermissions<Example4Permissions>(options =>
{
    options.TenantType = ...
})
    //... other AuthP register methods left out
    .RegisterAddClaimToUser<AddGlobalChangeTimeClaim>()
```

# Additional resources 

- [["Down for maintenance" feature]]