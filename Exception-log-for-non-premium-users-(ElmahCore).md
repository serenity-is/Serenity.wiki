Elmah Core github page [ElmahCore](https://github.com/ElmahCore/ElmahCore)

only two simple steps to add it in your application


install ElmahCore into the project from NuGet Package

add the following code in ConfigureServices of Startup.cs


```csharp
services.AddElmah<SqlErrorLog>(options =>
{
    options.OnPermissionCheck = context => context.User.Identity.IsAuthenticated;
    options.ApplicationName = "QmtPlus";
    options.ConnectionString = Configuration.GetValue<string>("Data:Default:ConnectionString");
    options.SqlServerDatabaseTableName = "ErrorsAndExceptions";
    options.Path = "Exceptions";
});
```


Add the follwoing code in Configure section of Startup.cs

`app.UseElmah();`

shoud be added after 
`app.UseAuthorization();`


Exception Dashboard can be accessed from your_url/Exceptions
