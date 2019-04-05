(from the official guide)

[**namespace:** Serenity.Data.Mapping] - [**assembly:** Serenity.Data]

**OBSOLETE**: Use NotMapped instead.

Corresponds to an unmapped field in Serenity entities. They don't have a corresponding field in database table.

These kinds of fields can be used for temporary calculation, storage and transfer on client and service layers.


```cs
public sealed class CustomerRow : Row, IIdRow, INameRow
{
   [NotesEditor, ClientSide]
   public List<NoteRow> NoteList
   {
      get { return Fields.NoteList[this]; }
      set { Fields.NoteList[this] = value; }
   }

```

See also: 
* [Flags Enumeration - Primay key flag](FieldFlags-Enumeration#clientside-flag-see--clientside)
