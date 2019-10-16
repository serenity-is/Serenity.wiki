For everyone that wants this feature, i like to share my implementation of it.

First Create a Interface:
```csharp
public interface IClonedRow
{
   Boolean? IsCloned { get; set; }
}
```

Change the XXXRow.cs signature
```csharp
...
public sealed class XXXRow : Row, IIdRow, INameRow, IClonedRow
...
```

Add Property to the XXXRow.cs 
```csharp
...
[NotMapped, NotFilterable, Hidden]
public bool? IsCloned
{
	get { return Fields.IsCloned[this]; }
	set { Fields.IsCloned[this] = value; }
}
...
```

Change the RowFields class accordingly
```csharp
...
public class RowFields : RowFieldsBase
{
	public BooleanField IsCloned;
	...
}
...
```

On your Form.cs
```csharp
public class YOUR_FORM {
    // ...
    public Boolean IsCloned { get; set; }
}
```

Override the method isCloneMode in XXXDialog.ts
```javascript
...
protected isCloneMode(): boolean {
	return this.entity.IsCloned;
}
...
```

Override the getCloningEntity in XXXDialog.ts
```javascript
...
protected getCloningEntity() {
	var clone = super.getCloningEntity();
	
	//indicate that this is a clone
	clone.IsCloned = true;

	return clone;
}
...

```

Override the afterLoadEntity in XXXDialog.ts
```javascript
...
protected afterLoadEntity() {
	super.afterLoadEntity();

	if (this.isCloneMode()) 
	{
		Q.notifyInfo("I'm a clone :) !!!");
	} 	 
    else if (this.isNew()) 
	{
		Q.notifyInfo("I'm a newborn :) !!!");
    } 
	else 
	{
		Q.notifyInfo("I exist already you can edit me :) !!!");
	}
}
...

```