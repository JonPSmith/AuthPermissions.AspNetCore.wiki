The AuthP library contains a [`IAuthUsersAdminService`](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/AuthPermissions/AdminCode/IAuthUsersAdminService.cs) service that contains various admin features for managing AuthP's users. This page describes these admin features and give you some examples of how they might be used in an application.

_NOTE: the code for the `AuthRolesAdminService` can be [found here](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/AuthPermissions/AdminCode/Services/AuthRolesAdminService.cs) and has plenty of comments. Also the [Example4's AuthUsersController](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/Example4.MvcWebApp.IndividualAccounts/Controllers/AuthUsersController.cs) contains a fully working AuthP users admin methods / pages, but you have to log in as 'AppAdmin@g1.com' or 'Super@g1.com' to access all the admin features._

Here is a list of the various methods in the `IAuthUsersAdminService`, with example pages from [Example4's AuthUsersController](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/Example4.MvcWebApp.IndividualAccounts/Controllers/AuthUsersController.cs).

## Get list of users

The `QueryAuthUsers(string dataKey = null)` will return an `IQueryable<AuthUser>` query. If the `datakey` is null, then the query will include all the `AuthUsers` in the AuthP's database. But if you provide a `datakey` it will only return the users in the multi-tenant that matches the `datakey`. This allows you to create an admin user who can only manage users within a specific multi-tenant group (see the `Index` method in [Example4's AuthUsersController](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/Example4.MvcWebApp.IndividualAccounts/Controllers/AuthUsersController.cs) for an example of this approach). 

The `IQueryable<AuthUser>` query allows you to select the specific parts of the `AuthUser` and its relationships to display to the the admin user. In the Example4 application (which includes multi-tenant) I created a [`AuthUserDisplay` class](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/Example4.MvcWebApp.IndividualAccounts/Models/AuthUserDisplay.cs) which returned the user's info, roles and tenant name. The screenshot below shows this listing when logged in as the 'admin@4uInc.com'. 

![AuthUsers List](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/docs/images/ListUsersWithDataKey.png)

Things to point out in this screenshot:

- It lists the email & username of each user
- It lists all the Roles of each user
- Because Example4 is using hierarchical multi-tenant database I included the Tenant? column. It you hover / click the YES you get the full name of the tenant.

As you can see, this list of users also contains links to further admin features which are described below. _NOTE: the admin links are only shown if your have the correct Role / Permissions._

## Finding a user

Sometime you to need to find a user via a string, say for showing data about a specific user. The `IAuthUsersAdminService` has two methods to do this, which are: `FindAuthUserByUserIdAsync(string userId)` and `FindAuthUserByEmailAsync(string email)`. 

Both methods return a `Task<IStatusGeneric<AuthUser>>` result. If there are no errors (such as can't find the user), then you get the `AuthUser` with its `UserRoles` and `UserTenant`. 

## Synchronizing the AuthUsers

In the [AuthUser explained](https://github.com/JonPSmith/AuthPermissions.AspNetCore/wiki/AuthUser-explained#keeping-the-authps-authusers-in-sync-with-the-authentication-providers-users) section authentication provider's users are the master list of users. This means AuthP' user admin doesn't have a 'create a new AuthUser' method, but it has a  