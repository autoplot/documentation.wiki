# org.das2.event.LengthDragRendererIndicate the length and the slope of the line.
LengthDragRenderer( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvasComponent.html">org.das2.graph.DasCanvasComponent</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> xaxis, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> yaxis )
Creates a new instance of PointSlopeDragRenderer

***
<a name="isShowFit"></a>
# isShowFit
isShowFit(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

true if the fit should be shown

### Returns:
true if the fit should be shown

<a href="https://github.com/autoplot/dev/search?q=isShowFit&unscoped_q=isShowFit">[search for examples]</a>

***
<a name="isShowSlope"></a>
# isShowSlope
isShowSlope(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

true if the slope should be shown

### Returns:
true if the slope should be shown

<a href="https://github.com/autoplot/dev/search?q=isShowSlope&unscoped_q=isShowSlope">[search for examples]</a>

***
<a name="renderDrag"></a>
# renderDrag
renderDrag( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics.html">java.awt.Graphics</a> g1, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Point.html">java.awt.Point</a> p1, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Point.html">java.awt.Point</a> p2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Rectangle.html">java.awt.Rectangle</a>



### Parameters:
g1 - a Graphics
<br>p1 - a Point
<br>p2 - a Point

### Returns:
java.awt.Rectangle[]


<a href="https://github.com/autoplot/dev/search?q=renderDrag&unscoped_q=renderDrag">[search for examples]</a>

***
<a name="setShowFit"></a>
# setShowFit
setShowFit( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> showFit ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

if true then show the fit for all but xlog,ylin.

### Parameters:
showFit - if true then show the fit for all but xlog,ylin.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setShowFit&unscoped_q=setShowFit">[search for examples]</a>

***
<a name="setShowSlope"></a>
# setShowSlope
setShowSlope( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> showSlope ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

true if the slope should be shown

### Parameters:
showSlope - true if the slope should be shown

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setShowSlope&unscoped_q=setShowSlope">[search for examples]</a>

