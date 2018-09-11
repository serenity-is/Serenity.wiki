#### Demo
![](https://user-images.githubusercontent.com/2279508/45388368-f63ba180-b642-11e8-81d2-092f8a4a234d.png)

#### Code
```javascript
namespace M {
    @Serenity.Decorators.registerClass('Custom.GridRadioSelectionMixin')
    export class GridRadioSelectionMixin {

        private idField: string;
        private include: Q.Dictionary<boolean>;
        private grid: Serenity.IDataGrid;

        constructor(grid: Serenity.IDataGrid) {

            this.include = {};
            this.grid = grid;
            this.idField = (grid.getView() as any).idField;

            grid.getGrid().onClick.subscribe((e, p) => {
                if ($(e.target).hasClass('rad-select-item')) {
                    e.preventDefault();
                    var item = grid.getView().getItem(p.row);
                    var id = item[this.idField].toString();

                    if (this.include[id] == true) {
                        (ss as any).clearKeys(this.include);
                    }
                    else {
                        (ss as any).clearKeys(this.include);
                        this.include[id] = true;
                    }                    
                   
                    for (var i = 0; i < (grid.getView() as any).getLength(); i++) {
                        grid.getGrid().updateRow(i);
                    }
                }
            });
        }

        clear(): void {
            (ss as any).clearKeys(this.include);
        }

        resetCheckedAndRefresh(): void {
            this.include = {};
            this.grid.getView().populate();
        }

        getSelectedKeys(): string[] {
            return Object.keys(this.include);
        }

        getSelectedAsInt32(): number[] {
            return Object.keys(this.include).map(function (x) {
                return parseInt(x, 10);
            });
        }

        getSelectedAsInt64(): number[] {
            return Object.keys(this.include).map(function (x) {
                return parseInt(x, 10);
            });
        }

        setSelectedKeys(keys: string[]): void {
            this.clear();
            for (var k of keys) {
                this.include[k] = true;
            }
        }

        static createSelectColumn(getMixin: () => M.GridRadioSelectionMixin): Slick.Column {
            return {
                name: '',
                toolTip: ' ',
                field: '__select__',
                width: 26,
                minWidth: 26,
                headerCssClass: '',
                sortable: false,
                formatter: function (row, cell, value, column, item) {
                    var mixin = getMixin();
                    if (!mixin) {
                        return '';
                    }

                    var isChecked = mixin.include[item[mixin.idField]];
                    return '<input type="radio" name="radio-selection-group" class="rad-select-item no-float" style="cursor: pointer;width: 13px; height:13px;" ' + (isChecked ? ' checked' : '') + ' /> ';
                }
            };
        }
    }
}
```
#### How to use:
```javascript
/// <reference path="../../common/gridmixins/gridradioselectionmixin.ts" />

private radRowSelection: M.GridRadioSelectionMixin;

constructor(container: JQuery) {
	super(container);
}

protected createToolbarExtensions() {
	super.createToolbarExtensions();
	this.radRowSelection = new M.GridRadioSelectionMixin(this);
}

protected getButtons() {
	return [{
		title: 'Test',
		cssClass: 'send-button',
		onClick: () => {
			if (!this.onViewSubmit()) {
				return;
			}
                       Q.alert(JSON.stringify(this.radRowSelection.getSelectedKeys()));
		}
	}, {
		title: 'Reset',
		cssClass: 'send-button',
		onClick: () => {
			if (!this.onViewSubmit()) {
				return;
			}
                        this.radRowSelection.resetCheckedAndRefresh();
		}
      }];
}

protected getColumns() {
	var columns = super.getColumns();
	columns.splice(0, 0, M.GridRadioSelectionMixin.createSelectColumn(() => this.radRowSelection));
	return columns;
}
```


***

More detail: https://github.com/volkanceylan/Serenity/issues/3882#issuecomment-420430117