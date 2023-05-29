A multi-tenant application provides a way to deliver a service to multiple companies (known as _tenants_) with the minimum of hosting costs. It does this by storing each tenant's data using a _tenant key_ (this is known as the DataKey in the AuthP library) and only that tenant can access its data. See the diagram below for an example of how this works.

![BasicMultiTenantArchitecture](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/docs/images/BasicMultiTenantArchitecture.png)

The diagram above isn't the only way to organisation the data and the database, but it shows the basics - which is that there can be different tenants and only users linked to a tenant can access their data. 

There are two things that define the the multi-tenant data. They are 

1. The _structure_ of the data, that is the arrangement of the data within a tenant.
2. The _database arrangement_ to hold the data, that is how you store the tenant data in databases.

In the next two "Defining..." sections will cover the options 

## 1. Defining the two multi-tenant structures

The AuthP's provides two structures for holding the tenant's data. They are:

- `SingleLevel`: This means each tenant is completely separate from other tenants. This is the typical way most multi-tenant databases are arranged.
- `HierarchicalTenant`: This means each tenant can create sub-tenants which allows a manager the access the sub-tenants data. This is useful if you need a groups sub-tenants into groups so that they can be managed as one, e.g. managing the stock across a specific geographical area.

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

_NOTE: All of a hierarchical tenant's data MUST be in the same database._

## 2. Defining the three multi-tenant database arrangements

In version 3 of the AuthP library the [`TenantTypes`](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/AuthPermissions/SetupCode/TenantTypes.cs) enum gains a `AddSharding` flag. This allows you to upgrade to using multiple databases to store tenant data. The diagram below defines three database arrangements with a summary of their Pros/Cons.

![ThreeMultiTenantApproaches](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/docs/images/ThreeMultiTenantApproaches.png)

_NOTE: I would **strongly** recommend [Microsoft's documentation about multi-tenant systems](https://docs.microsoft.com/en-us/azure/azure-sql/database/saas-tenancy-app-design-patterns). This article covers all the different approaches to multi-tenant applications, including a [comparison of each approaches](https://docs.microsoft.com/en-us/azure/azure-sql/database/saas-tenancy-app-design-patterns#i-tenancy-models-compared)._

Lets look at each database arrangement in turn.

### 1. One shared database

This is the easiest and simplest database arrangement, and also only needs one database which it can share with the AuthP DbContext. That means you only need one database, so its likely its cheaper if you are using a cloud database. 

If you are starting building a multi-tenant application this database arrangement would a good starting point. If you find the performance isn't good enough you can upgrade to one of the other database arrangements later.

_NOTE: If you do upgrade you can keep your current data and even move it to another database. You have to be careful, but it is possible._

### 2. Sharding - a database per tenant

This means each tenant has his own database. That's going to give you more performance and security, but it will cost you more. 

_NOTE: You should look out for Azure's [SQL Server Elastic Pools](https://docs.microsoft.com/en-us/azure/azure-sql/database/elastic-pool-overview), which helps manage the load across multiple databases._

### 3. Hybrid - offering both shared database and sharding

The implement of the sharding feature needed to work with the original shared database organisation, so the hybrid database arrangement is possible and useful. It lets you to group tenants that don't have a lot of data / usage in a single database while tenants with high data / usage can be placed in its own database.

_NOTE: There is a tenant admin command that will move a tenant in a shared database to its own database, and the reverse (that is, own database tenant to shared database), but the part you have to write to implement this is complex._ 

## The concept of an "Tenant Admin" user

When building a multi-tenant application its useful to define a user to manage the users within a tenant. This type of user is referred to as a _tenant admin_ user. The AuthP library has two features to make this work:

- If a tenant admin user [Lists the AuthP's users](https://github.com/JonPSmith/AuthPermissions.AspNetCore/wiki/AuthUser-admin-service#list-authps-users), then they will only see users with have a matching DataKey of the tenant admin. This also work with hierarchical Multi-Tenant as it knows about  the different levels, which means you can have an tenant admin user for "West Coast" and a different admin user for "East Coast" etc. 
- In multi-tenant applications the Role's `RoleType` comes into action.
   - Roles with a `RoleType` of `HiddenFromTenant` contain [advanced permissions](https://github.com/JonPSmith/AuthPermissions.AspNetCore/wiki/Setup-Permissions#advanced-permissions) and mustn't be used in a tenant user, so they aren't visible to an tenant user.
   - Roles with a `RoleType` of `TenantAutoAdd` can be linked to a Tenant (zero to many), which cause that Role to automatically added to every user in that tenant.
   - Roles with a `RoleType` of `TenantAdminAdd` can be linked to a Tenant (zero to many), which allows the tenant admin user to assign that Role to a user in their tenant.

These Role Types are designed to allow to have different versions of your application, e.g. Free, Pro, Enterprise, by adding `TenantAutoAdd` and/or  `TenantAdminAdd` type Roles to Tenant to give them extra features. Read the Part 3 article in the series "Building ASP.NET Core and EF Core multi-tenant apps" for more on versioning your multi-tenant application.

## Understanding AuthP's `Tenant` class does

The [`Tenant` class](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/AuthPermissions/DataLayer/Classes/Tenant.cs) contains information that defines the multi-tenant data. To create a new `Tenant` you have to provide a unique name e.g., "Company XYZ", and once created the method `GetTenantDataKey()` will return a unique string, known as the `DataKey`. This `DataKey` is what defines the unique 'slice' of your applications data.

Once an AuthP user has a `Tenant` class linked to it, then the AuthP's will automatically add a DataKey claim to the ASP.NET Core user. This allows you to send the DataKey claim value to your application's DbContext via the AuthP `IGetDataKeyFromUser` service (see [`GetDataKeyFromUser` class](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/AuthPermissions.AspNetCore/Services/GetDataKeyFromUser.cs)) to filter your various entity classes using EF Core's [Global Query Filters](https://docs.microsoft.com/en-us/ef/core/querying/filters). How you do that is explained in the [[creating a multi-tenant app]] documentation.

The `Tenant` class also has a many-to-many link called `TenantRoles` to AuthP's Roles. This allows tenant 

_NOTE: If user hasn't got a `Tenant` class linked to it, then that user can't access any of the multi-tenant data._

There are two examples of multi-tenant applications you can run:

- [Example3](https://github.com/JonPSmith/AuthPermissions.AspNetCore/tree/main/Example3.MvcWebApp.IndividualAccounts), which implements a single-level multi-tenant application in a shared database.
- [Example4](https://github.com/JonPSmith/AuthPermissions.AspNetCore/tree/main/Example4.MvcWebApp.IndividualAccounts), which implements a hierarchical multi-tenant application in a shared database.
- [Example6](https://github.com/JonPSmith/AuthPermissions.AspNetCore/tree/main/Example6.MvcWebApp.Sharding), which implements a single-level multi-tenant application in a hybrid database arrangement with three databases. 

## Additional resources

- [[Multi tenant configuration]]
- [[Creating a multi-tenant app]]
- [Admin -> Single-level Multi-Tenant](https://github.com/JonPSmith/AuthPermissions.AspNetCore/wiki/Single-level-Multi-Tenant)
- [Admin -> Hierarchical Multi-Tenant](https://github.com/JonPSmith/AuthPermissions.AspNetCore/wiki/Hierarchical-Multi-Tenant)
