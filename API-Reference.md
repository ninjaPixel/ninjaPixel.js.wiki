## Properties
Any chart that extends ```_Chart``` will be able to call the following functions. Note that passing arguments to the function will set the relevant property and return the chart object, enabling multiple functions to be chained together. If a function is called and no parameters are supplied, then the relevant property is returned.


<a name="axesOrigin" href="Properties#axesOrigin">#</a> chart.<b>axesOrigin</b>(<i>object</i>)

Set the origin of the x and y axes by passing in an object with a numerical value for ```x``` and ```y```. The origin is set when the internal functions ```_plotXAxis``` and ```_plotYAxis``` are called (these methods can be called as part of the implementation of a new chart, not by the end user). 

```javascript
chart.axesOrigin({x:0, y:0})
```


<a name="itemFill" href="Properties#itemFill">#</a> chart.<b>itemFill</b>(<i>string | function</i>)

```javascript
chart.itemFill('blue')
```
```javascript
chart.itemFill(function(d){return d.color;})
```
When assigning an item's fill, by setting it to the ```this._itemFill``` property, use the ```this._functor``` functor function as the variable could be either a variable or function:

```javascript
                chart.style({
                        opacity:    (d, i) => {return this._functor(itemOpacity, d, i);}, // Re-sets the opacity of the circle
                        stroke:     (d, i) => {return this._functor(itemStroke, d, i);},
                        fill:       (d, i) => {return this._functor(this._itemFill, d, i);}
                    })
```

    itemStroke(_x): any {
        if (!arguments.length) return this._itemStroke;
        this._itemStroke = _x;
        return this;
    }
    itemOpacity(_x): any {
        if (!arguments.length) return this._itemOpacity;
        this._itemOpacity = _x;
        return this;
    }
    mouseOverItemOpacity(_x): any {
        if (!arguments.length) return this._mouseOverItemOpacity;
        this._mouseOverItemOpacity = _x;
        return this;
    }
    mouseOverItemStroke(_x): any {
        if (!arguments.length) return this._mouseOverItemStroke;
        this._mouseOverItemStroke = _x;
        return this;
    }
    transitionDelay(_x): any {
        if (!arguments.length) return this._transitionDelay;
        this._transitionDelay = _x;
        return this;
    }
    y1Max(_x): any {
        if (!arguments.length) return this._y1Max;
        this._y1Max = _x;
        return this;
    }
    y2Max(_x): any {
        if (!arguments.length) return this._y2Max;
        this._y2Max = _x;
        return this;
    }
    y1Min(_x): any {
        if (!arguments.length) return this._y1Min;
        this._y1Min = _x;
        return this;
    }
    y2Min(_x): any {
        if (!arguments.length) return this._y2Min;
        this._y2Min = _x;
        return this;
    }
    xMax(_x): any {
        if (!arguments.length) return this._xMax;
        this._xMax = _x;
        return this;
    }
    xMin(_x): any {
        if (!arguments.length) return this._xMin;
        this._xMin = _x;
        return this;
    }
    plotBackground(_x): any {
        if (!arguments.length) return this._plotBackground;
        this._plotBackground = _x;
        return this;
    }
    onMouseover(_x): any {
        if (!arguments.length) return this._onMouseover;
        this._onMouseover = _x;
        return this;
    }
    onMouseout(_x): any {
        if (!arguments.length) return this._onMouseout;
        this._onMouseout = _x;
        return this;
    }
    onClick(_x): any {
        if (!arguments.length) return this._onClick;
        this._onClick = _x;
        return this;
    }
    toolTip(_x): any {
        if (!arguments.length) return this._toolTip;
        this._toolTip = _x;
        return this;
    }
    showToolTip(_x): any {
        if (!arguments.length) return this._showToolTip;
        this._showToolTip = _x;
        return this;
    }
    plotVerticalGridTopping(_x): any {
        if (!arguments.length) return this._plotVerticalGridTopping;
        this._plotVerticalGridTopping = _x;
        return this;
    }
    plotVerticalGrid(_x): any {
        if (!arguments.length) return this._plotVerticalGrid;
        this._plotVerticalGrid = _x;
        return this;
    }
    plotHorizontalGridTopping(_x): any {
        if (!arguments.length) return this._plotHorizontalGridTopping;
        this._plotHorizontalGridTopping = _x;
        return this;
    }
    plotHorizontalGrid(_x): any {
        if (!arguments.length) return this._plotHorizontalGrid;
        this._plotHorizontalGrid = _x;
        return this;
    }
    transitionEase(_x): any {
        if (!arguments.length) return this._transitionEase;
        this._transitionEase = _x;
        return this;
    }
    transitionDuration(_x): any {
        if (!arguments.length) return this._transitionDuration;
        this._transitionDuration = _x;
        return this;
    }
    yAxis1Title(_x): any {
        if (!arguments.length) return this._yAxis1Title;
        this._yAxis1Title = _x;
        return this;
    }
    yAxis2Title(_x): any {
        if (!arguments.length) return this._yAxis2Title;
        this._yAxis2Title = _x;
        return this;
    }
    xAxisTitle(_x): any {
        if (!arguments.length) return this._xAxisTitle;
        this._xAxisTitle = _x;
        return this;
    }
    width(_x): any {
        if (!arguments.length) return this._width;
        this._width = _x;
        return this;
    }
    height(_x): any {
        if (!arguments.length) return this._height;
        this._height = _x;
        return this;
    }
    margin(_x): any {
        if (!arguments.length) return this._margin;
        this._margin = _x;
        return this;
    }
    title(_x): any {
        if (!arguments.length) return this._title;
        this._title = _x;
        return this;
    }
    xAxisTextTransform(_x): any{
       if (!arguments.length) return this._xAxisTextTransform;
        this._xAxisTextTransform = _x;
        return this; 
    }
    xAxisTickFormat(_x): any{
       if (!arguments.length) return this._xAxisTickFormat;
        this._xAxisTickFormat = _x;
        return this; 
    }