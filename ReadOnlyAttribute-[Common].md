[**namespace:** System.ComponentModel] - [**assembly:** System.dll]

This attribute con be used to make a field read-only or not. This attribute is applicable on entity row or form level.

```cs
public class XYZForm
{
    [ReadOnly]
    public Int32 IdCode { get; set; }

    [...]
```

See also: 
* [InsertableAttribute](InsertableAttribute-%5BCommon%5D)
* [UpdatableAttribute](UpdatableAttribute-%5BCommon%5D)
