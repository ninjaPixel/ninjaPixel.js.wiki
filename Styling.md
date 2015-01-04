In most cases it is possible to style elements in CSS or in the code. For chart items such as lines, bars, etc it generally makes sense to style from the code as you may want to use complicated logic to determine the style. e.g.

```javascript
    .itemFill(function(d){
      if(d.y>0){
        return 'green';
      } else {
        return 'red';
      }
    })
```
For more generic stuff, which is unlikely to change in the chart's lifecycle, CSS is simpler. For example, the gridlines can be styled in CSS as follows:

```css
    .ninja-horizontalGrid,
    .ninja-verticalGrid {
        stroke: lightgrey;
        opacity: 0.7;
    }
```

The classes of all svg elements created by ninjaPixel.js are prefixed with `ninja-`, to reduce the chance of name clashes.

###Background

See the fill property of ```.ninja-background``` to change the background color. Also, just setting the stroke is an easy way to outline the plot area, as seen in [this blo.ck](http://bl.ocks.org/ninjaPixel/ca9c408a63d47ccbdca3).
```css
    .ninja-background{
        fill: none;
        stroke: #333333;
    }
```