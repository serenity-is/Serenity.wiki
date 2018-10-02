**Basic Building Blocks Series:**
Within the basic building blocks series over time I will add all the little things which someone who just starts with Serenity Framework would have to spend a lot of time figuring it out him/herself.

**What you get with this article:**

You will have a "clean" login panel without the nice - but for real business apps unproductive and in Terminal server environments with slow WAN links disturbing - backgrounds.

Like this:

![clean-loginpanel](https://user-images.githubusercontent.com/2699447/46357895-5c6d8000-c655-11e8-8c9b-9aa160ea0c31.png)

To remove the changing backgrounds, open AccountLogin.cshtml and remove the codeblock below (this is from SF 3.7.7.0 - in older versions, the codeblock looks similar - just search for "vegas"):

```js
$('body').vegas({
                delay: 30000,
                cover: true,
                overlay: "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAIAAAACAQMAAABIeJ9nAAAAA3NCSVQICAjb4U" +
                    "/gAAAABlBMVEX///8AAABVwtN+AAAAAnRSTlMA/1uRIrUAAAAJcEhZcwAAAsQAAALEAVuRnQsAAAAWdEVYdENyZWF0" +
                    "aW9uIFRpbWUAMDQvMTMvMTGrW0T6AAAAHHRFWHRTb2Z0d2FyZQBBZG9iZSBGaXJld29ya3MgQ1M1cbXjNgAAAAxJREFUCJljaGBgAAABhACBrONIPgAAAABJRU5ErkJggg==",
                slides: [
                    { src: @Html.Raw(ContentHashCache.ResolveWithHash("~/Content/site/slides/slide1.jpg").ToJson()), transition: 'fade' },
                    { src: @Html.Raw(ContentHashCache.ResolveWithHash("~/Content/site/slides/slide2.jpg").ToJson()), transition: 'zoomOut' },
                    { src: @Html.Raw(ContentHashCache.ResolveWithHash("~/Content/site/slides/slide3.jpg").ToJson()), transition: 'swirlLeft' }
                ]
            });
```

In order to delete the pictures out ouf your project, delete the following files: /Content/site/slides/slide*.jpg
