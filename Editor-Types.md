# Editor Types

A list of all editor types found in the Serenity Platform. If you know of any editor that is not listed here, feel free to update this page.

* [DateTimeEditor](https://github.com/volkanceylan/Serenity/wiki/Editor-Types#datetimeeditor)
* [TextAreaEditor](https://github.com/volkanceylan/Serenity/wiki/Editor-Types#textareaeditior)
* [HtmlContentEditor](https://github.com/volkanceylan/Serenity/wiki/Editor-Types#HtmlContentEditor)

## DateTimeEditor
### Description
This editor is used to create a calendar style to pick a date that is then entered into a text box. It also uses a clock to the right side used to pick the time of entry. 

![Clock to the right side](http://imageshack.com/a/img921/9283/St7Y8u.png)

Clicking on clock image, the editor sets current time

![Set current time](http://imageshack.com/a/img921/561/VWtmaL.png)

### Implementation
```cs
[BasedOnRow(typeof(Entities.OrderRow))]
public class OrderForm
{
   [DateTimeEditor]
   public DateTime OrderDate { get; set; }
```

Use DefaultValue("now") to set the current date time when add new record.

```cs
[BasedOnRow(typeof(Entities.OrderRow))]
public class OrderForm
{
   [DefaultValue("now"), DateTimeEditor]
   public DateTime OrderDate { get; set; }
```


### Parameters
```cs
public class DateTimeEditorAttribute : CustomEditorAttribute
{
   public DateTimeEditorAttribute();

   public int EndHour { get; set; }
   public int IntervalMinutes { get; set; }
   public DateTime MaxValue { get; set; }
   public DateTime MinValue { get; set; }
   public bool SqlMinMax { get; set; }
   public int StartHour { get; set; }
}
```

* **MaxValue** and **MinValue** appears to be invalid parameters for attribute_.

* **IntervalMinutes** parameter sets the step among the proposed times. The default value is 5 minutes. For example, IntervalMinutes = 15
 
```cs
[DateTimeEditor(IntervalMinutes = 15)]
```
![Interval Minutes](http://imageshack.com/a/img922/7905/Eyi15x.png)

* **StartHour** and **EndHour** seting the time at the beginning and end of the list. The parameter are integer. 

```cs
[DateTimeEditor(StartHour = 12, EndHour = 15)]
```

* **SqlMinMax** {To-Do}


## TextAreaEditor
### Description
This editor is used to create a description style text box used in entering descriptions.

![Text area editor](http://imageshack.com/a/img924/3348/F7NsSO.png)

### Implementation
```cs
[BasedOnRow(typeof(Entities.OrderRow))]
public class OrderForm
{
   [TextAreaEditor(Cols = 1, Rows = 4)]
   public String ShipName { get; set; }
```

### Parameters
```cs
public class TextAreaEditorAttribute : CustomEditorAttribute
{
   public TextAreaEditorAttribute();

   public int Cols { get; set; }
   public int Rows { get; set; }
}
```

* **Rows** The parameter sets the height, in rows, of the text area control
* **Cols** {To-Do}

## HtmlContentEditor
### Description
This editor is used to create a WYSIWYG  in which content (text and graphics) onscreen during editing appears in a form closely corresponding to its appearance when printed or displayed as a finished product.

![HTML content editor](http://imageshack.com/a/img923/1879/Ego4c2.png)

### Implementation
```cs
[BasedOnRow(typeof(Entities.OrderRow))]
public class OrderForm
{
   [HtmlContentEditor(Cols = 1, Rows = 4)]
   public String ShipName { get; set; }
```

### Parameters
```cs
    public class HtmlContentEditorAttribute : CustomEditorAttribute
    {
        public HtmlContentEditorAttribute();

        public int Cols { get; set; }
        public int Rows { get; set; }
    }
```

* **Rows** The parameter sets the height, in rows, of the HTML editor control
* **Cols** {To-Do}
