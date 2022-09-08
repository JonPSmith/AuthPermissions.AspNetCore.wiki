The AuthP library contains a [`IAuthUsersAdminService`](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/AuthPermissions/AdminCode/IAuthUsersAdminService.cs) service that contains various admin features for managing AuthP's users. This page describes these admin features and give you some examples of how they might be used in an application.

_NOTE: the code for the `AuthUsersAdminService` can be [found here](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/AuthPermissions/AdminCode/Services/AuthUsersAdminService.cs) and has plenty of comments._

There are many example of using AuthP's users admin:

- Example1's [Pages/AuthUsers](https://github.com/JonPSmith/AuthPermissions.AspNetCore/tree/main/Example1.RazorPages.IndividualAccounts/Pages/AuthUsers) Razor Pages. _NOTE: You do not need to log in to access the admin services._
- Example3, Example4 and Example6's `AuthUsersController` and `TenantAdminController`. _NOTE: You must log in as 'AppAdmin@g1.com' or 'Super@g1.com' to access all the admin features._

Here is a list of the various methods in the `IAuthUsersAdminService`.

## List AuthP's users

The `IAuthUsersAdminService` service contains the method called `QueryAuthUsers(string dataKey = null)`. This method returns an `IQueryable<AuthUser>` query.

1. If the `datakey` is null, then the query will include all the `AuthUsers` in the AuthP's database, e.g.
```c#
var queryOfAllUsers = _authUsersAdmin.QueryAuthUsers();
var allAuthUser = queryOfAllUsers .OrderBy(x => x.Email).ToList();
```
2. But if you provide a `datakey` that isn't null (i.e the user is linked to a tenant), it return just the users in the multi-tenant that matches the `datakey`, e.g. 
```c#
var dataKey = User.GetAuthDataKeyFromUser();
var queryUsersYouControl = _authUsersAdmin.QueryAuthUsers(dataKey);
var theUsersYouControl = queryUsersYouControl .OrderBy(x => x.Email).ToList();
```

_NOTE: Option 2 can be used allows you to create an admin user who can only manage users within a specific multi-tenant group (see the `Index` method in [Example4's AuthUsersController](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/Example4.MvcWebApp.IndividualAccounts/Controllers/AuthUsersController.cs) for an example of this approach). The nice part is that an app admin (i.e a user not linked to a tenant) will return a null DataKey, which means the `QueryAuthUsers` will return all the users._ 

The `IQueryable<AuthUser>` query allows you to select the specific parts of the `AuthUser` and its relationships to display to the the admin user. In the Example4 application (which includes multi-tenant) I created a [`AuthUserDisplay` class](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/Example4.MvcWebApp.IndividualAccounts/Models/AuthUserDisplay.cs) which returned the user's info, roles and tenant name. The screenshot below shows this listing when logged in as the 'admin@4uInc.com', which is linked to the "4U Inc." tenant. 

![AuthUsers List](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/docs/images/ListUsersWithDataKey.png)

Things to point out in this screenshot:

- Example1's List Users uses the same code, but doesn't show the tenant because Example1 application doesn't use AuthP's multi-tenant feature. 
- The Example4' example lists the email & username of each user
- The Example4' example lists all the Roles of each user
- Because Example4 is using hierarchical multi-tenant database I included the Tenant? column. It you hover / click the YES you get the full name of the tenant.

As you can see, this list of users also contains links to further admin features which are described below. _NOTE: the admin links are only shown if your have the correct Role / Permissions._

## Finding a user

Sometime you to need to find a user via a string, say for showing data about a specific user. The `IAuthUsersAdminService` has two methods to do this, which are: `FindAuthUserByUserIdAsync(string userId)` and `FindAuthUserByEmailAsync(string email)`. 

Both methods return a `Task<IStatusGeneric<AuthUser>>` result. If there are no errors (such as can't find the user), then you get the `AuthUser` with its `UserRoles` and `UserTenant`. 

## Updating a AuthUser

While you can't create a AuthUser directly (see next section why that is) you can update an existing user. You do this using the AuthUser admin method called `UpdateUserAsync`. This method has parameter for UserId to find the user to change, plus multiple parameters to update the user's Email, Name, Role, and TenantName.

In AuthP version 3.2.0 allows you to select the properties you want to change, for instance if you want to just update the Roles you would use this call:

```c#
var newRoleNameList = new List<string> { "Role1", "Role2"};
var status = await _authUsersAdmin
   .UpdateUserAsync(change.UserId, roleNames: newRoleNameList);
```

This works because any parameter that is null will keep the current setting. The only odd parameter settings are:

- `roleNames` - to remove all the roles you have to return a list with a single roleName of "< none >" (defined in the `CommonConstants.EmptyTenantName` constant).
- `tenantName` - to remove a tenant from the user you have to return the string "< none >" (defined in the `CommonConstants.EmptyTenantName` constant).

You can see an example of using this method in [Example's AuthUsersController](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/Example3.MvcWebApp.IndividualAccounts/Controllers/AuthUsersController.cs) and [Example's TenantAdminController](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/Example3.MvcWebApp.IndividualAccounts/Controllers/TenantAdminController.cs). The screenshot below shows this in action.

![Update AuthUser](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/docs/images/AddChangeUsersTenant.png)

_NOTE: To provide the list of Roles that a AuthUser can have you should call the `GetRoleNamesForUsersAsync` method which returns a list of the RoleNames (and a "< none >") that can be applied to an AuthUser. If your application uses AuthP's multi-tenant feature you must provide the logged in user's userId to the `GetRoleNamesForUsersAsync` method call, because the Roles a user can have can depend on the [tenant Roles](https://github.com/JonPSmith/AuthPermissions.AspNetCore/wiki/Roles-explained#different-types-of-roles-for-multi-tenant-applications)._

#### In multi-tenant applications which use the [tenant admin concept](https://github.com/JonPSmith/AuthPermissions.AspNetCore/wiki/Multi-tenant-explained#the-concept-of-an-tenant-admin-user)

If you use the tenant admin concept in your multi-tenant application then the main job the tenant admin user can do is edit the AuthUser's Roles (and nothing else). This allows the tenant admin to change what features a user in their tenant can access. Because of the various [changes to the Roles](https://github.com/JonPSmith/AuthPermissions.AspNetCore/wiki/Roles-explained#different-types-of-roles-for-multi-tenant-applications) added by version 2 of this library this is now a safe feature to give to a tenant admin user (by 'safe' I mean only Roles that are suitable for user in their tenant are available to them).

_NOTE: See articles Part 2 and 3 in the "Building ASP.NET Core and EF Core multi-tenant apps" series, which provide various tenant user extra features such as inviting a user to join their tenant, and setting up a new tenant using versioning._  

## Synchronizing the AuthUsers

In the [AuthUser explained](https://github.com/JonPSmith/AuthPermissions.AspNetCore/wiki/AuthUser-explained#keeping-the-authps-authusers-in-sync-with-the-authentication-providers-users) section authentication provider's users are the master list of users. This means AuthP' user admin doesn't have a 'create a new AuthUser' method, but a "sync user" feature.

This "sync user" feature has two sync methods in the `IAuthUsersAdminService` service, and a `ISyncAuthenticationUsers` that you need to register with AuthP on startup. There is a 

1. The `SyncAndShowChangesAsync` method that detects the differences between the authentication provider's users (see point 3) and the AuthP users and returns the recommended changes to make the AuthP's user match the authentication provider's users.
2. The `ApplySyncChangesAsync` method which can take the data from the `SyncAndShowChangesAsync` method and applies the recommended changes to the AuthP's Users.
3. The `SyncAndShowChangesAsync` method relies on getting a list of all the users registered with your authentication provider. This requires you to build a service that implements the `ISyncAuthenticationUsers` and registering that service with AuthP using the `RegisterAuthenticationProviderReader<TSync>` extension method. This is explained in the [Startup code -> User Admin](https://github.com/JonPSmith/AuthPermissions.AspNetCore/wiki/Startup-code#user-admin) section.

_NOTE: The AuthP library has a [`SyncIndividualAccountUsers`](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/AuthPermissions.AspNetCore/Services/SyncIndividualAccountUsers.cs) for synchronizing with the Individual Account authentication provider._

The `IAuthRolesAdminService` service contains a method called `SyncAndShowChangesAsync`. This compares the authentication provider's users and the AuthP users and returns a list of `SyncAuthUserWithChange` classes which contains the differences. The possible differences are:

- **Create:** New users have been added in the authentication provider list of users.
- **Update:** Email or username has changed in the user in the authentication provider database.
- **Delete:** The AuthP users have a user that is (no longer) in the authentication provider database

_NOTE: If the authentication UserName and Email are then same, then the sync code doesn't register a sync change if the AuthP's user has a different UserName. This allows you to provide useful UserNames in the AuthP users when the authentication provider doesn't have a useful username._  

### Displaying the user differences - Example1

In the Example1 example the implementation of the "Sync Users" display is fairly simple to implement because there are no manual controls (see Example4's version of "Sync Users" display later). The only complication is returning a collection for a Razor page (see the [AuthUser / SyncUsers.cshtml](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/Example1.RazorPages.IndividualAccounts/Pages/AuthUsers/SyncUsers.cshtml) Razor page to see how to do that). The screenshot below is taken from Example1.

![Example1 AuthUsers List](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/docs/images/UserSyncSimple.png)

If the admin person clicks the "Apply sync changes", then the recommended changes shown on the "sync users" display are automatically applied to the AuthP's users.

### Displaying the user differences - Example4

Example4's "Sync Users" display has some useful extra features, like manual Create / Update / Delete and an "ignore" button. This makes the implementation a lot more complicated and needs extra JavaScript code (see end of the [AuthUsers/SyncUsers.cshtml view](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/Example4.MvcWebApp.IndividualAccounts/Views/AuthUsers/SyncUsers.cshtml)). You will find a diagram of how the various parts work together to make this work. 

The screenshot below is taken from Example4's AuthUser\SyncUsers page showing the three types of differences:

![AuthUsers List](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/docs/images/UserAdminSyncUserWithIgnore.png)

Things to point out in this screenshot:

- If the "Update all" button (bottom left) is clicked a method called `ApplySyncChangesAsync` is called, which automatically apply the recommended changes to the AuthP database.
- To manually make a change, then click the "Create" / "Update" / "Delete" button next to each difference.
- To ignore a change, then click the "Ignore" button, which change the button to say "Ignored". This means this change entry will be ignored when the "Update all" button is clicked.  
- The sync information finds any differences and in the Example4 implementation I used the BootStrap's bg-warning color to show the differences.

The manual "Create" / "Update" / "Delete" button is complicated because it has to take the recommended change to the Create, Edit or Delete display. This is done via an action method called `EditFromSync` in the [AuthUserController](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/Example4.MvcWebApp.IndividualAccounts/Controllers/AuthUsersController.cs). The diagram shows how this is done.

![Sync users diagram](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/docs/images/AuthUsersAdminPages.png)


## Direct editing of an AuthUser

The `IAuthUsersAdminService` service contains the following method to create / alter an 'AuthUser`:

- `AddNewUserAsync(string userId, string email, string userName, List<string> roleNames, string tenantName = null)`
- `UpdateUserAsync(string userId, string email, string userName, List<string> roleNames, string tenantName = null)`
- `AddRoleToUser(AuthUser authUser, string roleName)`
- `RemoveRoleToUser(AuthUser authUser, string roleName)`
- `DeleteUserAsync(string userId)`

Note that the `AddNewUserAsync` can only be called when you have the userId of a user from the authentication provider. That's why only the "sync user", which uses the your `ISyncAuthenticationUsers` service to get a list of all the authentication provider's users.

