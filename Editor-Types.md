# Editor Types

A list of all editor types found in the Serenity Platform. If you know of any editor that is not listed here, feel free to update this page.

* [DateTimeEditor](https://github.com/volkanceylan/Serenity/wiki/Editor-Types#datetimeeditor)
* [TextAreaEditor](https://github.com/volkanceylan/Serenity/wiki/Editor-Types#textareaeditior)
* [HtmlContentEditor](https://github.com/volkanceylan/Serenity/wiki/Editor-Types#HtmlContentEditor)

## DateTimeEditor
### Description
This editor is used to create a calendar style to pick a date that is then entered into a text box. It also uses a clock to the right side used to pick the time of entry. 

![Clock to the right side](https://v24uaw.by3302.livefilestore.com/y3mC5hdJytAwkYYt1zRwb-0ZWltBfBB55SijSTH28GE4e5j3Efz8xvjdwZAj7N8-uEhNw2TrPngvhqoRBkrE30fz5NIMPbS3Y_Ymnm5DZ0mSVw3egdG9CCuLlH3Zksa2qy4SHueXQ_9IOVCCIjv9mhrmOnVF1M9EWp9X3TMRePHzn4?width=833&height=37&cropmode=none)

Clicking on clock image, the editor sets current time

![Set current time](https://v27j3w.by3302.livefilestore.com/y3m4pI4CAUeb0-hh-BRjfScl_3E8VRmIfbWOA0CKxBfIRV0_UyXk-_Pthorxm0vBRLSHT6SVdw5t7Ouy64ZB-WC2ajYfkP7TH6N1i6Lh1SFFUO7_nEJ5brNNtbfYLWQzIE0u9aITixQYlU9tY8MBY3lr2fhWyQwM2OMyzEJ1qoODn8?width=240&height=80&cropmode=none)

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
![Interval Minutes](https://v25kva.by3302.livefilestore.com/y3mwWC95o38vuoNocg6lxphMCRDXBNLmU-ZQUo4G2pVqR0ZCXYENwt-7kfd8VxihuKtJ_UYTInpSFXfzxHK5LJcorfVTujoDb0wKekuOzAZntfADbuUrb7dCmzR3XrrRvtd0ngaL--3ipiz14Hf-I0jvJ0GlGsih768KS30paic77k?width=171&height=151&cropmode=none)

* **StartHour** and **EndHour** seting the time at the beginning and end of the list. The parameter are integer. 

```cs
[DateTimeEditor(StartHour = 12, EndHour = 15)]
```

* **SqlMinMax** {To-Do}


## TextAreaEditor
### Description
This editor is used to create a description style text box used in entering descriptions.

![Text area editor](https://kmy4ga.by3302.livefilestore.com/y3m9V0D1F3nebMxbYAELwlhGD4Hz4vyElhsFnf30rsST4t-J4lrwkgldYehStcAahTuGRJZxugntRq5leLs_IfyLPcsXC2eabfxLNtACfIfkfMz6ziUx2LVXgWvDYEZCxPE3c7KtzSdiPVBJ4IjDWBPZEhjvNejUkWk477cp_XB8Mk?width=868&height=127&cropmode=none)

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

![HTML content editor](https://kmxt9q.by3302.livefilestore.com/y3mlsJrdgbbJ9h17X01qgRpv3TLCsJzpp0CbXiVU8MaGd8GSvpUY3vwApV6x3TDfG4XLqLB_GvchAzjue4pxUWJgfILRDjMsyODqyFhprAxXpNntZGirKyfE7cq9jRA2eUDZ2c3lE0W51iqq0SjSGJ1zjtnl0dKAbVhnrRsk3z_2-c?width=828&height=273&cropmode=none)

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
