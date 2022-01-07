Version 2.2.0 and above contain a feature called _link to tenant data_ that allows a user to obtain the `DataKey` of a tenant and make that `DataKey` adds or replaces the user's `DataKey` while the user is _linked_. A linked user can now access the other tenant's data. 

The main use of this feature is to allow an _app user_ (see [definition of an app user](https://github.com/JonPSmith/AuthPermissions.AspNetCore/wiki/Roles-explained#different-types-of-roles-for-multi-tenant-applications) in the NOTE) to get access to tenant's data. Typically a _customer support_ user would use this feature to help tenant users who have problems, where seeing the data and features in the same way as the tenant user.

_NOTE: There is also second usage in hierarchical multi-tenant applications where users at a higher level can link to the data in one of the layer below them. But at this time I am not going to describe this use jet. 

To use the link to tenant data feature you need to:

1. Turn on the feature during the registration of the AuthP library.
2. Add features to your application:
   - Code to start linking to a tenant's data
   - Code to alter the user that they are linked to a tenant's data 
   - A way to turn off the linking.
3. Set up a AuthP _customer support_ use. 

_NOTE: Example3 uses the link to tenant data feature and provides an excellent example of how you might add this feature to your own application._

## Turn on the feature during registration 

You must set the `AuthPermissionOptions`'s `LinkToTenantType` property to `LinkToTenantTypes.OnlyAppUsers`. This turns on the feature.

```c#
services.RegisterAuthPermissions<Example3Permissions>(options =>
    {
        options.TenantType = TenantTypes.SingleLevel;
        options.LinkToTenantType = LinkToTenantTypes.OnlyAppUsers;
        options.AppConnectionString = connectionString;
        options.PathToFolderToLock = _env.WebRootPath;
    })
    // ... other registration code left out
```

You also have to add a section called "AccessTenantData" in your appsetting.json file (or Azure override of the settings). This must contain a named value called "EncryptionKey", which will be used when encrypting the the data inside the linking data cookie. _NOTE: There is another named value called "NumHoursBeforeCookieTimesOut" that can be set too - if not set the default is 10 hours.

```json
"AccessTenantData": {
  "EncryptionKey": "your-Encryption-key-at-least 16 characters"
},
```

You then have to configure that section into the `AccessTenantDataOptions` class. The code below will achieve that.  

```c#
services.Configure<AccessTenantDataOptions>(
   _configuration.GetSection(AccessTenantDataOptions.AppSettingsSection));
```

## Add `ILinkToTenantDataService` to your admin feature 

### Code to start linking to a tenant's data

You need to add commands to turn on the data linking, with the tenantId of the tenant you want to link to, and another to turn off the linking when the user has finished, or they log out.

Typically, the customer support will have access to the list of tenants, and each tenant has a “Access Data” link that starts linking when clicked. The screenshot below was taken from Example3 with the "AppSupport@g1.com" user logged in.

![ListTenantsCustomerSupportAccessData](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/docs/images/ListTenantsCustomerSupportAccessData.png)