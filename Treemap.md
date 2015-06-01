Plot treemaps using the ninjaPixel.Treemap class. Example [here](http://bl.ocks.org/ninjaPixel/8eee33d561868441240d).

##Properties
The treemap is different to the common XY chart types. Properties unique (at time of writing) to it are:

<a name="nodeText" href="Treemap#nodeText">#</a> chart.<b>nodeText</b>(<i>func</i>)  
A function (or string) that represents text to be plotted in the treemap block.

<a name="itemFontSize" href="Treemap#itemFontSize">#</a> chart.<b>itemFontSize</b>(<i>func</i>)  
A function (or string) that represents the size of the text, in pixels. E.G.:
```javascript
chart.itemFontSize(function(d, i){
        var size = 1.6 * d.dx / d.name.length;
        return Math.ceil(size) + 'px';
})
```

<a name="itemTextOffsetLeft" href="Treemap#itemTextOffsetLeft">#</a> chart.<b>itemTextOffsetLeft</b>(<i>func</i>)  
A function (or number) to offset the the node text by, along the X axis.

<a name="itemTextOffsetTop" href="Treemap#itemTextOffsetTop">#</a> chart.<b>itemTextOffsetTop</b>(<i>func</i>)  
A function (or number) to offset the the node text by, along the Y axis.