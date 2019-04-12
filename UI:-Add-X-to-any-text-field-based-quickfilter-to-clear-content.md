**Basic Building Blocks Series:**
Within the basic building blocks series over time I will add all the little things which someone who just starts with Serenity Framework would have to spend a lot of time figuring it out him/herself.

**What you get with this article:**

One thing in Serenity Framework which I always missed (as a mouse-pushing admin guy :-)) was the ability to clear quickfilter text boxes with a mouseclick - instead of clicking into the text field, marking all text and then press the delete button. This is especially nice if you just click around in the quickfilters to see different results quickly.

With this BBB, you can add the X functionality to any quick filter (and with a bit of additional work on your own you also can add this to any other input text field).

![X](https://user-images.githubusercontent.com/2699447/56035846-98338180-5d2b-11e9-860e-15e105816f10.png)

--------------

**(1)** under /Scripts/, create a new file called: additionalFunctions.js

with the following content:

```js
/**
 * Clearable text inputs
 */
function tog(v) { return v ? 'addClass' : 'removeClass'; }
$(document).on('input', '.clearable', function () {
    $(this)[tog(this.value)]('x');
}).on('mousemove', '.x', function (e) {
    $(this)[tog(this.offsetWidth - 18 < e.clientX - this.getBoundingClientRect().left)]('onX');
}).on('touchstart click', '.onX', function (ev) {
    ev.preventDefault();
    $(this).removeClass('x onX').val('').change();
});

```
----------------
**(2)** add the following line in your /Views/Shared/_LayoutHead.cshtml (above the other @Html.Script(...) lines):

```html
@Html.Script("~/Scripts/additionalFunctions.js")
```

---------------

**(3)** at the bottom of /Content/Serenity/Serenity.css, add the following content:
```css
/* Clearable text inputs */
.clearable {
    background: #fff url(../serenity/images/cross-script.png) no-repeat right -16px center;
    border: 1px solid #999;
    padding: 3px 18px 3px 4px; /* Use the same right padding (18) in jQ! */
    border-radius: 3px;
    transition: background 0.4s;
}

    .clearable.x {
        background-position: right 5px center;
    }
    /* (jQ) Show icon */
    .clearable.onX {
        cursor: pointer;
    }
    /* (jQ) hover cursor style */
    .clearable::-ms-clear {
        display: none;
        width: 0;
        height: 0;
    }
/* Remove IE default X */
```
----------
**(4)** add the following in your xyzGrid.ts:

```ts
            protected getQuickFilters(): Serenity.QuickFilter<Serenity.Widget<any>, any>[] {
            // *** get quick filter list from base class ***
            let filters = super.getQuickFilters();

            // *** get a reference to field names ***
            let fld = ResetClientPrintQueuesRow.Fields;

            // Do the following for each of the quickfilters you want to add the X functionality
            Q.first(filters, x => x.field == fld.PrinterConfigFeedbackTimestamp).init = w => {

                // *** Change "(w as Serenity.DateTimeEditor)" to the desired Editor if the field is not a DateTimeEditor ***
                $((w as Serenity.DateTimeEditor).element).addClass('clearable');
                $((w as Serenity.DateTimeEditor).element).attr('style', 'width: 100px');
                $((w as Serenity.DateTimeEditor).element).trigger("input");
                $((w as Serenity.DateTimeEditor).element).change(function () { $((w as Serenity.DateTimeEditor).element).trigger("input"); });

            }

            return filters;
        }
```

If you instead want to add the X to all datetime quickfilter text fields, remove the above getQuickfilters code and add this to your xytGrid.ts:
```ts
protected markupReady() {
            super.markupReady();

            var qf = $(".quick-filters-bar").find(".s-DateTimeEditor.dateQ");

            qf.addClass('clearable');
            qf.attr('style', 'width: 100px');
            qf.trigger("input");
            qf.change(function () { qf.trigger("input"); });

            var bla = 2;

        }
```

------------------
**Credits:**
The idea and most code freely borrowed from [this](https://stackoverflow.com/questions/6258521/clear-icon-inside-input-text) Stackoverflow article.

Hope this is useful for somebody too.

John



