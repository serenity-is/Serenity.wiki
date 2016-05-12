**This is a (very) quick guide on how to activate the "column picker" functionality on the SlickGrid jQuery component.**

**Note that the following guide it's aimed only to the TypeScript versions of Serenity.**

Here we go:

1) add slick.columnpicker.d.ts file in Scripts\typings\slickgrid folder (you have to create the last level).

Such file will be something like this:

    declare namespace Slick.Controls {
        class ColumnPicker {
            constructor(columns: Slick.Column[], grid: Slick.Grid, options?: Slick.Controls.ColumnPickerOptions);
        }
    
        interface ColumnPickerOptions {
            fadeSpeed?: number;
        }
    }

2) in your xyzGrid.ts override the createSlickGrid() method in the following way:

    protected createSlickGrid(): Slick.Grid {
        let grid = super.createSlickGrid();
        let columnPicker = new Slick.Controls.ColumnPicker(grid.getColumns(), grid);
        return grid;
    }

3) add the following instruction in your _LayoutHead.cshtml (just before your MyProject.Web.js line):

    @Html.Script("~/Scripts/SlickGrid/Controls/slick.columnpicker.js")


And here it is the final result:

![image](https://cloud.githubusercontent.com/assets/17425690/15229440/5e89741c-1891-11e6-8be3-8e442d091d2b.png)


That's all folks!


