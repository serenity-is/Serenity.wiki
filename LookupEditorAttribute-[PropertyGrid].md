[**namespace:** Serenity.ComponentModel] - [**assembly:** Serenity.Core]

This attribute can be used to add a lookup editor for data from an external table.

Attribute definition:

```cs
    public class LookupEditorAttribute : LookupEditorBaseAttribute
    {
        public LookupEditorAttribute(string lookupKey);
        //
        // Summary:
        //     If you use this constructor, lookupKey will be determined by [LookupScript] attribute
        //     on specified lookup type. If this is a row type, make sure it has [LookupScript]
        //     attribute on it.
        public LookupEditorAttribute(Type lookupType);
    }
```

Use:

As sou seen if you use the constructor with lookupType parameter, see also the [LookupScriptAttribute](LookupScriptAttribute [Extensibility]).

This editor gets data from the specified table and makes them available in a dropdown list.

```cs
    public sealed class CustomerRow : Row, IIdRow, INameRow
    {
        [...]

        [LookupEditor(typeof(EmployeeRow))]
        public Int32? LastContactedBy
        {
            get { return Fields.LastContactedBy[this]; }
            set { Fields.LastContactedBy[this] = value; }
        }

        [...]
```

![](https://y8vypq.by3302.livefilestore.com/y3m8HSjBsqsr9v7_-Oc6AMdZGqu77r9d3Hl70Ld48r4bWABSAqQeIzFjzdWsD-Wk_FMGAjP3zcm9jiQ3RLJcB3jHOfhxTqEp4z-EH97WrzOoZuddMfwC5Fud_2pVa9835riE54O37DYUtJqld1Uub9B8WAVKbO7FliTBGoPSM5x4oY?width=813&height=289&cropmode=none)

See also: 
* [LookupScriptAttribute](LookupScriptAttribute-%5BExtensibility%5D)
* [LookupIncludeAttribute](LookupIncludeAttribute-%5BMapping%5D)
