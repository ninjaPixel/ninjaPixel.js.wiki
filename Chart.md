Any chart that extends ```_Chart``` will be able to call the following functions. Note that passing arguments to the function will set the relevant property and return the chart object, enabling multiple functions to be chained together. If a function is called and no parameters are supplied, then the relevant property is returned.

## Properties  

<a name="axesOrigin" href="Chart#axesOrigin">#</a> chart.<b>axesOrigin</b>(<i>object</i>)  
Set the origin of the x and y axes by passing in an object with a numerical value for ```x``` and ```y```. The origin is set when the internal functions ```_plotXAxis``` and ```_plotYAxis``` are called (these methods can be called as part of the implementation of a new chart, not by the end user). 

```javascript
chart.axesOrigin({x:0, y:0})
```


<a name="itemFill" href="Chart#itemFill">#</a> chart.<b>itemFill</b>(<i>string | function</i>)  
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
<a name="itemStroke" href="Chart#itemStroke">#</a> chart.<b>itemStroke</b>(<i>string | function</i>)

<a name="itemOpacity" href="Chart#itemOpacity">#</a> chart.<b>itemOpacity</b>(<i>number | function</i>)

<a name="mouseOverItemOpacity" href="Chart#mouseOverItemOpacity">#</a> chart.<b>mouseOverItemOpacity</b>(<i>number | function</i>)

<a name="mouseOverItemStroke" href="Chart#mouseOverItemStroke">#</a> chart.<b>mouseOverItemStroke</b>(<i>string | function</i>)

<a name="transitionDelay" href="Chart#transitionDelay">#</a> chart.<b>transitionDelay</b>(<i>number | function</i>)

<a name="y1Max" href="Chart#y1Max">#</a> chart.<b>y1Max</b>(<i>number</i>)

<a name="y2Max" href="Chart#y2Max">#</a> chart.<b>y2Max</b>(<i>number</i>)

<a name="y1Min" href="Chart#y1Min">#</a> chart.<b>y1Min</b>(<i>number</i>)

<a name="y2Min" href="Chart#y2Min">#</a> chart.<b>y2Min</b>(<i>number</i>)
    
<a name="xMax" href="Chart#xMax">#</a> chart.<b>xMax</b>(<i>number</i>)

<a name="xMin" href="Chart#xMin">#</a> chart.<b>xMin</b>(<i>number</i>)

<a name="plotBackground" href="Chart#plotBackground">#</a> chart.<b>plotBackground</b>(<i>boolean</i>)  
Will create a background svg rect, which is member of the class ```.ninja-background```. Use CSS to style this element (see the [[Styling]] page).

<a name="onMouseover" href="Chart#onMouseover">#</a> chart.<b>onMouseover</b>(<i>function</i>)

<a name="onMouseout" href="Chart#onMouseout">#</a> chart.<b>onMouseout</b>(<i>function</i>)

<a name="onClick" href="Chart#onClick">#</a> chart.<b>onClick</b>(<i>function</i>)

<a name="toolTip" href="Chart#toolTip">#</a> chart.<b>toolTip</b>(<i>object</i>)

<a name="showToolTip" href="Chart#showToolTip">#</a> chart.<b>showToolTip</b>(<i>boolean</i>)

<a name="plotVerticalGridTopping" href="Chart#plotVerticalGridTopping">#</a> chart.<b>plotVerticalGridTopping</b>(<i>boolean</i>)

<a name="plotVerticalGrid" href="Chart#plotVerticalGrid">#</a> chart.<b>plotVerticalGrid</b>(<i>boolean</i>)

<a name="plotHorizontalGridTopping" href="Chart#plotHorizontalGridTopping">#</a> chart.<b>plotHorizontalGridTopping</b>(<i>boolean</i>)
 
<a name="plotHorizontalGrid" href="Chart#plotHorizontalGrid">#</a> chart.<b>plotHorizontalGrid</b>(<i>boolean</i>)  

<a name="transitionEase" href="Chart#transitionEase">#</a> chart.<b>transitionEase</b>(<i>string</i>)  

<a name="transitionDuration" href="Chart#transitionDuration">#</a> chart.<b>transitionDuration</b>(<i>number</i>)  

<a name="yAxis1Title" href="Chart#yAxis1Title">#</a> chart.<b>yAxis1Title</b>(<i>string</i>)  

<a name="yAxis2Title" href="Chart#yAxis2Title">#</a> chart.<b>yAxis2Title</b>(<i>string</i>)  

<a name="xAxisTitle" href="Chart#xAxisTitle">#</a> chart.<b>xAxisTitle</b>(<i>string</i>)

<a name="width" href="Chart#width">#</a> chart.<b>width</b>(<i>number</i>)  

<a name="height" href="Chart#height">#</a> chart.<b>height</b>(<i>number</i>)  

<a name="margin" href="Chart#margin">#</a> chart.<b>margin</b>(<i>object</i>)  
The margin object must have the properties of top, bottom, left and right. EG:
```javascript
chart.margin({
            top: 100,
            bottom: 80,
            left: 60,
            right: 30
        })
```

<a name="title" href="Chart#title">#</a> chart.<b>title</b>(<i>string</i>)  

<a name="xAxisTextTransform" href="Chart#xAxisTextTransform">#</a> chart.<b>xAxisTextTransform</b>(<i>string</i>)  
Supply a transform to apply to the X-Axis text elements. EG:
```javascript
chart.xAxisTextTransform('rotate(-90) translate(-10,-13)');
```
<a name="xAxisTickFormat" href="Chart#xAxisTickFormat">#</a> chart.<b>xAxisTickFormat</b>(<i>string</i>)  
```javascript
chart.xAxisTickFormat(d3.time.format('%a %e %b'));
````

<a name="xAxisTicks" href="Chart#xAxisTicks">#</a> chart.<b>xAxisTicks</b>(<i>d3 ticks</i>)  
```javascript
chart.xAxisTicks(d3.time.fridays);
```

<a name="yAxisTickFormat" href="Chart#yAxisTickFormat">#</a> chart.<b>yAxisTickFormat</b>(<i>string</i>)  


<a name="yAxisTicks" href="Chart#yAxisTicks">#</a> chart.<b>yAxisTicks</b>(<i>d3 ticks</i>)  
