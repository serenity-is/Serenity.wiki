# Fixed navigation items
In Serene, you can add navigation items into the left navigation by using assembly attributes NavigationMenu and NavigationLink. If the navigation items are fixed, those attributes are good enough and we should use them by default.

> When Sergen generate code, it also generate those attributes on top of {EntityName}Page.cs for each entity. We should move all navigation attributes for each module to one file, e.g. {Modules}/{ModuleName}/{ModuleName}Navigation.cs, so that we can handle and maintain the navigation more easily.

# Dynamic navigation items 
From version 2.6.2 of Serenity/Serene, we have ability to inject dynamic navigation items through INavigationItemSource interface. You may want to add some navigation items based on user defined data, e.g. user defined folders under Inbox item. To archive this, just define a class that's derived from INavigationItemSource interface.
## Examples 1. Add product categories as dynamic navigation items
Add DynamicNavigationSample class to the file \Modules\BasicSamples\BasicSamplesNavigation.cs as bellow

```c#
using System.Collections.Generic;
using Serenity.Navigation;
using Serenity.Data;
using Serenity.Services;

[assembly: NavigationMenu(7900, "Basic Samples", icon: "icon-magic-wand")]

public class DynamicNavigationSample : INavigationItemSource
{
    public List<NavigationItemAttribute> GetItems()
    {
        var items = new List<NavigationItemAttribute>
        {
            new NavigationMenuAttribute(7970, "Basic Samples/Dynamic Navigation", "icon-paper-plane")
        };

        // Add product categories as dynamic navigation items for demo purpose
        using (var connection = SqlConnections.NewByKey("Northwind"))
        {
            // Get top 9 product categories
            var categories = new Serene.Northwind.Repositories.CategoryRepository().List(connection, new ListRequest { Take = 9 }).Entities;            
            foreach (var category in categories)
                items.Add(new NavigationLinkAttribute(7970, "Basic Samples/Dynamic Navigation/" + category.CategoryName,
                    typeof(Serene.Northwind.Pages.CategoryController), icon: "icon-folder-alt"));
        }

        return items;
    }
}
```