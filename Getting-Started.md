We wanted to make using Dapper.SimpleSave similar to using Dapper so, just like loading data with Dapper's API, you save objects by calling extension methods on IDbConnection.

Here's what you need to do to get up and running:

1. Add the [[Dapper.SimpleSave Nuget package|https://www.nuget.org/packages/Dapper.SimpleSave]] to your solution, and include it in any projects where you need to use it. The easiest way to do this is via the [[Package Manager Dialog in Visual Studio 2013 or 2015|http://docs.nuget.org/consume/package-manager-dialog]]. To get to this, right-click your solution in **Solution Explorer**, then click **Manage Nuget Packages for Solution**.

![Visual Studio Nuget package manager dialogs](images/NugetInstall.png)

2. Import the Dapper.SimpleSave namespace in any source files where you want to use Dapper.SimpleSave.

3. Decorate any DAOs or other objects you want to save to the database with appropriate [[SimpleSave attributes|Configuring-the-behaviour-of-Dapper.SimpleSave-with-attributes]]. [[Take a look at our first example|Saving-data-to-a-database]] to get you started.

4. Call extension methods on IDbConnection to save objects. We provide `Create<T>`, `CreateAll<T>`, `Update<T>`, `UpdateAll<T>`, `Delete<T>`, `DeleteAll<T>`, `SoftDelete<T>` and `SoftDeleteAll<T>`. Check out the [[extension method reference|Extension-method-reference]] for more information.
