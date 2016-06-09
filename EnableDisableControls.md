### Enable/Disable a control programmatically (from xyzDialog)

Saltarelle version:
```cs
    EditorUtils.SetReadOnly(form.MyField, true)
```

TypeScript version:
```cs
    constructor() {
        super();

        // Add change event to control field
        this.form.EnableField.change(e =>
        {
            if (this.form.EnableField.value == 1)
                // Set read only to true for a field
                Serenity.EditorUtils.setReadOnly(this.form.TestField, true);
                
            if (this.form.EnableField.value == 2)
                // Set read only to false for a field
                Serenity.EditorUtils.setReadOnly(this.form.TestField, false);
        }
   );
```

### Enable/Disable a control anche lookup change selection
TypeScript version:
```cs
    constructor() {
        super();

        // Add change event to lookup field
        this.form.LookUpField.ChangeSelect2(e =>
        {
            // Set read only to true for a field
            Serenity.EditorUtils.setReadOnly(this.form.TestField, true);
        }
   );
```
