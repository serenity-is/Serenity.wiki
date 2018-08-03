Because many people ask for multitenancy with separate database per customer, instead a classic multitenancy with TenantId, I've created this page to answer and clear process using IIS location functionality.

Based on this https://github.com/volkanceylan/Serenity/issues/3661 and https://serverfault.com/questions/713152/how-can-i-split-out-connection-strings-for-an-iis-site-but-maintain-a-shared-ap

If your goal is one application with multiple database for different customer, you can use location functionality of IIS. 
To obation this, you have to extrapolate the connection string from your Web.config. You have to deploy application with a super directory that contain a Web.config with connection strings and another folder with your App and the Web.config without connection strings. An image can clear this concept:

![](https://xsw9ma.db.files.1drv.com/y4mTpfBUrllhbeb2uVj9SyBDiU5r68ka8svBzXwBDJnUaM0_s9Swx7ESgGa5qA4bOpE-0WkEWgBAyQSLCeKRae3AfPwOxW-0BMgicD1sJ_E-GGZc_QqzsFxFKX5bzJTdPJe1Ah5CcUVLvoguJghDISAUN2EvQhpxh9PmpzgN2snShj0EOTUOBk5zM0pIL3fE6PLx-2nsOXmT1YCQv70CXgSng?width=185&height=265&cropmode=none)

This first Web.config under wwwroot contain connection string

```xml
<?xml version="1.0" encoding="utf-8"?>
<!--<?xml version="1.0" encoding="utf-8"?>-->
<!--
  For more information on how to configure your ASP.NET application, please visit
  http://go.microsoft.com/fwlink/?LinkId=169433
  -->
<configuration>
  <location path="Customer1">
    <connectionStrings>
      <add name="Default" connectionString="xxx.... first database default" />
      <add name="SWData" connectionString="xxx.... first database data" />
    </connectionStrings>
  </location>
  <location path="Customer2">
    <connectionStrings>
      <add name="Default" connectionString="xxx.... second database default" />
      <add name="SWData" connectionString="xxx.... second database data" />
    </connectionStrings>
  </location>
  <location path="Customer3">
    <connectionStrings>
      <add name="Default" connectionString="xxx.... third database default" />
      <add name="SWData" connectionString="xxx.... third database data" />
    </connectionStrings>
  </location>
</configuration>
```

Under your application folder is second Web.config, with all configurations except connection strings

![](https://ycw9ma.db.files.1drv.com/y4m__FkXdTLZEMBRxVPuxSkBtaMbd-Im-azcU8YTcc_PRmnjxA3X37MP2L5wEnSMmTXrwiP8P39m0BJzOVy5k0atYGWBkLvNdv999IytXHM4B7pyV2g00AQZGHy6-TvKvtmLwOL8KOTQdx2Bl0ZnI9J2wU2Nicx2-Eoze9LuTrq64QnVe0wAyQlSbH2JOiUHllWLlKpZojEf-I2jXTaF4n5yQ?width=214&height=305&cropmode=none)

Now have to set virtual folder for IIS. If your application is www.myapp.cloud a virtual directory is www.myapp.cloud\Customer1 (that match with <location path="Customer1">) and so on.

In Azure go under web app application settings, virtual directory and set it

First virtual path:
Virtual Path = /Customer1
Physical Path = \site\wwwroot\yourapp
Type = Application

Second virtual path:
Virtual Path = /Customer2
Physical Path = \site\wwwroot\yourapp
Type = Application

Users that use the link www.myapp.cloud\Customer1 use first database, user that use link the link www.myapp.cloud\Customer2 use second database, and so on.

 