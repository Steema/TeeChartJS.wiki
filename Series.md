## Series

Inheriting from a common [`Series`](http://www.steema.com/files/public/teechart/html5/latest/docs/tee/Tee.Series.html) class, several charting styles are provided, each as a different object class with its own properties and methods.

* [`Line`](http://www.steema.com/files/public/teechart/html5/latest/docs/tee/Tee.Line.html)
* [`Bar`](http://www.steema.com/files/public/teechart/html5/latest/docs/tee/Tee.Bar.html) / [`Horizontal Bar`](http://www.steema.com/files/public/teechart/html5/latest/docs/tee/Tee.HorizBar.html)
* [`Volume`](http://www.steema.com/files/public/teechart/html5/latest/docs/tee/Tee.Volume.html)
* [`Area`](http://www.steema.com/files/public/teechart/html5/latest/docs/tee/Tee.Area.html) / [`Horizontal Area`](http://www.steema.com/files/public/teechart/html5/latest/docs/tee/Tee.HorizArea.html)
* [`PointXY`](http://www.steema.com/files/public/teechart/html5/latest/docs/tee/Tee.PointXY.html) (scatter)
* [`Pie`](http://www.steema.com/files/public/teechart/html5/latest/docs/tee/Tee.Pie.html)
* [`Donut`](http://www.steema.com/files/public/teechart/html5/latest/docs/tee/Tee.Donut.html)
* [`Bubble`](http://www.steema.com/files/public/teechart/html5/latest/docs/tee/Tee.Bubble.html)
* [`Candle`](http://www.steema.com/files/public/teechart/html5/latest/docs/tee/Tee.Candle.html) (financial OHLC)
* [`Gantt`](http://www.steema.com/files/public/teechart/html5/latest/docs/tee/Tee.Gantt.html)
* [`Circular Gauge`](http://www.steema.com/files/public/teechart/html5/latest/docs/tee/Tee.CircularGauge.html)
* [`ColorGrid`](http://www.steema.com/files/public/teechart/html5/latest/docs/tee/Tee.ColorGrid.html)
* [`Polar`](http://www.steema.com/files/public/teechart/html5/latest/docs/tee/Tee.Polar.html)
* [`Surface`](http://www.steema.com/files/public/teechart/html5/latest/docs/tee/Tee.Surface.html)
* [`Map`](http://www.steema.com/files/public/teechart/html5/latest/docs/tee/TeeMap.html)
* [`ActivityGauge`](http://www.steema.com/files/public/teechart/html5/latest/docs/tee/Tee.ActivityGauge.html)

### Series Marks

The marks property displays text annotations near series points:

```javascript
var s = new Tee.Bar();
s.marks.visible = true;
s.marks.style = “percent”;
```