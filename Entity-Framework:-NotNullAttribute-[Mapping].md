[namespace: Serenity.ComponentModel] - [assembly: Serenity.Core]

This attribute con be used to make a field NotNull. This attribute is applicable on entity row, colunms or form level.

It the field is NotNull the field will be NotNull.

Use
//...
```cs
[DisplayName("Title"),NotNull]


public String Title
{
get { return Fields.Title[this]; }
set { Fields.Title[this] = value; }
}


```
