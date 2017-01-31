[**namespace:** Serenity.Data.ComponentModel] - [**assembly:** Serenity.Core]

This attribute can be used to change a basic matching for filtering. It affects both QuickFilter or the Edit Filter extension. It is still based on a [LookupScriptAttribute](LookupScriptAttribute [Extensibility]) or on a [Custom RowLookupScript](Customize RowLookupScript). It is useful when you don't need a LookupEditor in your form or if it is a dynamically Custom LookupScript based on an editable string field you want to filter.

**Attribute definition:**
````
public partial class LookupFilteringAttribute : CustomFilteringAttribute
    {
        public LookupFilteringAttribute(string lookupKey)
            : base("Lookup")
        {
            SetOption("lookupKey", lookupKey);
        }

        public LookupFilteringAttribute(Type lookupType)
            : base("Lookup")
        {
            var attr = lookupType.GetCustomAttribute<LookupScriptAttribute>(false);
            if (attr == null)
                throw new ArgumentOutOfRangeException("lookupType");

            SetOption("lookupKey", attr.Key);
        }

        public String IdField
        {
            get { return GetOption<String>("idField"); }
            set { SetOption("idField", value); }
        }
    }
````

**Usage:**

````
        [...]
        [DisplayName("Country"), Size(15), LookupFiltering("Northwind.CustomerCountry")]
        public String Country
        {
            get { return Fields.Country[this]; }
            set { Fields.Country[this] = value; }
        }
        [...]
````
You can see the results as in:

**QuickFilters**
![](https://i.imgsafe.org/0127a9f6f9.png)



**Filters**

![](https://i.imgsafe.org/0127c6a8de.png)



**Data From a StringEditor**

![](https://i.imgsafe.org/0127e095ed.png)

Example of usage in [CustomerRow.cs](https://github.com/volkanceylan/Serene/blob/master/Serene/Serene.Web/Modules/Northwind/Customer/CustomerRow.cs) and
a [Custom LookupScript Sample] (https://github.com/volkanceylan/Serene/blob/master/Serene/Serene.Web/Modules/Northwind/Customer/CustomerCountryLookup.cs)

Also see:
[Customize RowLookupScript](Customize RowLookupScript)