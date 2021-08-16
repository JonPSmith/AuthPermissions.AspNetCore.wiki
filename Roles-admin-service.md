The AuthP library contains a [`IAuthRolesAdminService`](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/AuthPermissions/AdminCode/IAuthRolesAdminService.cs) service that contains various admin features for managing AuthP's Roles. This page describes these admin features and give you some examples of how they might be used in an application.

_NOTE: the code for the`AuthRolesAdminService` can be [found here](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/AuthPermissions/AdminCode/Services/AuthRolesAdminService.cs) and has plenty of comments. Also the Example4 ASP.NET Core application contains a fully working admin features, which provides a good source of code to create your Roles Admin pages._

Here is a list of the various methods in the `IAuthRolesAdminService`, with example pages from [Example4's RolesController](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/Example4.MvcWebApp.IndividualAccounts/Controllers/RolesController.cs).

## Get a list of the roles

The `QueryRoleToPermissions` returns an `IQueryable<RoleWithPermissionNamesDto>`, which you can use for showing the Roles, with the names of the Permission in that Role. Because is an `IQueryable` you can filter, page, etc. if you need to. 

The method is good for putting up 'Role Admin' page in your application. The `Index` method / View in the [Example4's RolesController](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/Example4.MvcWebApp.IndividualAccounts/Controllers/RolesController.cs). This lists all the roles, but also provides create, update and delete control over these roles - see the screenshot below from Example4's `Roles\Index` page.

![List Roles with admin](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/docs/images/ListRoles.png)

Things to point out:

- There is a 'Create new Role` button top left.
- There are a 'Edit' and 'Delete' link on  the right of each Role.
- If you hover / click the '#Permissions' column for a Role it will show you a tool tip with a list of the Permissions in the Role.

## Add/Update a Role

Add and update are very similar so they are described together. The two methods are

- `Task<IStatusGeneric> CreateRoleToPermissionsAsync(string roleName, IEnumerable<string> permissionNames,
            string description = null)`
- `Task<IStatusGeneric> UpdateRoleToPermissionsAsync(string roleName, IEnumerable<string> permissionNames, string description = null)`

The screenshot below is an example taken from Example4's `Roles\Edit` page.

![Role Edit](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/docs/images/RoleEdit.png)

Things to point out:

- You can edit the Role's Description.
- You add/remove the Permissions in the Role by toggling the Select / Selected by clicking on the button to the right of the Permission information.

_NOTE: Add Role can be implemented in the same way as the edit Role feature, but you must provide a RoleName, which must be unique._

## Delete a Role 

Deleting a Role can effect a user 

## List the Permissions in your application 

Sometimes it useful to s