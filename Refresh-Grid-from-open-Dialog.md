This is quite simple but was not easy to find neither within the demo project nor within the forum:

(this is from within a typescript serenity project).

Wherever - within your continually open dialog (not just at the closing of the dialog) - you want to refresh the grid which is under it, use the following command:

```cs
Serenity.SubDialogHelper.triggerDataChange(this);
```

