Elmah Core github page [ElmahCore](https://github.com/ElmahCore/ElmahCore)

only two simple steps to add it in your application

add the following code in ConfigureServices of Startup.cs

`           services.AddElmah<SqlErrorLog>(options =>
            {
                options.OnPermissionCheck = context => context.User.Identity.IsAuthenticated;
                options.ApplicationName = "QmtPlus";
                options.ConnectionString = Configuration.GetValue<string>("Data:Default:ConnectionString");
                options.SqlServerDatabaseTableName = "ErrorsAndExceptions";
                options.Path = "Exceptions";
                
            });`

Add the follwoing code in Configure section of Startup.cs
shoud be added after 
`app.UseAuthorization();`
`app.UseElmah();`

