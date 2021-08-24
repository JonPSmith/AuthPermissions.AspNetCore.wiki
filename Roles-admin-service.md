The AuthP library contains a [`IAuthRolesAdminService`](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/AuthPermissions/AdminCode/IAuthRolesAdminService.cs) service that contains various admin features for managing AuthP's Roles. This page describes these admin features and give you some examples of how they might be used in an application.

_NOTE: the code for the`AuthRolesAdminService` can be [found here](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/AuthPermissions/AdminCode/Services/AuthRolesAdminService.cs) and has plenty of comments._ 

There are two example implementations of the Roles admin:

1. Example1's [Pages/AuthRoles](https://github.com/JonPSmith/AuthPermissions.AspNetCore/tree/main/Example1.RazorPages.IndividualAccounts/Pages/AuthRoles) Razor Pages. _NOTE: You do not need to log in to access the admin services._
2. Example4's [RolesController](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/Example4.MvcWebApp.IndividualAccounts/Controllers/RolesController.cs) and its views. _NOTE: You must log in as 'AppAdmin@g1.com' or 'Super@g1.com' to access all the admin features._

See [this section](https://github.com/JonPSmith/AuthPermissions.AspNetCore/wiki/Two-admin-examples#the-differences-between-the-two-examples) to see the differences the two examples.

## Get a list of the roles

The `QueryRoleToPermissions` returns an `IQueryable<RoleWithPermissionNamesDto>`, which you can use for showing the Roles, with the names of the Permission in that Role. Because is an `IQueryable` you can filter, page, etc. if you need to. 

The method is good for putting up 'Role Admin' page in your application. The `Index` method / View in the [Example4's RolesController](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/Example4.MvcWebApp.IndividualAccounts/Controllers/RolesController.cs). This lists all the roles, but also provides create, update and delete control over these roles - see the screenshot below from Example4's `Roles\Index` page (Example1's version is the same).

![List Roles with admin](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/docs/images/ListRoles.png)

Things to point out in this screenshot:

- There is a 'Create new Role` button top left.
- There are a 'Edit' and 'Delete' link on  the right of each Role.
- If you hover / click the '#Permissions' column for a Role it will show you a tool tip with a list of the Permissions in the Role.

## Add/Update a Role

Add and update are very similar so they are described together. The two methods are

- `UpdateRoleToPermissionsAsync(string roleName, 
       IEnumerable<string> permissionNames, string description = null)`
- `CreateRoleToPermissionsAsync(string roleName, 
       IEnumerable<string> permissionNames, string description = null)`

The screenshot below is an example taken from Example4's `Roles\Edit` page (Example1's version is the same).

![Role Edit](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/docs/images/RoleEdit.png)

Things to point out in this screenshot:

- You can edit the Role's Description.
- You add/remove the Permissions in the Role by toggling the Select / Selected by clicking on the button to the right of the Permission information.
- The "Add Role" works the same way as the Edit, but you need to provide a RoleName and call the `CreateRoleToPermissionsAsync` method instead of `UpdateRoleToPermissionsAsync`

_NOTE: The selecting / deselecting of each Permission is done by a JavaScript method called `TogglePermissionSelect`. This method is in the wwwroot/js/site.js file in both Example1 and Example4._

## Delete a Role 

Deleting a Role can effect a user so there are two methods:

- `QueryUsersUsingThisRole(string roleName)`: this returns a `IQueryable<AuthUser>` result, which you can use to find want `AuthUsers` are using a Role before you decide to delete it.
- `DeleteRoleAsync(string roleName, bool removeFromUsers)`: This deletes the Role with the given `roleName`. It contains a check if any `AuthUsers` are using that 'RoleName` and: 
  - If the `removeFromUsers` is true, then deletes the links from the deleted Role and to an `AuthUser`.
  - If the `removeFromUsers` is true, then it returns an error.

In Example1's [Pages/AuthRoles](https://github.com/JonPSmith/AuthPermissions.AspNetCore/tree/main/Example1.RazorPages.IndividualAccounts/Pages/AuthRoles) implementation there is a simple "are you sure you want to delete this" page. But the [Example4's RolesController](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/Example4.MvcWebApp.IndividualAccounts/Controllers/RolesController.cs) I uses the `QueryUsersUsingThisRole` method to provide information to the admin user who wants to delete a Role. The screenshot below is an example taken from Example4's `Roles\Delete` page.

![Role Delete](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/docs/images/RoleDelete.png)

As you can see this lists all the users that Role and asks for a confirmation before it will delete the Role. But if the Role isn't used by any `AuthUsers` you can just click the Delete button. 

## List the Permissions in your application 

Sometimes it useful to list the Permissions in your application, and the `GetPermissionDisplay(bool excludeFilteredPermissions, string groupName = null)` will return the `PermissionDisplay`. The two parameters are:

- `excludeFilteredPermissions`: If true it will exclude any permissions where the `[Display]` attribute has its `AutoGenerateFilter` is set to true. This can be used to not show some of the more powerful Permissions to a normal admin person shouldn't add to a user - see [Filtering out advanced Permissions](https://github.com/JonPSmith/AuthPermissions.AspNetCore/wiki/Setup-Permissions#filtering-out-advanced-permissions) for a more detailed explanation.
- `groupName`: If its `null`, then you see all the Permissions, but if you provide a string value the method will only show the Permissions with that `GroupName`.

The screenshot below is an example taken from Example4's `Roles\ListPermissions` page.

![Role Delete](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/docs/images/ListPermissions.png)

# Additional resources

- [[Permissions explained]]
- [[Setup Permissions]]
- [[Bulk Load admin service]]
