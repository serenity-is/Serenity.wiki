**Basic Building Blocks Series:**
Within the basic building blocks series over time I will add all the little things which someone who just starts with Serenity Framework would have to spend a lot of time figuring it out him/herself.

**What you get with this article:**

From Client-Side, you can request a value out of a record of a table (different from the current entity) from the Database on the Server-Side and transport it from server-side to client-side.

----------

**Note:**
this principle can be used to transport any data from client-side to server-side and retrieve an answer back to client-side

----------

> **Per Serenity team advice March 2024**

> ![image](https://github.com/serenity-is/Serenity/assets/88156108/77711e58-7484-48fd-b3d2-f8f2462ac8d5)

> However, the basic idea (having an AppSetting table in the database, so that some application-wide settings can be edited as a normal Administrative page by users, rather than in a config file such as appsettings.json, is still very valid, and the client-side retrieval mechanism can be updated, as Volkanceylan has indicated. AppSettings is a good use cache for a Cache entry, and can be treated similarly to UserDataScript, as he went on to suggest.


----------

For our example, we will have a settings table where we store application-wide settings of which we want to fetch a specific setting from the client-side.  

**(1)** Create the settings table on your SQL backend. I use a Microsoft SQL 2016 Backend here.
```SQL
USE [<yourDB>]
GO

/****** Object:  Table [dbo].[Settings]    Script Date: 29.09.2018 12:13:25 ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE TABLE [dbo].[Settings](
	[SettingId] [int] IDENTITY(1,1) NOT NULL,
	[SettingName] [nvarchar](max) NOT NULL,
	[SettingValue] [nvarchar](max) NOT NULL,
	[SettingDescription] [nvarchar](max) NULL,
 CONSTRAINT [PK_Settings] PRIMARY KEY CLUSTERED 
(
	[SettingId] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]
GO
```
**(2)** Import the settings table with **sergen**.

**(3)** Add a new setting with the following data:
* SettingName = TestSetting1
* SettingValue = MySettingValue

**(4)** Create a temporary fake table called Generic which has an ID and a name field (we only use this to auto-create an additional endpoint and let sergen do the heavy work for us):

```sql
USE [<yourDB>]
GO

/****** Object:  Table [dbo].[Generic]    Script Date: 29.09.2018 12:22:31 ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE TABLE [dbo].[Generic](
	[GenericID] [int] IDENTITY(1,1) NOT NULL,
	[GenericName] [nvarchar](max) NULL,
 CONSTRAINT [PK_Generic] PRIMARY KEY CLUSTERED 
(
	[GenericID] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]
GO
```

**(5)** Use sergen to create a new module. Put it under "Common" like this:

![sergen](https://user-images.githubusercontent.com/2699447/46244747-09849600-c3d3-11e8-9bca-3a5313fd3c10.png)

------------
**Hint:** With older (e.g. V2.9.x) sergen versions, you had the possibility to only generate certain files. In our case, we only need xyzEndpoint.cs and xyzRepository.cs. If your sergen does not anymore provide the option to select which files are generated, please delete the unneccessary files by hand from your project.

------------

**(6)** Modify your new GenericEndpoint.cs

1. **Remove** all endpoints like **Create, Update, delete**, etc
2. **Change** the endpoint type **from ServiceEndpoint to Controller** like this:

before:
```cs
    public class GenericController : ServiceEndpoint
```
after:
```cs
    public class GenericController : Controller
```
**Hint:** This gives us a standard asp.net MVC controller which we can access with standard jQuery Ajax.

Add the following endpoint within **GenericEndpoint.cs**:
```cs
        [HttpPost]
        public ActionResult GetSettingValue(string SettingName)
        {
            //String output = (ManageSettings.GetSettingValue(SettingName)).Replace(@"\","/");
            String output = ManageSettings.GetSettingValue(SettingName);
            return Json(new { result = output }, JsonRequestBehavior.AllowGet);
        }
```
**Hint:** There will be an error, showing that ManageSettings does not exist. That's correct for now as we will add this funtionality in a moment.

**(7)** Create the ManageSettings class like this:

1. Under /Common/Helpers/ create a new class file calles **ManageSettings.cs** with following content:
```cs
using Serenity.Data;
using System.Data;
using System.Linq;

using mySettingsRow = <your project>.<your Module>.Entities.SettingsRow;


namespace <your project>.Modules.Common.Helpers
{
    public class ManageSettings
    {
     
        public static string GetSettingValue(string SettingName)
        {
            var connection = SqlConnections.NewFor<mySettingsRow>();

            var row = new mySettingsRow();
            if (new SqlQuery().From(row)
                .Select(mySettingsRow.Fields.SettingName, mySettingsRow.Fields.SettingValue)
                .Where(mySettingsRow.Fields.SettingName == SettingName)
                .GetSingle(connection))
            {
                return row.SettingValue;
            }

            return null;
        }

    }

}
```
**(8)** Create a client-side helper function which we can use anytime we want to retrieve a specific setting from the server-side.

For this, do this:

1. Under /Common/Helpers/ create a new Typescript file, called Settinghelper.ts with the following content:
```ts
namespace <your project>.SettingHelper {

    export function GetsettingValue(SettingName: string) {

        let myresult = "";
        let ServiceEndpoint = "/services/" + <your Project>.Common.GenericService.baseUrl + "/GetSettingValue";

        $.ajax({
            type: "post",
            dataType: "json",
            async: false,
            url: ServiceEndpoint,
            data: { 'SettingName': SettingName } ,
            success: function (response) {

                if (response instanceof Object) {
                    var json = response;
                }
                else {
                    var json = $.parseJSON(response);
                }

                var output = json['result'];
                myresult = output;


            }.bind(this),
            error: function (jqxhr, textStatus, error) {
                var err = textStatus + ", " + error;
                alert("Error! " + err);
            }

        });

        return myresult;
   
    }

}
```

**(9)** Call the Helper function within a button's click event from within xyzDialog.ts

To retrieve the value of our setting "TestSetting1" on the client-side at the click of a button from within xyzDialog, add the following code to your xyzDialog.ts:
```ts
protected getToolbarButtons() {
            var buttons = super.getToolbarButtons();
			
			// *** Create DemoFetch Button ***
            buttons.push(
                {
                    title: "Setting Fetcher",
                    cssClass: 'settingFetcher-button',
                    onClick: () => {

						let MySetting = "TestSetting1";
                        let MySettingValue = SettingHelper.GetsettingValue(MySetting);
                        
                        Q.notifySuccess(MySetting + " has value of: " + MySettingValue);
                    },
                });
				
}
```

**Conclusion:** With this you can send a value (SettingName) from client-side to server-side and send a value from server-side back to client-side.

-----------
**Please note:** We didn't use Genericrepository.cs as for our demo this would be overkill. But if you have bigger actions on the server side to retrieve your data which you want to send back to client-side, consider putting them within GenericRepository.cs and call them from within GenericEndpoint.cs

-----------
