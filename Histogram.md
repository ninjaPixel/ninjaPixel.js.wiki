Plot histograms using the ninjaPixel.Histogram class. See an example [here](http://bl.ocks.org/ninjaPixel/b98177c0d7b2d7334846).

##Properties

<a name="plotFrequency" href="Histogram#plotFrequency">#</a> chart.<b>plotFrequency</b>(<i>boolean</i>)  
If set to true, the frequency of data bins will be plotted on the y-axis. If false, then the probability will be plotted on the y-axis.

<a name="bins" href="Histogram#bins">#</a> chart.<b>bins</b>(<i>d3 object</i>)  
Supply a d3 object to specify the bins. E.G.:
```javascript
chart.bins(d3.scale.linear().ticks(15))
```