(from the official guide)

[**namespace:** Serenity.Data.Mapping] - [**assembly:** Serenity.Data]

Serenity has a set of field flags that controls field behavior.

```cs
public enum FieldFlags
{
   None = 0,
   Insertable = 1,
   Updatable = 2,
   NotNull = 4,
   PrimaryKey = 8,
   AutoIncrement = 16,
   Foreign = 32,
   Calculated = 64,
   Reflective = 128,
   ClientSide = 256,
   Trim = 512,
   TrimToEmpty = 512 + 1024,
   DenyFiltering = 2048,
   Unique = 4096,
   Default = Insertable | Updatable | Trim,
   Required = Default | NotNull,
   Identity = PrimaryKey | AutoIncrement | NotNull
}
```

An ordinary table field has Insertable, Updatable and Trim flags set by default which corresponds to Default combination flag.

See also: [SetFieldFlagsAttribute](SetFieldFlagsAttribute [Mapping])
