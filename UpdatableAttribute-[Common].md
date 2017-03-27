[**namespace:** Serenity.ComponentModel] - [**assembly:** Serenity.Core]

This attribute con be used to make a field updatable or not. This attribute is applicable on entity row, colunms or form level.

It the field is Updatable(false) the field will be updated only in insert mode.

```cs
public class UpdatableAttribute : Attribute
{
    public UpdatableAttribute(bool updatable = true);

    public bool Value { get; }
}
```

Use

```cs
public class XYZForm
{
   [Updatable(false)]
   public Int32 IdCode { get; set; }
```

See also: 
* [Flags Enumeration - Updatable flag](FieldFlags-Enumeration#updatable-flag-see-updatableattribute)
* [InsertableAttribute](InsertableAttribute-%5BCommon%5D)
* [VisibleAttribute](VisibleAttribute-%5BCommon%5D)
* [HideOnInsertAttribute](HideOnInsertAttribute-%5BCommon%5D)
* [HideOnUpdateAttribute](HideOnUpdateAttribute-%5BCommon%5D)
