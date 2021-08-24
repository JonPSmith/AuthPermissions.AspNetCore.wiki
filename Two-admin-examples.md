The AuthP library contains three admin services: one for Roles, one for multi-tenant, and one for AuthP's users. But you as a developer still need to create the various pages / Web APIs to allow an admin features, and some of the pages are bit complex because you are dealing with returning collections. 

To help you in building these admin pages the [AuthP's repo](https://github.com/JonPSmith/AuthPermissions.AspNetCore/) contains two example admin implementations.

1. [Example1's](https://github.com/JonPSmith/AuthPermissions.AspNetCore/tree/main/Example1.RazorPages.IndividualAccounts) admin pages: this provides the basic eight admin features you need. _NOTE: You do not need to log in to access the admin services._
2. [Example4's](https://github.com/JonPSmith/AuthPermissions.AspNetCore/tree/main/Example4.MvcWebApp.IndividualAccounts) admin pages. _NOTE: You must log in as 'AppAdmin@g1.com' or 'Super@g1.com' to access all the admin features._

_NOTE: Both examples use Some of the ASP.NET Core classes in the [ExamplesCommonCode/CommonAdmin](https://github.com/JonPSmith/AuthPermissions.AspNetCore/tree/main/ExamplesCommonCode/CommonAdmin) project / folder._

**SUMMARY: The Example1's admin pages is the easiest to build, while the Example4's admin pages has some useful extra features.**

# The differences between the two examples

The table below shows the differences between the two examples:

| Roles | In? | Notes |
| --- | --- | --- |
| List | 1 and 4 |  |
| Create | 1 and 4 |  |
| Update | 1 and 4 |  |
| Delete | 1 and 4 | See Note 1 |

_NOTE 1: In the Example4 version of Delete, if the Role is used by any users the Delete confirm page a) tells what users are affected and, b) you have to add the Role name as confirmation._

| Users | In? |  Notes  |
| --- | --- | --- |
| List | 1 and 4|  |
| Sync| 1 and 4 | See Note 2 |
| Update | 1 and 4|  |
| Delete | 1 and 4|  |
| Sync\Create| 4 only | See Note 3 |
| Sync\Update | 4 only | See Note 3 |
| Sync\Delete| 4 only | See Note 3 |


_NOTE 2: The Example4 version of the "user sync" feature has a "Ignore" button that will mark recommended change to be ignored._  
_NOTE 3: The Example4 version of the "user sync" feature allows a recommended change to be manually created / updated / deleted. This is especially useful for applications where the users change a lot, e.g. SaaS multi-tenant systems._

Two other differences

- Example1 is a ASP.NET Core Razor Pages application, while the Example4 application uses ASP.NET Core MVC.
- Example4, with is a multi-tenant application, handles tenant setup for the user, while Example1 isn't a multi-tenant application so the tenant setup is left out (but it wouldn't be hard to add that)

# Additional resources

- [[Roles admin service]]
- [[AuthUser admin service]]
- [[Multi tenant admin service]]