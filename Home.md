ninjaPixel.js is a framework for creating d3.js charts. It handles the boring stuff, like drawing axes, freeing you up to code your visualisation. 

If you have used the [reusable charts pattern](http://bost.ocks.org/mike/chart/) then you will find yourself writing the same bits of code, over and over, such as the getter/setter functions and also performing operations such as drawing axes and creating titles. ninjaPixel.js makes use of prototypal inheritance by defining common functions in the _Chart class. New chart classes then extend from _Chart and can use its functions.

Perhaps an example will make things clearer:

