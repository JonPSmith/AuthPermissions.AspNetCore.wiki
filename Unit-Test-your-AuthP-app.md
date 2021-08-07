If you want to unit test your application code, and that code relies on the AuthP features you have some options:

1. Most services have an interface, so you can [stub out](https://www.tutorialspoint.com/software_testing_dictionary/stub.htm) the interface with your own code. This is the best way to unit test your application.
2. You can use AuthP's `SetupForUnitTestingAsync` extension at the end of the configuration of an AuthP setup. This is much more complex, but you are now testing against the actual AuthP library.

Stubbing is a known approach, but if you really want to against the actual AuthP library, then read the following information.

## Setting up AuthP in an unit test.

You would create the same sort of setup as you have in your application, but with these differences:

- I suggest you use an in-memory database, i.e. use the `UsingInMemoryDatabase` extension method.
- You might want to seed the AuthP's database with by using the The [Bulk Load methods](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/docs/setup/startup.md#bulk-load) to quickly set up the AuthP parts of the application. Alternatively you could use the admin services after the setup.
- The last method in the setup of the AuthP code should be `SetupForUnitTestingAsync`. This will:
  1. Build the `ServiceProvider` which contains all the AuthP's services (which is returned).
  2. Then it creates the AuthP database using EF Core's `EnsureCreatedAsync` method.
  3. It applied any Bulk Load methods to seed the AuthP's database.
  4. It returns the built `ServiceProvider` so that can access the services in the AuthP library.

## Example of how to set up a unit test

Look at the [UnitTestExample](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/Test/UnitTests/TestExamples/UnitTestExample.cs) for an example of using the `SetupForUnitTestingAsync` method to set up AuthP for testing.

_NOTE: Other unit tests in that folder have more complex unit tests - check them out if you need a deeper look inside your application using AuthP._ 

