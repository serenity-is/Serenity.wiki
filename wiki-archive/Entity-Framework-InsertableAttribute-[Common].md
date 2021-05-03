[**namespace:** Serenity.ComponentModel] - [**assembly:** Serenity.Core]

This attribute con be used to make a field insertable or not. This attribute is applicable on entity row or form level.

```cs
public class InsertableAttribute: Attribute
{
    public InsertableAttribute(bool insertable = true);

    public bool Value { get; }
}
```

Use 

```cs
[BasedOnRow(typeof(Entities.XYZRow))]
public class XYZForm
{
    [Insertable(false)]
    public Int32 IdCode { get; set; }

    [...]
```

See also: 
* [Flags Enumeration - Insertable flag](FieldFlags-Enumeration#insertable-flag-see-insertableattribute)
* [UpdatableAttribute](UpdatableAttribute-%5BCommon%5D)
* [VisibleAttribute](VisibleAttribute-%5BCommon%5D)
* [HideOnInsertAttribute](HideOnInsertAttribute-%5BCommon%5D)
* [HideOnUpdateAttribute](HideOnUpdateAttribute-%5BCommon%5D)
