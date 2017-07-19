
***
Below you'll find simple things that are worth knowing to make things easier. Small things, common question things that are always good to remember. 


***
## Change Starting Page

To change the Starting Page, go to the xyzPage.cs you want to be your initial page and update the 'Route' attribute to [Route("~/")] on the Action Result. 

```
[RoutePrefix("Dashboard"), Route("{action=index}")]
    public class xyzController : Controller
    {
        [Authorize, HttpGet, Route("~/")]
        public ActionResult Index()
        {
```

***
## Refresh Lookups on TypeScript

When you do edits on typescript, you may need to refresh the lookups on the client Side. Just use: Q.reloadLookup("<LoookupKey>")

_Retrieved from CustomerDialog.ts_
```
        onSaveSuccess(response) {
            super.onSaveSuccess(response);

            Q.reloadLookup('Northwind.Customer');
        }
```

***
## Add or Remove a Button

Need to add or remove a Button? Easy. 

### For Grid.ts:  
```
protected getButtons(): Serenity.ToolButton[] {

            var buttons = super.getButtons();

            //Remove a Button
            buttons.splice(Q.indexOf(buttons, x => x.cssClass == "<Class of Button to remove> Example: 'add-button'"), 1);

            //Add a Button
            buttons.push({
                title: "<title of Button>",
                hint: "<Hover hint of button>",
                cssClass: "<Css defined class of button> Example: 'add-note-button' ",
                icon: "<Icon to use with button> Example:  'fa-hand-lizard-o'",
                onClick: () => { /*Add Function Here */ }                                                 
            })

            return buttons;
        }
```
### For Dialog.ts
```
protected getToolbarButtons(): Serenity.ToolButton[] {
            let buttons = super.getToolbarButtons();

            //Remove Button
            buttons.splice(Q.indexOf(buttons, x => x.cssClass == "<Class of Button to remove> Example: 'save-and-close-button'"), 1);

            //Add a Button
            buttons.push({
                title: "<title of Button>",
                hint: "<Hover hint of button>",
                cssClass: "<Css defined class of button> Example: 'add-note-button' ",
                icon: "<Icon to use with button> Example:  'fa-hand-lizard-o'",
                onClick: () => { /*Add Function Here */ }
            })
            return buttons;
        }           
```
***

## The Magic of _Q_

_Q_ is a powerful little tool in the .ts side. Definitely worth looking into it's features. Learn it, Love It, Use it. 

Examples: 
* Q.isEmptyOrNull() - checks if the given item is empty and returns a boolean
* Q.first() - Returns the first item from a array list that matches the given filter. 
* Q.count() - counts number of items in array 
* Q.reloadLookup() - reloads the lookup script on the client side
* Q.getLookup() - Gets the Lookup for a given key. 
* Q.notifyWarning() [or Success/Info/Error] - Creates Toast notification alert. 
