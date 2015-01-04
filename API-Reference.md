## Properties
Any chart that extends ```_Chart``` will be able to call the following functions. Note that passing arguments to the function will set the relevant property and return the chart object, enabling multiple functions to be chained together. If a function is called and no parameters are supplied, then the relevant property is returned.


<a name="axesOrigin" href="Properties#axesOrigin">#</a> chart.<b>axesOrigin</b>(<i>object</i>)

Set the origin of the x and y axes by passing in an object with a numerical value for ```x``` and ```y```. The origin is set when the internal functions ```_plotXAxis``` and ```_plotYAxis``` are called (these methods can be called as part of the implementation of a new chart, not by the end user). 

```javascript
chart.axesOrigin({x:0, y:0})
```


<a name="itemFill" href="Properties#itemFill">#</a> chart.<b>itemFill</b>(<i>string | function</i>)

Set the fill property with either a string or a function.
```javascript
chart.itemFill('blue')
```
```javascript
chart.itemFill(function(d){return d.color;})
```
Internally, when assigning an item's fill, by setting it to the ```this._itemFill``` property, use the ```this._functor``` function, as the property could be either a variable or function:

```javascript
selection.style({
            fill: (d, i) => {return this._functor(this._itemFill, d, i);}
          })
```
<a name="itemStroke" href="Properties#itemStroke">#</a> chart.<b>itemStroke</b>(<i>string | function</i>)

<a name="itemOpacity" href="Properties#itemOpacity">#</a> chart.<b>itemOpacity</b>(<i>number | function</i>)

<a name="mouseOverItemOpacity" href="Properties#mouseOverItemOpacity">#</a> chart.<b>mouseOverItemOpacity</b>(<i>number | function</i>)

<a name="mouseOverItemStroke" href="Properties#mouseOverItemStroke">#</a> chart.<b>mouseOverItemStroke</b>(<i>string | function</i>)

<a name="transitionDelay" href="Properties#transitionDelay">#</a> chart.<b>transitionDelay</b>(<i>number | function</i>)

<a name="y1Max" href="Properties#y1Max">#</a> chart.<b>y1Max</b>(<i>number</i>)

<a name="y2Max" href="Properties#y2Max">#</a> chart.<b>y2Max</b>(<i>number</i>)

<a name="y1Min" href="Properties#y1Min">#</a> chart.<b>y1Min</b>(<i>number</i>)

<a name="y2Min" href="Properties#y2Min">#</a> chart.<b>y2Min</b>(<i>number</i>)
    
<a name="xMax" href="Properties#xMax">#</a> chart.<b>xMax</b>(<i>number</i>)

<a name="xMin" href="Properties#xMin">#</a> chart.<b>xMin</b>(<i>number</i>)

<a name="plotBackground" href="Properties#plotBackground">#</a> chart.<b>plotBackground</b>(<i>boolean</i>)

Will create a background svg rect, which is member of the class ```.ninja-background```. Use CSS to style this element (see the [[Styling]] page).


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