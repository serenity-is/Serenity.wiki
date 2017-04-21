Below is a working autocomplete lookup editor to be use in the row class. I had to use a hidden express field called "FieldList" to store the list of option decorators as json string.  The json string specify the field names corresponding to what I need to update within autocomplete selection.

I couldn't figure out how to do it without using the hidden field since the option decorator returns "undefined" within the constructor where the autocomplete is bound.  In addition, within "autocompleteselect", the option decorator values are unavailable to be used.  If you can figure out how I can use the option decorator bind the autocomplete is bound and not have to use the temp json string, it would be a lot better.


1. Added below to your shared folder, compiled and transfrom template
2. Need to create an express field called "FieldList" in your row class
3. In your row class add to our field for lookup:
      EmployeeLookupEditor(Pfieldlistname ="FieldList", Pempnum  = "fieldname1", Pfirstname = "fieldname2", Pfullname = 
      "fieldname3", Plastname = "fieldname4", Prank = "fieldname5",Pusername = "fieldname6")
4. Test
5. It would be better if I didn't need to save json strng to the "FieldList"

           namespace Your.NameSpace{
   
          //need to have an empty field to store list of field name for the autocomplete results
          @Serenity.Decorators.registerEditor()
          export class EmployeeLookupEditor extends Serenity.StringEditor {
        //these are set via the row when user use decorator
        @Serenity.Decorators.option()
        public plastname: string;
        @Serenity.Decorators.option()
        public pfirstname: string;
        @Serenity.Decorators.option()
        public pusername: string;
        @Serenity.Decorators.option()
        public pfullname: string;
        @Serenity.Decorators.option()
        public ptitle: string;
        @Serenity.Decorators.option()
        public pempnum: string;
        @Serenity.Decorators.option()
        public pfieldlistname: string;

        constructor(input: JQuery) {
            super(input);

            this.addValidationRule(this.uniqueName, e => {
                var value = Q.trimToNull(this.get_value());
                if (value == null) {
                    return null;
                }
                return EmployeeLookupEditor.validate(value);
            });

            input.bind('change', e => {
                if (!Serenity.WX.hasOriginalEvent(e)) {
                    return;
                }
                this.formatValue();
                

            });

            input.bind('blur', e => {
                if (this.element.hasClass('valid')) {
                    this.formatValue();
                }
            });
            //save json string to hidden expression field, list of field name to save info to
            //need to hard code name of one field list in order to save json string to and get json string from
            //in this case it is: "FieldList"
            input.bind('focus', e => {
                if (!Serenity.WX.hasOriginalEvent(e)) {
                    return;
                }
                //create the object from the option
                var fields = { ln: this.plastname, fn: this.pfirstname, un: this.pusername, en: this.pempnum, fullname: this.pfullname, title: this.ptitle};
                var fieldsstring = JSON.stringify(fields);
                //save json string in hidden field
                var fieldlist = this.pfieldlistname ? this.pfieldlistname : 'FieldList';
               $('[name=' + fieldlist + ']').val(fieldsstring);
      
            });

            this.bindAutoComplete(input);


          

        }
        protected bindAutoComplete(input): void {

            input.autocomplete({
                minLength: 4,
                autoFocus: true,
                source: function (request, response) {
                    $.ajax({
                        url: "../services/adlookup/autocompleteuserlookup",
                        type: "GET",
                        dataType: "json",
                        data: { term: request.term, fieldlist: "{" + this.plastname + "}" },
                        success: function (data) {
                            response($.map(data, function (item) {//data needs to be array of objects
                                return {
                                    label: item.LastName + ", " + item.FirstName + " (" + item.Title + ")", value: item
                                };
                            }))

                        }
                    })
                },
                focus: function (event, ui) {
                    //this.value = ui.item.label;

                    $(".ui-helper-hidden-accessible").hide();  //fix issue with the selected data showing up on webpage
                    event.preventDefault();
                    return false;
                },
                // messages: {
                //    noResults: '',
                //    results: function (resultsCount) { }
                //}
            })
                .on('autocompleteselect', function (e, ui) { //fill in data after it had been selected
                    var t = $(this),
                        //details = $('#EmpNumber'),
                        label = (e.type == 'autocompleteresponse' ? ui.content[0].label : ui.item.label),
                        value = (e.type == 'autocompleteresponse' ? ui.content[0].value : ui.item.value);


                    if (value.UserName.length > 0) {

                        //not to default field value otherwise it might overwrite the default fields without knowing
                        //get json string from "FieldList"
                        var fields = JSON.parse($('[name=FieldList]').val());
                        var lastName = fields.ln;
                        var firstName = fields.fn;
                        var userName = fields.un;
                        var fullName = fields.fullname;
                        var title= fields.title;
                        var empNum = fields.en;

                        $('[name=' + empNum + ']').val(value.EmpNum);
                        $('[name=' + lastName + ']').val(value.LastName);
                        $('[name=' + firstName + ']').val(value.FirstName);
                        $('[name=' + userName + ']').val(value.UserName);
                        $('[name=' + fullName + ']').val(value.LastName + ", " + value.FirstName);
                        $('[name=' + title+ ']').val(value.JobTitle);

                    }

                    return false;
                })//;
                .data("ui-autocomplete")._renderItem = function (ul, item) {
                    return $("<li>")
                        .append("<a>" + item.label + "<br>" + item.value.Descriptions + "</a>")
                        .appendTo(ul);
                };
        }
        protected formatValue(): void {
            this.element.val(this.getFormattedValue());
            
        }

        protected getFormattedValue(): string {
            var value = this.element.val();
            
            return EmployeeLookupEditor.formatemplookup(value);
        }

        get_value() {
            return this.getFormattedValue();
        }

        set_value(value: string) {
            this.element.val(value);
        }

        static validate(emplookup: string) {
            var valid = EmployeeLookupEditor.isValidemplookup(emplookup);
            if (valid) {
                return null;
            }
            return Q.text('Db.AllForms.EmployeeLookup.Validation');
        }

        static isValidemplookup(emplookup: string) {
            if (Q.isEmptyOrNull(emplookup)) {
                return false;
            }
            
            //not much to validate since it's a text field search
            return true;
        }

        static formatemplookup(emplookup) {
            if (!EmployeeLookupEditor.isValidemplookup(emplookup)) {
                return emplookup;
            }
           
            return emplookup;
        }
    }
    }