The AuthP's multi-tenant code contains two commands that change the user's tenant claim(s). They are:

- Move sub-tenant (hierarchical) - see the [Moving a hierarchical Tenant](https://github.com/JonPSmith/AuthPermissions.AspNetCore/wiki/Hierarchical-Multi-Tenant#moving-a-hierarchical-tenant) section of the Hierarchical Multi-Tenant document.
- Move database (sharding). See the [[Sharding: Move Tenant to database]] document.

When one of these commands are run, then the user's tenant claim(s) are now out of date. This document describes the optional code that can update a user's tenant claim(s) on a change of a tenant data is changed. Example 4 contains the "update on change" feature and code shown in this document comes from there.

_NOTE: At this time this approach **doesn't work** for applications using JWT Bearer Token. If you need this to work with JWT Bearer Tokens, then raise a issue about this and I can suggest some things you could do to make it work with JWT Bearer Tokens.  

## 1. Setup 

This is an optional feature, so you need to register the various services for this feature. The code below shows the two parts you need to add. I do this because the first part (FileStore distributed database) is used in other features too. 

### 1.a Adding the FileStore distributed database

The "update on change" feature needs to set a value to say that something has changed at time T. As this value has to be read on every HTTP request it needs to be fast, which is why my [FileStore distributed cache](https://github.com/JonPSmith/Net.DistributedFileStoreCache) library which has read times of ~25 ns. The code below registers the FileStore cache in your Program class.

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

### 1.b Register the services

The code below registers the two services to manage the  

```c#
//triggers the "update claims on a change" feature
builder.Services.AddSingleton<IDatabaseStateChangeEvent, TenantKeyOrShardChangeService>(); //triggers the "update claims on a change" feature
//used for "update claims on a change" feature
builder.Services.AddSingleton<IGlobalChangeTimeService, GlobalChangeTimeService>();   