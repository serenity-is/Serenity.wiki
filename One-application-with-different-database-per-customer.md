Because most people ask for multitenancy with separate database per customer, instead a classic multitenancy with TenantId, I create this page to answer and clear process.

Based on this https://github.com/volkanceylan/Serenity/issues/3661 and https://serverfault.com/questions/713152/how-can-i-split-out-connection-strings-for-an-iis-site-but-maintain-a-shared-ap

I your target is one application with multiple database for different user, you can use location functionality of IIS. 
For obation this, you have to estrapolate the connection string from your Web.config. You have to deploy application with a super directory that contain a Web.config with connection string and another folder with your app and another Web.config (without connection string).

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
  <location path="FirstUser">
    <connectionStrings>
      <add name="Default" connectionString="xxx.... first database default" />
      <add name="SWData" connectionString="xxx.... first database data" />
    </connectionStrings>
  </location>
  <location path="SecondUser">
    <connectionStrings>
      <add name="Default" connectionString="xxx.... second database default" />
      <add name="SWData" connectionString="xxx.... second database data" />
    </connectionStrings>
  </location>
  <location path="ThirdUser">
    <connectionStrings>
      <add name="Default" connectionString="xxx.... third database default" />
      <add name="SWData" connectionString="xxx.... third database data" />
    </connectionStrings>
  </location>
</configuration>
```