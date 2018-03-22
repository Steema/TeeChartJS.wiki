## The Canvas

Charts are displayed by default using [HTML5 Canvas](https://html.spec.whatwg.org/multipage/canvas.html#the-canvas-element) elements.

```html
<canvas id="canvas1" width="300" height="200"></canvas>
```

The main class `Tee.Chart` should be initialized passing the `<canvas>` element or its id as string:

* Using the canvas id:

```javascript
var Chart1=new Tee.Chart("canvas1");
```

* Using the element:

```javascript
var Chart1=new Tee.Chart(document.getElementById("canvas1"));
```

Hidden charts can be created without passing any canvas parameter:

```javascript
var Chart1=new Tee.Chart();
```

### Drawing

Charts are rendered to canvas when calling the draw method:

```javascript
Chart1.draw();
```