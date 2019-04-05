[**namespace:** Serenity.ComponentModel] - [**assembly:** Serenity.Core]

This attribute can be used on a column field to specify the right alignment for column text. If not alignment attribute is defined, the alignment is left.

Attribute definition:

```cs
    public class AlignRightAttribute : AlignmentAttribute
    {
        public AlignRightAttribute();
    }
```

Use

```cs
    public class ProductColumns
    {
        [AlignRight]
        public String ProductID { get; set; }
        [AlignRight]
        public String ProductName { get; set; }

        [...]
```

See also: 
* [AlignCenterAttribute](AlignCenterAttribute-%5BColumns%5D)
