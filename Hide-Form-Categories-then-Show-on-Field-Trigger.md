This is a small add on I was asked for once to make it so that sections of the form will hide until the user fills in the prior fields. It's quite simple actually. 

Add this to the xyzDialog.cs


***


constructor() {
            super();

            this.categoryToggler(this.form.myField, 'myCategoryTitle');
        }

        protected onDialogOpen() {             
            super.onDialogOpen();

            $(".ui-dialog-titlebar-maximize").click();
            this.hideCategory('Equipment');
            this.hideCategory('Log-Linked');            
        }

        protected categoryToggler(triggerField: Serenity.LookupEditor, categoryTitle: string) {

            triggerField.changeSelect2(e => {
                var mytrigger= triggerField.value;
                var myTag = categoryTitle;
                var ele = this.element.find(".category-title:contains('" + myTag + "')").parent();

                if (Q.isEmptyOrNull(mytrigger)) {
                    ele.toggle(false);
                    return;
                }

                else {
                    ele.toggle(true);
                }                
            });           
        };

        protected hideCategory(categoryTitle: string) {
            var myTag = categoryTitle; 

            this.element.find(".category-title:contains('" + myTag + "')").parent().toggle(false);
        };


***

All you need to do then is replace the **myField** with the field you wish to use as a trigger. And add the title of the category section for **myCategoryTitle**. 


***

_**Explanation**_: 

categoryToggler: 

**myField** will be checked whether it's null or empty. If it is null or empty, it will default to hiding the category and anything within it. If it is not null, it'll trigger the selected category to be shown. 

**myCategoryTitle** is checked against all the category-title tags to see which one we want, then it takes the parent so that it can use the full div for the category as the container to hide/show.

hideCategory:
Only reason for hideCategory is to more easily and cleanly hide the category on dialog open. 

**myCategoryTitle** is taken and then used to hide the chosen category. 
