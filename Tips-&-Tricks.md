### Disable a Select2 control programmatically (from xyzDialog)

    EditorUtils.SetReadOnly(form.MyField, true)

***

### Show/hide programmatically a message below a field in a dialog

    private jQueryObject customDiv = J("<div style='text-align:center;color:red'>MY_CUSTOM_TEXT</div>");
    // show
    customDiv.AppendTo(form.MyField.Element.Closest(".field"));
    // hide
    customDiv.Remove();
