The AuthP library contains a entity class called `Tenant`, which can be used for defining a _DataKey_ in a multi-tenant database. Its the job of the `Tenant` to define the name on the tenant, which is stored in the `TenantFullName` property and a string `DataKey` for each tenant.

The AuthP's provides two types of multi-tenant database:

- `SingleLevel`: This means each tenant is completely separate from other tenants. This is the typical way most multi-tenant databases are arranged.
- `HierarchicalTenant`: This means each tenant can create sub-tenants which allows a manager the access the sub-tenants data. This is useful if you need a groups sub-tenants into groups so that they can be managed as one, e.g. managing the stock across a specific geographical area.

_NOTE: I would **strongly** recommend [Microsoft's documentation about multi-tenant systems](https://docs.microsoft.com/en-us/azure/azure-sql/database/saas-tenancy-app-design-patterns). This article covers all the different approaches to multi-tenant applications, including a [comparison of each approaches](https://docs.microsoft.com/en-us/azure/azure-sql/database/saas-tenancy-app-design-patterns#i-tenancy-models-compared)._

## Defining multi-tenant structure

The multi-tenant part of AuthP is handled by creating a `Tenant` for each different grouping of data. 

### `SingleLevel` multi-tenant

In an application using the `SingleLevel` multi-tenant setting, then `Tenant` has a unique key and the data is never shared between other tenants. So the tenant names might be:

- Company1
- Company2
- Company3 
- and so on...

### `HierarchicalTenant` multi-tenant

If the application using the `HierarchicalTenant` multi-tenant setting, then one `Tenant` can link to a another tenant. This provides the 'higher' tenants to look at the data in the 'lower' tenants.  So the tenant names might be:

- Company1
  - West Coast
    - SanFran shop1
    - SanFran shop2
  - East Coast
    - ... and so on
- Company2
  - London
    - ... and so on
     
Company1 and Company2 in this hierarchical setup are completely separate, but within each company users with a higher level can see data in the lower levels, e.g. a user linked to the "Company1" tenant can see all the data in Company!, while a user with a tenant of "Company1 -> West Coast" can only see the "West Coast", "West Coast -> SanFran shop1", and "West Coast -> SanFran shop2".

## DataKey and EF Core's Global Query Filters

The AuthP library provides a way to associate a `Tenant` to a AuthP user. This provides a unique string for each tenant, which I call the `DataKey`. This is turned into a ASP.NET Core user's claim, which in turn is injected into your application's DbContext. This allows you to use EF Core's [Global Query Filters](https://docs.microsoft.com/en-us/ef/core/querying/filters) so that the user can only access data that has the same DataKey value as the user's DataKey.


## Additional resources

- [[Multi tenant configuration]]
- [[Creating a multi-tenant app]]
