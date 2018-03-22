## Series

Inheriting from a common [`Series`](http://teechart.net/docs/teechart/jscript/lib/Tee.Series.html) class, several charting styles are provided, each as a different object class with its own properties and methods.

* [`Line`](http://teechart.net/docs/teechart/jscript/lib/Tee.Line.html)
* [`Bar`](http://teechart.net/docs/teechart/jscript/lib/Tee.Bar.html) / [`Horizontal Bar`](http://teechart.net/docs/teechart/jscript/lib/Tee.HorizBar.html)
* [`Volume`](http://teechart.net/docs/teechart/jscript/lib/Tee.Volume.html)
* [`Area`](http://teechart.net/docs/teechart/jscript/lib/Tee.Area.html) / [`Horizontal Area`](http://teechart.net/docs/teechart/jscript/lib/Tee.HorizArea.html)
* [`PointXY`](http://teechart.net/docs/teechart/jscript/lib/Tee.PointXY.html) (scatter)
* [`Pie`](http://teechart.net/docs/teechart/jscript/lib/Tee.Pie.html)
* [`Donut`](http://teechart.net/docs/teechart/jscript/lib/Tee.Donut.html)
* [`Bubble`](http://teechart.net/docs/teechart/jscript/lib/Tee.Bubble.html)
* [`Candle`](http://teechart.net/docs/teechart/jscript/lib/Tee.Candle.html) (financial OHLC)
* [`Gantt`](http://teechart.net/docs/teechart/jscript/lib/Tee.Gantt.html)
* [`Circular Gauge`](http://teechart.net/docs/teechart/jscript/lib/Tee.CircularGauge.html)
* [`ColorGrid`](http://teechart.net/docs/teechart/jscript/lib/Tee.ColorGrid.html)
* [`Polar`](http://teechart.net/docs/teechart/jscript/lib/Tee.Polar.html)
* [`Surface`](http://teechart.net/docs/teechart/jscript/lib/Tee.Surface.html)
* [`Map`](http://teechart.net/docs/teechart/jscript/lib/Tee.Map.html)

### Series Marks

The marks property displays text annotations near series points:

```javascript
var s = new Tee.Bar();
s.marks.visible = true;
s.marks.style = “percent”;
```