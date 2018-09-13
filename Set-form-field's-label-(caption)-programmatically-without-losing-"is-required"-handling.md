Inspired by issue #941,

I thought to generalize and fully automate this issue.

Here the code snippet for this:

```TS
                var FieldToChangeLabel = this.form.TacMasterLayoutIsCheckedIn;
                var Label = FieldToChangeLabel.getGridField().find('.caption');
                var oldText = Label.prop('innerText');
                if (oldText[0] == '*')
                {
                    oldText = oldText.substr(1);    // *** remove the leading '*' ***
                }

                var newText = "Jojo";    // *** Your new label goes here ***
                var newContent = Label.prop('outerHTML').split(oldText).join(newText);
                Label.prop('outerHTML', newContent);
```

This gets the current text of the label, removes it, adds the new text - all without removing the required '*' handling.

Hope, this helps someone.

With kind regards,

John
