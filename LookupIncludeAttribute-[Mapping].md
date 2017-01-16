[**namespace:** Serenity.Data.Mapping] - [**assembly:** Serenity.Data]

This attribute can be used to make a field that is not included by default in lookup scripts available at client side for lookup.

```cs
public sealed class CustomerRow : Row, IIdRow, INameRow
{
    [...]

    [LookupInclude]
    public String CompanyName
    {
       get { return Fields.CompanyName[this]; }
       set { Fields.CompanyName[this] = value; }
    }

    [...]
```

See also: 
* [How to setup cascaded editors](https://volkanceylan.gitbooks.io/serenity-guide/content/howto/how_to_setup_cascaded_editors.html)
