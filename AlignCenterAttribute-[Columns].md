[**namespace:** Serenity.ComponentModel] - [**assembly:** Serenity.Core]

This attribute can be used on a column field to specify the center alignment for column text. If not alignment attribute is defined, the alignment is left.

Attribute definition:

```cs
    public class AlignCenterAttribute : AlignmentAttribute
    {
        public AlignCenterAttribute();
    }
```

Use

```cs
    public class ProductColumns
    {
        [AlignCenter]
        public String ProductID { get; set; }
        [AlignCenter]
        public String ProductName { get; set; }

        [...]
```

See also: 
* [AlignRightAttribute](AlignRightAttribute-%5BColumns%5D)
