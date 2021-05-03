(from the official guide)

[**namespace:** Serenity.Data.Mapping] - [**assembly:** Serenity.Data]

This is a combination of [PrimaryKey](FieldFlags Enumeration##primarykey-flag-see-primarykeyattribute), [AutoIncrement](FieldFlags-Enumeration#autoincrement-flag-see-autoincrementattribute) and [NotNull](FieldFlags Enumeration#notnull-flag-see-notnullattribute) flags, which is common for identity columns.

```cs
public sealed class CustomerRow : Row, IIdRow, INameRow
{
   [DisplayName("ID"), Identity]
   public Int32? ID
   {
      get { return Fields.ID[this]; }
      set { Fields.ID[this] = value; }
   }
```
