#### Articles / Videos

* [Intro to multi-tenants (ASP.NET video)](https://www.youtube.com/watch?v=-sz49Qwjao8)
* Articles in date order:
   * [0. Improved Roles/Permissions](https://www.thereformedprogrammer.net/finally-a-library-that-improves-role-authorization-in-asp-net-core/)
   * [1. Setting up the database](https://www.thereformedprogrammer.net/building-asp-net-core-and-ef-core-multi-tenant-apps-part1-the-database/)
   * [2. Admin: adding users and tenants](https://www.thereformedprogrammer.net/building-asp-net-core-and-ef-core-multi-tenant-apps-part2-administration/)
   * [3. Versioning your app](https://www.thereformedprogrammer.net/multi-tenant-apps-with-different-versions-can-increase-your-profits/)
   * [4. Hierarchical multi-tenant](https://www.thereformedprogrammer.net/building-asp-net-core-and-ef-core-hierarchical-multi-tenant-apps/)
   * [5. Advanced technique with claims](https://www.thereformedprogrammer.net/advanced-techniques-around-asp-net-core-users-and-their-claims/)
   * [6. Sharding multi-tenant setup](https://www.thereformedprogrammer.net/part6-using-sharding-to-build-multi-tenant-apps-using-asp-net-core-and-ef-core/)
   * [7. Three ways to add new users](https://www.thereformedprogrammer.net/three-ways-to-securely-add-new-users-to-an-application-using-the-authp-library/)
   * [8. The design of the sharding data](https://www.thereformedprogrammer.net/how-to-turn-an-asp-net-core-appsettings-json-file-into-a-fast-read-database/#setting-the-scene-why-did-i-use-an-appsettings-json-file-as-a-database)
   * [9. Down for maintenance article](https://www.thereformedprogrammer.net/how-to-take-an-asp-net-core-web-site-down-for-maintenance/)
   * [10: Three ways to refresh claims](https://www.thereformedprogrammer.net/asp-net-core-three-ways-to-refresh-the-claims-of-a-logged-in-user/)
   * [11. Features of Multilingual service](https://www.thereformedprogrammer.net/improving-the-support-of-multiple-languages-in-net-applications/)
   * [12. Custom databases - Part1](https://www.thereformedprogrammer.net/using-custom-databases-with-the-authp-library-part1-normal-apps/)
* Videos (old)
   * [Video: JWT Token refresh](https://www.youtube.com/watch?v=DtfNUHgwKyU)
   * [Video: Multi-tenant apps](https://www.youtube.com/watch?v=-3hPnGFhY7E)
   * [Video: Using Azure AD](https://www.youtube.com/watch?v=5LcNr84YL3Q)

#### Concepts
* [[Authentication explained]]
* [[Permissions explained]]
* [[Roles explained]]
* [[AuthUser explained]]
* [[Multi tenant explained]]
* [[Sharding explained]]
* [[How AuthP handles sharding]]
* [[How AuthP handles errors]]
* [Languages & cultures explained](https://github.com/JonPSmith/AuthPermissions.AspNetCore/wiki/Languages-&-cultures-explained)
* [[JWT Token refresh explained]]

#### Setup
* [[Setup Permissions]]
* [[Setup Authentication]]
* [[Startup code]]
   - [[SetupAspNetCoreAndDatabase]]
   - [[Configuring sharding]]
   - [[Securing the sharding data]]
* [[Setup the custom database feature]]
* [[JWT Token configuration]]
* [[Multi tenant configuration]]
   - [[Building a tenant change service]]

#### Usage
* [[Using Permissions]]
* [[Using JWT Tokens]]
* [[Creating a multi-tenant app]]
   - [[Extra help for shading‐only apps]]
   - [Admin access to tenant's data](https://github.com/JonPSmith/AuthPermissions.AspNetCore/wiki/Multi-tenant:-Admin-access-tenant-data)
* [[Supporting multiple languages]]
* [[Unit Test your AuthP app]]

#### Admin
* [[Three admin examples]]
* [[Roles admin service]]
* [[AuthUser admin service]]
* [[Single level Multi-Tenant]]
* [[Hierarchical Multi-Tenant]]
* [[Sharding: Move Tenant to database]]
* [[Multi tenant: Admin access tenant data]]
* [[Bulk Load admin]]

#### SupportCode
* [[Managing sharding databases]]
* [["Down for maintenance" feature]]
* [[Update claims on tenant change]]
* [[Invite new user service]]
* [[Sign up for a new tenant, with versioning]]
* [[Add New User adapter]]