The AuthP database contains AuthP's `Roles`, (multi-)`Tenants` and `AuthUsers`. These can all be set up online by using various admin services, but that requires an admin person to add each `Role`, `Tenant` and `AuthUser` one at a time. This is why the AuthP library has some bulk load services, which are described in [[Bulk Load admin]] documentation.

The bulk load features are also useful on startup of your application for 'seeding' the AuthP database. For instance setting up AuthP database for unit testing, or when adding AuthP features to an existing application with lots of existing users. 

The code below provides an example of how bulk load features can be added to the AuthP [[startup code]]. The code was taken from [Example4's startup class](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/Example4.MvcWebApp.IndividualAccounts/Startup.cs), which has a good example of using all three startup bulk load extension methods.

```c#
services.RegisterAuthPermissions<Example4Permissions>()
    .AddRolesPermissionsIfEmpty(Example4AppAuthSetupData.BulkLoadRolesWithPermissions)
    .AddTenantsIfEmpty(Example4AppAuthSetupData.BulkHierarchicalTenants)
    .AddAuthUsersIfEmpty(Example4AppAuthSetupData.UsersRolesDefinition)
    .RegisterFindUserInfoService<IndividualAccountUserLookup>()
    // ... other AuthP configuration methods left out
```

_Note that these bulk load methods only add Roles, Tenants and AuthUsers <ins>when there are no existing entries in the AuthP database</ins>._

The format of the data for these startup bulk load is described in the [[Bulk Load admin]] documentation.



 



