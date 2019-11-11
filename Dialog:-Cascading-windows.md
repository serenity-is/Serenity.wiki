**Basic Building Blocks Series:**
Within the basic building blocks series over time I will add all the little things which someone who just starts with Serenity Framework would have to spend a lot of time figuring it out him/herself.

**What you get with this article:**
Dialogs will nicely cascade when child dialog is same size than parent.

**Without:**

![without](https://cloud.githubusercontent.com/assets/16621563/12970727/a9ec7a70-d0bc-11e5-8970-44a7ec0124ab.png)

**With:**

![with](https://cloud.githubusercontent.com/assets/16621563/12970810/abd1838e-d0bd-11e5-8804-d0b3bb97cdd5.png)

**Solution:**
In your child xyzDialog.ts, add the following:
```ts
        protected onDialogOpen() {
            super.onDialogOpen();

            var prior = $(".ui-dialog").eq(-2);
            if (prior.length > 0) {
                Serenity.SubDialogHelper.cascade(this, prior);
            }
        }
```

Freely reused from [this](https://github.com/volkanceylan/Serenity/issues/239) issue and transposed from Saltarelle to Typescript. Thanks, @Volkan for the initial solution for Saltarelle and to @dfaruque for the pictures.

Regards,

John