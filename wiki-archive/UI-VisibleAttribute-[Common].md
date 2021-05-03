[**namespace:** Serenity.ComponentModel] - [**assembly:** Serenity.Core]

This attribute can be used to make visible or invisible a field. This attribute is applicable on entity row, colunms or form level.

```cs
// This make invisible the field in column and in form
public class CustomerRow : Row
{
   [Visible(false)]
   public string StreetAddress
   {
      get { return Fields.StreetAddress[this]; }
      set { Fields.StreetAddress[this] = value; }
   }
}
```

or

```cs
// This make invisible the field only in column 
public class CustomerColumns
{
   [Visible(false)]
   public string StreetAddress { get; set; }

```

or

```cs
// This kae invisible the field only in form
public class CustomerForm
{
   [Visible(false)]
   public string StreetAddress { get; set; }

```

See also: 
* [HiddenAttribute](HiddenAttribute-%5BCommon%5D)
* [HideOnInsertAttribute](HideOnInsertAttribute-%5BCommon%5D)
* [HideOnUpdateAttribute](HideOnUpdateAttribute-%5BCommon%5D)
