Credits: This is made into a Wiki article from this tutorial: https://github.com/volkanceylan/Serenity/issues/4632 (all by @minhhungit).

**What you get with this article:**

Grid resizes to half width and "dialog" for a new (add) or current (edit) row will be displayed side by side without its own modal dialog box.

**How does it look like:**
![right-slider-with-entity-dialog](https://user-images.githubusercontent.com/2699447/66063739-4d5d2e80-e544-11e9-8bde-a597b50695fd.gif)


![right-slider-part-2](https://user-images.githubusercontent.com/2699447/66063784-6239c200-e544-11e9-8c42-8a4610c13c4a.gif)

--------------

**How to implement this:**

**(1)** This solution uses the [slideReveal](https://github.com/nnattawat/slideReveal) library, so you must include it into your project - like this:

![slideReveal](https://user-images.githubusercontent.com/2699447/66064140-1d625b00-e545-11e9-9b95-e4767e02f422.png)

----

**(2)** Then add the following to **/Content/site/site.less**:
```css
.slider-container .s-Panel {
    box-shadow: none !important
}

.slider-dialog-force-show-target{
    display: block !important;
}
```

----

**(3)** under **/Modules/Common/Helpers/** create a new ts file called **MySliderReveal.ts** with the following content:

```ts
namespace [YOUR_NAME_SPACE].Common {

    export class MySliderRevealOptions {
        target: JQuery;
        initDialog: () => Serenity.EntityDialog<any, any>;
        onDataChangeCallback?: () => void;
        sliderWidth?: any;
        entityOrId?: any;

        grid?: Serenity.DataGrid<any, any>;
        showNextPreviousButtons?: boolean;
    }

    @Serenity.Decorators.registerClass()
    export class MySliderReveal extends Serenity.TemplatedWidget<MySliderRevealOptions> {

        private slider: JQuery;
        private overlayDiv: JQuery = $(`<div class="custom-slide-reveal-overlay" style="position: fixed; top: 0px; left: 0px; height: 100%; width: 100%; background-color: rgba(0, 0, 0, 0.5); display: block !important;"></div>`);
        private dlg: Serenity.EntityDialog<any, any>;
        
        constructor(container: JQuery, opt?: MySliderRevealOptions) {
            super(container, opt);

            let target = this.getTargetElement();            
            target.addClass("slider-dialog-force-show-target");

            if (!$(".s-DataGrid").hasClass("panel-hidden")) {
                $(".s-DataGrid").addClass("slider-dialog-force-show-target");
            }

            this.dlg = this.options.initDialog();

            container.appendTo(target);

            if (this.options.showNextPreviousButtons) {
                this.byId("btnPre").show();
                this.byId("btnNext").show();
            }

            if ($(".custom-slide-reveal-overlay").length > 0) {
                this.overlayDiv.css("opacity", 0.2);
            }

            this.overlayDiv.insertBefore(this.element);

            this.overlayDiv.click(e => {
                this.dlg.dialogClose();
                (this.slider as any).slideReveal('hide');
            });

            //let targetCurStyle = target.attr("style");            

            //if (Q.trimToNull(targetCurStyle) == null) {
            //    target.attr('style', 'display: block !important');
            //}
            //else {
            //    target.attr('style', targetCurStyle + 'display: block !important');
            //}

            let targetCurIndex = 0;
            try {
                targetCurIndex = Q.parseInteger(target.css("z-index"));
            } catch{ }

            targetCurIndex = targetCurIndex.toString() == "NaN" ? 0 : targetCurIndex;
            targetCurIndex = targetCurIndex <= 0 ? 1101 : targetCurIndex;

            //console.log(targetCurIndex);
            this.overlayDiv.css("z-index", targetCurIndex);
            this.element.css("z-index", targetCurIndex);
            

            this.element.css("position", "relative");

            this.dlg.element.addClass("flex-layout");

            let nbrExistedSlider = $(".slider-container").length;

            //let topHeight = $('header.main-header').height();
            this.slider = (this.byId("sliderContainer") as any).slideReveal({
                push: false,
                position: 'right',
                zIndex: 1100,
                overlay: false,
                autoEscape: true,
                //top: topHeight,
                width: Q.coalesce(this.options.sliderWidth, `calc(50% - ${nbrExistedSlider * 40}px`),
                trigger: this.byId("sliderCloseButton"),
                show: (slider, trigger) => {

                },
                shown: (slider, trigger) => {
                    $(slider).css("right", "-10px");
                },
                hide: (slider, trigger) => {
                    
                },
                hidden: (slider, trigger) => {
                    this.byId("sliderContainer").remove();

                    let target = this.getTargetElement();
                    $(".slider-dialog-force-show-target").removeClass("hidden").removeClass("panel-hidden");

                    //$(".panel-hidden").not(".s-DataGrid").removeClass("hidden").removeClass("panel-hidden");

                    target.removeClass("slider-dialog-force-show-target");

                    try {
                        this.overlayDiv.remove();
                    } catch {

                    }

                    try {
                        //this.dlg.dialogClose();
                        //Serenity.TemplatedDialog.closePanel(this.dlg.element);
                    } catch {

                    }
                }
            });

            this.dlg.element.bind('panelclose', () => {
                //console.log("closing");
                (this.slider as any).slideReveal('hide');
            });

            this.dlg.element.on("ondatachange", (x, data) => {
                //console.log(data);
                this.options.onDataChangeCallback && this.options.onDataChangeCallback();
            });

            //this.options.dlg.element.one('dialogclose panelclose', () => {

            //    let nbrRetry = 0;
            //    var self = this;

            //    (function reActiveGrid() {
            //        if (nbrRetry >= 10) {
            //            return;
            //        }

            //        //console.log(nbrRetry);

            //        setTimeout(function () {
            //            nbrRetry++;

            //            let grid = $(".s-DataGrid");

            //            if (grid !== null && typeof grid !== 'undefined' && (grid as any).length !== 0) {

            //                grid.removeClass('hidden')
            //                    .removeClass('panel-hidden')
            //                    .addClass('s-Panel')
            //                    .trigger('panelopen');
            //            }
            //            else {
            //                reActiveGrid();
            //            }
            //        }, 100);
            //    })();
            //});

            this.byId("btnPre").click(e => {
                let self = this;

                (function back(loadedNewPage?: boolean) {
                    let listIds = self.options.grid.view.getItems().map(x => x[(self.options.grid as any).getIdProperty()]);

                    if (self.options.grid !== null && typeof self.options.grid !== 'undefined') {
                        if (loadedNewPage) {
                            let preId = listIds[listIds.length - 1];
                            self.options.entityOrId = preId;
                            self.loadByIdAndOpenSlider(preId);
                            (self.slider as any).slideReveal('show');
                        }
                        else {
                            let currentEntityId = (self.dlg as any).entityId;
                            if (currentEntityId !== null && typeof currentEntityId !== 'undefined') {
  
                                let currentIdIndex = listIds.indexOf(currentEntityId);
                                if (currentIdIndex <= 0) {
                                    self.backToPreviousPage(() => back(true), listIds[0]);
                                }
                                else {
                                    let preId = listIds[currentIdIndex - 1];
                                    self.options.entityOrId = preId;
                                    self.loadByIdAndOpenSlider(preId);
                                    (self.slider as any).slideReveal('show');
                                }
                            }
                        } 
                    }                                       
                })();
            });

            this.byId("btnNext").click(e => {
                let self = this;
                (function next(loadedNewPage?: boolean) : void{
                    let listIds = self.options.grid.view.getItems().map(x => x[(self.options.grid as any).getIdProperty()]);

                    if (self.options.grid !== null && typeof self.options.grid !== 'undefined') {
                        if (loadedNewPage) {
                            let nextId = listIds[0];
                            self.options.entityOrId = nextId;
                            self.loadByIdAndOpenSlider(nextId);
                            (self.slider as any).slideReveal('show');
                        }
                        else {
                            let currentEntityId = (self.dlg as any).entityId;
                            if (currentEntityId !== null && typeof currentEntityId !== 'undefined') {
                                let listIds = self.options.grid.view.getItems().map(x => x[(self.options.grid as any).getIdProperty()]);

                                let currentIdIndex = listIds.indexOf(currentEntityId);
                                if (currentIdIndex >= listIds.length - 1) {
                                    self.goToNextPage(() => next(true), listIds[0]);
                                }
                                else {
                                    let nextId = listIds[currentIdIndex + 1];
                                    self.options.entityOrId = nextId;
                                    self.loadByIdAndOpenSlider(nextId);
                                    (self.slider as any).slideReveal('show');
                                }
                            }
                        }
                    }
                })();
            });
        }

        private backToPreviousPage(callback?: () => void, firstIdOfOldPage?: any) {
            let currentPage = parseInt($(".slick-pg-current").val());
            let prePage = currentPage - 1;

            let isFirstPage = false;
            if (prePage < 1) {
                prePage = 1;
                isFirstPage = true;
            }

            this.options.grid.view.seekToPage = prePage;
            this.options.grid.refresh();

            if (!isFirstPage) {
                let self = this;
                (function execCallback() {
                    setTimeout(function () {
                        if (self.options.grid.view.getItems()[0] !== firstIdOfOldPage) {
                            callback && callback();
                        }
                        else {
                            execCallback();
                        }
                    }, 500);
                })(); 
            }                      
        }

        private goToNextPage(callback?: () => void, firstIdOfOldPage?: any) {
            let currentTotalPage = parseInt($(".slick-pg-total").text());
            let currentPage = parseInt($(".slick-pg-current").val());
            let nextPage = currentPage + 1;

            let isLastPage = false;
            if (nextPage > currentTotalPage) {
                nextPage = currentTotalPage;
                isLastPage = true;
            }

            this.options.grid.view.seekToPage = nextPage;
            this.options.grid.refresh();

            if (!isLastPage) {
                let self = this;
                (function execCallback() {
                    setTimeout(function () {
                        if (self.options.grid.view.getItems()[0] !== firstIdOfOldPage) {
                            callback && callback();
                        }
                        else {
                            execCallback();
                        }
                    }, 500);
                })();
            }
        }

        private getTargetElement(): JQuery {
            if (this.options.target.hasClass("s-Panel")) {
                return this.options.target;
            }

            if (this.options.target.hasClass("ui-dialog-content")) {
                return this.options.target.parent();
            }

            if (this.options.target.hasClass("s-DataGrid")) {
                return this.options.target;
            }

            return this.options.target;
        }

        public handleEditItem() {
            if (this.options.entityOrId !== null && typeof this.options.entityOrId == "string") {
                this.loadByIdAndOpenSlider(this.options.entityOrId);
                Q.Router.dialog(this.element, this.dlg.element, () => 'edit/' + this.options.entityOrId.toString());
            }
            else {
                Q.Router.dialog(this.element, this.dlg.element, () => "new");
                this.loadNewAndOpenSlider();
            }
        }

        public loadByIdAndOpenSlider(id: any) {

            this.dlg.loadById(id,
                response => window.setTimeout(() => {

                    this.dlg.dialogOpen(true);
                    this.slider.parent().removeClass("hidden").removeClass("panel-hidden");
                    this.dlg.element.find(".panel-titlebar").remove();

                    this.dlg.element.appendTo(this.byId("panelContainer"));

                }, 0),
                () => {
                    try {
                        (this.slider as any).slideReveal('close');
                    } catch{

                    }

                    if (!this.element.is(':visible')) {
                        this.element.remove();
                    }
                });

            this.injectDialogIntoPanel(id);
        }

        public loadNewAndOpenSlider() {

            this.byId("btnPre").hide();
            this.byId("btnNext").hide();

            this.dlg.loadNewAndOpenDialog(true);
            this.slider.parent().removeClass("hidden").removeClass("panel-hidden");
            this.dlg.element.find(".panel-titlebar").remove();
            this.dlg.element.find(".apply-changes-button").hide();

            this.dlg.element.appendTo(this.byId("panelContainer"));

            this.injectDialogIntoPanel();
        }

        private injectDialogIntoPanel(id?: any) {
            var nbrRetry = 0;

            var self = this;
            (function appendDialogIntoPanel() {
                setTimeout(function () {
                    nbrRetry++;

                    //console.log(nbrRetry);

                    if (nbrRetry >= 100) {
                        return;
                    }

                    if (self.slider.find(".s-TemplatedDialog").length === 1) {

                        (self.slider as any).slideReveal('show');

                        //self.options.grid.element.removeClass('hidden').removeClass('panel-hidden');
                    }
                    else {
                        appendDialogIntoPanel();
                    }

                }, 100);
            })();

        }

        getTemplate() {
            return `<div id="~_sliderContainer" class="slider-container" style="background-color:#fff; position:relative; border-left: solid 1px #c9c9c9">
                        <div id="~_sliderCloseButton" style="width:25px; height: 25px; position: absolute; top: 10px; right: 13px;color: red; cursor: pointer">
                        <i class="fa fa-lg fa-times" aria-hidden="true"></i>
                        </div>
                        <div id="~_toolbar"><button id="~_btnPre" style="display: none">Previous</button><button id="~_btnNext" style="display: none">Next</button></div>
                        <div id="~_panelContainer">

                        </div>
                    </div>`;
        }
    }
}
```
**Hint:** Minhhungit sais that his code still has some little issues at this moment...

----

**(4)** For the **Add** functionality in grid, add your own button within xyzGrid.ts - like this:

```ts
getToolbarButtons() {
    let buttons = super.getToolbarButtons();

    buttons.push({
        title: "test",
        onClick: () => {
            let sliderContainer: JQuery = $("<div />");
            let slider = new Common.MySliderReveal(sliderContainer, {
                target: this.element,
                entityOrId: {},
                initDialog: () => {
                    return new ProductDialog();
                }
            });

            slider.loadByIdAndOpenSlider(1);
        }
    });

    return buttons;
}
```

----

**(5)** for overriding the editlink (edit) action, add this to oyur xyzGrid.ts:

At 1st line of xyzGrid.ts, add this:

```ts
/// <reference path="../../common/helpers/myslilerreveal.ts" />
```

and then - after the constructor - add this:
```ts
private slider: Common.MySlilerReveal;

        protected editItem(entityOrId) {
            this.slider = new Common.MySlilerReveal($("<div />"), {
                target: this.element,
                initDialog: () => new ProductDialog(),
                onDataChangeCallback: () => {
                    this.refresh();
                },
                entityOrId: entityOrId,
                grid: this,
                showNextPreviousButtons: true
            });

            this.slider.handleEditItem();
        }
```

----

**Disclaimer:** I didn't try it myself. So if you find some issues and are able to fix them, please update this wiki entry.

With kind regards,

John
