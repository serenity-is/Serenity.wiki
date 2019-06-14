## Demo

![](https://i.imgur.com/9wDedzIl.png)

## Code

- On **Repository.cs**:
```csharp
private class MyListHandler : CustomListRequestHandle<MyRow> { }

public class CustomListRequestHandle<TRow>: ListRequestHandler<TRow> where TRow : Row, new()
{
    protected override void ApplyFilters(SqlQuery query)
    {
        base.ApplyFilters(query);

        query.ApplySkipTakeAndCount(this.Request.Skip, this.Request.Take, this.Request.ExcludeTotalCount || DistinctFields != null);

        // Setting CountRecords to false stops the count(*) query from running
        query.CountRecords = false;
    }
}
```

- On **grid.ts**:
```javascript
private _customPagerCurrentPage: number = 1;
private _customPager: JQuery = $("<button class='custompager-pre'>Previous</button><span style='padding: 0 2px;'></span><button class='custompager-next'>Next</button><span style='padding: 0 2px;'></span><b>Page</b> <span class='custompager-curpage'>1</span>");
private _originalPager = $(".s-SlickPager");

constructor(container: JQuery) {
    super(container);

    this._originalPager.find(".slick-pg-grp").hide();
    this._originalPager.find(".slick-pg-sep").hide();
    this._originalPager.find(".slick-pg-grp:first").show();

    //console.log(this._originalPager.find(".slick-pg-grp > .slick-pg-control").parent());
    //this._originalPager.find(".slick-pg-grp > .slick-pg-control").parent().show();

    this._originalPager.find(".slick-pg-in").append(this._customPager);

    this._originalPager.find(".custompager-pre").click(e => {
        if (this._customPagerCurrentPage > 1) {
            this._customPagerCurrentPage--;
            this.view.seekToPage = this._customPagerCurrentPage;
            this.refresh();
            this._originalPager.find(".custompager-curpage").text(this._customPagerCurrentPage);
        } 
        return;
    });

    this._originalPager.find(".custompager-next").click(e => {
        this._customPagerCurrentPage++;
        this.view.seekToPage = this._customPagerCurrentPage;
        this.refresh(); 
        this._originalPager.find(".custompager-curpage").text(this._customPagerCurrentPage);
        return;
    });            
}

getViewOptions() {
    var opt = super.getViewOptions();
    opt.rowsPerPage = 20; // not need
    return opt;
}

protected onViewProcessData(response: Serenity.ListResponse<ActionLogRow>): Serenity.ListResponse<ActionLogRow> {
    var lr = super.onViewProcessData(response);
    if (lr.Entities.length == 0 || lr.Entities.length < response.Take) {
        this._originalPager.find(".custompager-next").prop("disabled", true);
        this._originalPager.find(".custompager-next").css("opacity", 0.5);
    }
    else {
        this._originalPager.find(".custompager-next").prop("disabled", false);
        this._originalPager.find(".custompager-next").css("opacity", 1);
    }
    return lr;
}
```

## Note:

This is just a simple demo, you should create a grid mixin to re-use it.

Credits: @minhhungit