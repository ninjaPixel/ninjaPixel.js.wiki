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

```javascript
    .ninja-horizontalGrid,
    .ninja-verticalGrid {
        stroke: lightgrey;
        opacity: 0.7;
    }
```

The classes of all svg elements created by ninjaPixel.js are prefixed with `ninja-`, to reduce the chance of name clashes.