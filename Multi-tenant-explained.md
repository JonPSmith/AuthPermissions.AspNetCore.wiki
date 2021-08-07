The AuthP library contains a entity class called `Tenant`, which can be used for defining a _DataKey_ in a multi-tenant database. Its the job of the `Tenant` to define the name on the tenant, which is stored in the `TenantFullName` property and a string `DataKey` for each tenant.

The AuthP's  provides two types of multi-tenant database:

- `SingleLevel`: This means each tenant is completely separate from other tenants. This is the typical way most multi-tenant database are arranged.
- `HierarchicalTenant`: This means each tenant can create sub-tenants which allows a manager the access the sub-tenants data. This is useful if you need a groups sub-tenants into groups to manage the.

## Additional resources

- [Setting up multi-tenant](!!!!)
