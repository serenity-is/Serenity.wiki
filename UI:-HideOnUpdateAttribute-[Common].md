[**namespace:** Serenity.ComponentModel] - [**assembly:** Serenity.Core]

This attribute con be used to make invisible a field only when you are in **Update Mode**.

The field is not visible, but accessible from script side.

```cs
[BasedOnRow(typeof(Entities.XYZRow))]
public class XYZForm
{
    [HideOnUpdate]
    public String MyField { get; set; }

    [...]
```

See also: 
* [HideOnInsertAttribute](HideOnInsertAttribute-%5BCommon%5D)
* [HiddenAttribute](HiddenAttribute-%5BCommon%5D)
* [VisibleAttribute](VisibleAttribute-%5BCommon%5D)
