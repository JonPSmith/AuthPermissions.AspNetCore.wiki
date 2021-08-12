By default AuthP's multi-tenant feature is not activated. To turn it on you need to set the `TenantType` to either:

- `TenantTypes.SingleLevel` where each tenant is completely separate from other tenants
- `TenantTypes.HierarchicalTenant` where each tenant can create sub-tenants

The code below shows how you would set the `TenantType` on startup

```c#
services.RegisterAuthPermissions<Example4Permissions>(options =>
    {
        options.TenantType = TenantTypes.HierarchicalTenant;
    })
    // ... other AuthP setup methods left out.
```

As well as setting the type of the tenant type this also registers the [GetDataKeyFilterFromUser](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/AuthPermissions.AspNetCore/Services/GetDataKeyFilterFromUser.cs) against the `IDataKeyFilter` interface - see [[Creating a multi-tenant app]] for how you can use this service. 

_NOTE: See [[Multi tenant explained]] of more on these two types of multi-tenant feature._