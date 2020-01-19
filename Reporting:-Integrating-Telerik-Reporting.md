# Integrating Telerik Reporting with Serenity

[Telerik Reporting](https://www.telerik.com/products/reporting.aspx) is a feature-rich reporting tool that allows you to quickly design and build great looking reports with ability to export as Excel/PDF/Image etc.

It is paid-for, and you can look at pricing [here](https://www.telerik.com/purchase/individual/reporting.aspx).

## Step 1: Download and add NuGet packages

Download the NuGet packages from your [Telerik dashboard](https://www.telerik.com/account/product-download).

```
Telerik.Reporting.14.0.20.115.nupkg
Telerik.Reporting.OpenXmlRendering.14.0.20.115.nupkg
```

***
**.NET Core Version**
```
Telerik.Reporting.Services.AspNetCore.14.0.20.115.nupkg
```

**MVC Version**
```
Telerik.Reporting.Services.WebApi
```
***

Create the following directory path in the root directory of your project (where YourAwesomeProject.sln is):

`pro-packages/telerik.reporting/14.0.20.115/`

Then place your `*.nupkg` files in this folder.

_Remember to add this line to your .gitignore file to make sure your packages are stored in your source control:_

`!/pro-packages/**`

### Install the packages
***
**.NET Core Version**

```
DocumentFormat.OpenXml
Telerik.Reporting
Telerik.Reporting.OpenXmlRendering
Telerik.Reporting.Services.AspNetCore
```

**MVC Version**

Add these references
```
Microsoft.AspNet.WebApi
Microsoft.AspNet.WebApi.Client
Microsoft.AspNet.WebApi.Core
Microsoft.AspNet.WebApi.WebHost
Telerik.Reporting
Telerik.Reporting.OpenXmlRendering
Telerik.Reporting.Services.WebApi
Telerik.Reporting.XpsRendering
```
***

## Step 2: Add Javascript libraries

In your `Scripts` directory, add a directory called `telerik`.

Inside this directory, add these files:

[telerikReportViewer](https://demos.telerik.com/reporting/api/reports/resources/js/telerikReportViewer)

[telerikReportViewer.kendo-14.0.20.115.min.js](https://demos.telerik.com/reporting/ReportViewer/js/telerikReportViewer.kendo-14.0.20.115.min.js)


## Step 3: Add a Report page to your project

Inside `Modules/Common/Reporting`

Pay special attention to the **s** when referring to Report and Reports.

Create a file called **ReportsPage.cshtml**, and put the contents of `ReportPage.cshtml` into it. 

Replace the contents of `ReportPage.cshtml` with

```cs
@model YourAwesomeProject.ReportTree

@{
    ViewData["Title"] = "Reports";
}
@section Head {
    <link href="http://kendo.cdn.telerik.com/2019.1.115/styles/kendo.common.min.css" rel="stylesheet" id="common-css" />
    <link href="http://kendo.cdn.telerik.com/2019.1.115/styles/kendo.blueopal.min.css" rel="stylesheet" id="skin-css" />
    <script src="~/Scripts/telerik/telerikReportViewer.kendo-14.0.20.115.min.js"></script>
    <script src="~/Scripts/telerik/telerikReportViewer"></script>

    <style>
        #reportViewer1 {
            clear: both;
            height: 400px;
        }
    </style>
}

<div id="reportViewer1">
    loading...
</div>

<script type="text/javascript">

    $(document).ready(function () {

        Q.initFullHeightGridPage($('#reportViewer1'));

        $("#reportViewer1")
            .telerik_ReportViewer({
                serviceUrl: "api/reports/",
                // Change this report file name to your own file name
                // This one is taken from Telerik's demo
                reportSource: {
                    report: "Report Catalog.trdp",
                    parameters: {}
                },
                viewMode: telerikReportViewer.ViewModes.INTERACTIVE,
                scaleMode: telerikReportViewer.ScaleModes.SPECIFIC,
                scale: 1.0,
                enableAccessibility: false,
            });
    });
</script>
```

At the bottom of `ReportController.cs`, add the following ActionResult:

```cs
        // Telerik Reports Page
        [Route("~/Reports")]
        // If you want specific permissions you can do something like:
        // [PageAuthorize(typeof(YourAwesomeProject.Entities.ReportRow))]
        public ActionResult Reports()
        {
            return View(MVC.Views.Common.Reporting.ReportPage);
        }
```


Create a file called **ReportsController.cs**, and add the following code:

***
**.NET Core Version**

```cs
namespace YourAwesomeProject
{
    using System.Collections.Generic;
    using System.IO;
    using System.Linq;
    using Microsoft.AspNetCore.Mvc;
    using Telerik.Reporting.Services;
    using Telerik.Reporting.Services.AspNetCore;
    using System.Net;
    using System.Net.Mail;
    using Telerik.Reporting.Cache.File;
    using System.Web.Hosting;
#if COREFX
    using Microsoft.AspNetCore.Hosting;
    using Serenity;
#endif

    [Route("api/reports")]
    public class ReportsController : ReportsControllerBase
    {
        static ReportServiceConfiguration configurationInstance;

        static ReportsController()
        {
#if COREFX
            var reportsPath = Path.Combine(Dependency.Resolve<IWebHostEnvironment>().ContentRootPath, @"App_Data", "Reports");
#else
            var appPath = HostingEnvironment.MapPath("~/");
            var reportsPath = Path.Combine(appPath, @"App_Data", "Reports");
#endif

            var resolver = new ReportFileResolver(reportsPath)
                .AddFallbackResolver(new ReportTypeResolver());

            configurationInstance = new ReportServiceConfiguration
            {
                HostAppId = "Html5DemoApp",
                Storage = new FileStorage(),
                ReportResolver = resolver
            };
        }

        // If you want to add a UserId or TenantId parameter to all your reports to protect sensitive data, uncomment the following two methods:

        //public override IActionResult CreateInstance(string clientID, [FromBody] ClientReportSource reportSource)
        //{
        //    reportSource.ParameterValues.Remove("TenantID");
        //    reportSource.ParameterValues.TryAdd("TenantID", Serenity.Authorization.TenantId);
        //    return base.CreateInstance(clientID, reportSource);
        //}

        //public override IActionResult GetParameters(string clientID, [FromBody] ClientReportSource reportSource)
        //{
        //    reportSource.ParameterValues.Remove("TenantID");
        //    reportSource.ParameterValues.TryAdd("TenantID", Serenity.Authorization.TenantId);
        //    return base.GetParameters(clientID, reportSource);
        //}

        public ReportsController()
        {
            this.ReportServiceConfiguration = configurationInstance;
        }

        [HttpGet("reportlist")]
        public IEnumerable<string> GetReports()
        {
#if COREFX
            var reportsPath = Path.Combine(Dependency.Resolve<IWebHostEnvironment>().ContentRootPath, @"App_Data", "Reports");
#else
            var appPath = HostingEnvironment.MapPath("~/");
            var reportsPath = Path.Combine(appPath, @"App_Data", "Reports");
#endif

            return Directory
                .GetFiles(reportsPath)
                .Select(path =>
                    Path.GetFileName(path));
        }
        protected override HttpStatusCode SendMailMessage(MailMessage mailMessage)
        {
            throw new System.NotImplementedException("This method should be implemented in order to send mail messages");
        }
    }
}
```

**MVC Version**

```cs
using System.IO;
using System.Net;
using System.Net.Mail;
using System.Web;
using System.Web.Hosting;
using System.Web.Mvc;
using Telerik.Reporting.Cache.File;
using Telerik.Reporting.Services;
using Telerik.Reporting.Services.WebApi;

namespace YourAwesomeProject
{
    public class ReportsController : ReportsControllerBase
    {
        static ReportServiceConfiguration configurationInstance;

        static ReportsController()
        {
            var appPath = HostingEnvironment.MapPath("~/");
            var reportsPath = Path.Combine(appPath, @"App_Data", "Reports");
            var resolver = new ReportFileResolver(reportsPath)
                .AddFallbackResolver(new ReportTypeResolver());

            configurationInstance = new ReportServiceConfiguration
            {
                HostAppId = "Html5DemoApp",
                Storage = new FileStorage(),
                ReportResolver = resolver,
            };
        }

        public ReportsController()
        {
            this.ReportServiceConfiguration = configurationInstance;
        }
    }
}
```
***

## Step 4: Add code to your app's initialisation

### .NET Core version

Inside your `Startup.cs` file add the following to the end of your `ConfigureServices` method.

```cs
            services.AddTransient(ctx => new ReportController());
```


### MVC Version

Add a file called `WebApiConfig.cs` inside your `App_Start` folder, with the following contents:

```cs
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web.Http;

namespace YourAwesomeProject
{
    public static class WebApiConfig
    {
        public static void Register(HttpConfiguration config)
        {
            config.Routes.MapHttpRoute(
                name: "DefaultApi",
                routeTemplate: "api/{controller}/{id}",
                defaults: new { id = RouteParameter.Optional }
            );

            Telerik.Reporting.Services.WebApi.ReportsControllerConfiguration.RegisterRoutes(config);
        }
    }
}

```

Modify your `Global.asax.cs` file

```cs
    using System.Web.Http;
```

Then add this middle line inside the `Application_Start` method:
```cs
            AreaRegistration.RegisterAllAreas();
            // Add this line
            WebApiConfig.Register(GlobalConfiguration.Configuration);
            FilterConfig.RegisterGlobalFilters(GlobalFilters.Filters);
```

## Step 5: Add a report connection string

### .NET Core version

Add a database connection to your appsettings.config file

```json
  "Data": {
    "Default": {
      "ConnectionString": "Server=(localdb)\\MsSqlLocalDB;Database=Serene_Default_v1;Integrated Security=true",
      "ProviderName": "System.Data.SqlClient"
    }
  },
  "ConnectionStrings": {
    "Telerik.Reporting.Examples.CSharp.Properties.Settings.TelerikConnectionString": {
      "ConnectionString": "Data Source=(local);Initial Catalog=AdventureWorks;Integrated Security=SSPI",
      "ProviderName": "System.Data.SqlClient"
    }
  },
  "Logging": "..."
```

### MVC Version

Add this to your Web.config
```xml
    <add name="Telerik.Reporting.Examples.CSharp.Properties.Settings.TelerikConnectionString" connectionString="Data Source=(local);Initial Catalog=AdventureWorks;Integrated Security=SSPI" providerName="System.Data.SqlClient" />
```
***

_Note that the connection string name `Telerik.Reporting.Examples.CSharp.Properties.Settings.TelerikConnectionString` comes from the demos and is used by the demo reports. During installation you can choose to add a demo database where it sets up an AdventureWorks database for you._

## Step 6: Test it out
Inside the `ReportsController.cs` we set the `reportsPath` variable to `App_Data/Reports`. 

Place your report (.trdp) files in this folder, and be sure to reference the correct initial page in the `ReportPage.cshtml` file (check the comments in it).

Run your app and add `/Reports` to the path and you should be able to run and download some fancy reports!

