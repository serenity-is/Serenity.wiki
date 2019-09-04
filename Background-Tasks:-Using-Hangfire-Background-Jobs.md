# Using Hangfire Background Jobs with Serenity

If you want to run background jobs with Serenity and would like to make use of [Hangfire](https://www.hangfire.io/) then this is a handy guide to get you started.

## Step 1: Add NuGet packages

### If you're using ASP.NET
```
Hangfire.AspNet
Hangfire.Core
Hangfire.SqlServer
Microsoft.Owin
Microsoft.Owin.Host.SystemWeb
Owin
```

### If you're using .NET Core
```
Hangfire.AspNetCore
Hangfire.Core
Hangfire.Dashboard.Authorization
Hangfire.SqlServer
```

## Step 2: Configure Startup.cs

### If you're using ASP.NET
Add a file `Startup.cs` in `App_Start`

```cs
using Hangfire;
using Hangfire.SqlServer;
using Microsoft.Owin;
using Owin;
using Serenity;
using Serenity.Data;
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Web;

[assembly: OwinStartup(typeof(Onebase.Startup))]

namespace YourAwesomeProject
{
    public class Startup
    {
        private IEnumerable<IDisposable> GetHangfireServers()
        {
            GlobalConfiguration.Configuration
                .SetDataCompatibilityLevel(CompatibilityLevel.Version_170)
                .UseSimpleAssemblyNameTypeSerializer()
                .UseRecommendedSerializerSettings()
                // Reference the Default connection. If you want to add a new connection to 
                // Hangfire's database then remember to add this connection in your Web.config
                .UseSqlServerStorage(SqlConnections.GetConnectionString("Default").ConnectionString,
                    new SqlServerStorageOptions
                    {
                        CommandBatchMaxTimeout = TimeSpan.FromMinutes(5),
                        SlidingInvisibilityTimeout = TimeSpan.FromMinutes(5),
                        QueuePollInterval = TimeSpan.Zero,
                        UseRecommendedIsolationLevel = true,
                        UsePageLocksOnDequeue = true,
                        DisableGlobalLocks = true
                    });

            yield return new BackgroundJobServer();
        }

        public void Configuration(IAppBuilder app)
        {
            var options = new DashboardOptions
            {
            	// You can add your own rules here, feedback welcome
                Authorization = new[] {
                    new AuthorizationFilter() {
                        Users = "admin"
                    }
                },
                AppPath = VirtualPathUtility.ToAbsolute("~")
            };

            app.UseHangfireAspNet(GetHangfireServers);
            app.UseHangfireDashboard("/jobs", options);

            // Setting up some example jobs
            // BackgroundJob.Enqueue<Common.Jobs.SimpleJob>(job => job.Run());
            // RecurringJob.AddOrUpdate<Common.Jobs.SimpleJob>(job => job.Run(), Cron.Hourly);
            // RecurringJob.AddOrUpdate<Common.Jobs.SimpleJob>(job => job.Run(), "0 * * * *");
        }
    }
}
```

### If you're using .NET Core
Edit `Startup.cs` in `Initialization`

```cs
// .......
using Hangfire;
using Hangfire.SqlServer;
using Hangfire.Dashboard;
using Hangfire.Annotations;
// .......
        public void ConfigureServices(IServiceCollection services)
        {
// .......
            services.AddHangfire(configuration => configuration
                .SetDataCompatibilityLevel(CompatibilityLevel.Version_170)
                .UseSimpleAssemblyNameTypeSerializer()
                .UseRecommendedSerializerSettings()
                // Reference the Default connection. If you want to add a new connection to 
                // Hangfire's database then remember to add this connection in your appsettings.json                
                .UseSqlServerStorage(SqlConnections.GetConnectionString("Default").ConnectionString, new SqlServerStorageOptions
                {
                    CommandBatchMaxTimeout = TimeSpan.FromMinutes(5),
                    SlidingInvisibilityTimeout = TimeSpan.FromMinutes(5),
                    QueuePollInterval = TimeSpan.Zero,
                    UseRecommendedIsolationLevel = true,
                    UsePageLocksOnDequeue = true,
                    DisableGlobalLocks = true
                })
            );

            // Add the processing server as IHostedService
            services.AddHangfireServer();
        } // end of ConfigureServices

        // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
        public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory, IAntiforgery antiforgery)
        {
// .......
            app.UseHangfireDashboard("/jobs", new DashboardOptions()
            {
                Authorization = new[] { new CustomAuthorizeFilter() }
            });

            // Setting up some example jobs
            // BackgroundJob.Enqueue<Common.Jobs.SimpleJob>(job => job.Run());
            // RecurringJob.AddOrUpdate<Common.Jobs.SimpleJob>(job => job.Run(), Cron.Hourly);
            // RecurringJob.AddOrUpdate<Common.Jobs.SimpleJob>(job => job.Run(), "0 * * * *");

            DataMigrations.Initialize();
        } // end of Configure

        public class CustomAuthorizeFilter : IDashboardAuthorizationFilter
        {
            public bool Authorize([NotNull] DashboardContext context)
            {
                return Authorization.HasPermission(Administration.PermissionKeys.Security);
            }
        }
```

## Step 3: Add a Navigation Item
`Modules/Administration`, update `AdministrationNavigation.cs`

```cs
[assembly: NavigationLink(9000, "Administration/Background Jobs", url: "~/jobs", permission: YourAwesomeProject.Administration.PermissionKeys.Security, icon: "fa-refresh")]
```

## Step 4: Create a Simple Job
Add a folder in `Modules/Common` called `Jobs`

Create a file called `SimpleJob.cs`, with the following contents:

```cs
using Serenity;
using System;

namespace YourAwesomeProject.Common.Jobs
{
    public class SimpleJob
    {
        public void Run()
        {
            new Exception("Hello Serenity from Hangfire!").Log();
        }
    }
}
```

## Step 5: Test it out
Uncomment the example jobs in your `Startup.cs`.
```cs
            // Setting up some example jobs
            BackgroundJob.Enqueue<Common.Jobs.SimpleJob>(job => job.Run());
            RecurringJob.AddOrUpdate<Common.Jobs.SimpleJob>(job => job.Run(), Cron.Hourly);
            RecurringJob.AddOrUpdate<Common.Jobs.SimpleJob>(job => job.Run(), "0 * * * *");
```

Run your project, and access the jobs dashboard under your Administration navigation menu.