**What you get:**

Not full sized:
![gridfullsize-notfull](https://user-images.githubusercontent.com/2699447/46216108-637f5000-c32e-11e8-8ac4-fabc4b9702aa.png)
-----

Full-sized:
![gridfullsize-full](https://user-images.githubusercontent.com/2699447/46216368-ef917780-c32e-11e8-80c3-c7e8436f8a51.png)

-----

Credits for the hard work to this Wiki article goes to zKarp and this Issue https://github.com/volkanceylan/Serenity/issues/3391.

Based on the version of zKarp, I have made a more Serenity Framework integrated version.

For this, do the following:

**(1) Create a new less file:** e.g. site.myProject.less and insert the following content:
```less
    #GridDiv.fullscreen {
        z-index: 9999;
        width: 100%;
        height:100vh;
        min-height: 100%;
        position: fixed;
        top: 0;
        left: 0;
    }
```

**(2) Import this new less file within site.less** like this:
```less
@import "site.myProject.less";
```
**(3) Create a new Helper Typescript file called GridHelpers.ts** under /Common/Helpers/ and insert the following:
```ts
namespace <yourProject>.GridHelper {
    export function EnableFullSizeGrid() {
        Q.initFullHeightGridPage($('#GridDiv'));
        $('#GridDiv .grid-title .title-text').append('<a href="#" id="panel-fullscreen" class="pull-right" role="button" title="Toggle fullscreen"><i class="glyphicon glyphicon-resize-full"></i></a>');
        $('#panel-fullscreen').click(function (e) {
            $('#GridDiv').toggleClass('fullscreen');
            Q.initFullHeightGridPage($('#GridDiv'));
        });
    }
}
```
**(4) In the Modules where you want this feature to be added within the grid, do the following two steps:**

**(4a) Within xyzGrid.ts, insert the following:**
```ts
    // *** Enable Full size grid resize ***
    <yourProject>.GridHelper.EnableFullSizeGrid();
```

**(4b) Within xyzIndex.cshtml, remove the following line:**
```js
    Q.initFullHeightGridPage($('#GridDiv'));
```

With that, you can enable this feature on any grid you want and you don't have to write the full javascript code every time.
