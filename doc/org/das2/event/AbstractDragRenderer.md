# org.das2.event.AbstractDragRendererDo-nothing drag renderer and extension point for other DragRenderers.
AbstractDragRenderer( )


AbstractDragRenderer( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvasComponent.html">org.das2.graph.DasCanvasComponent</a> parent )


***
<a name="clear"></a>
# clear
clear( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics.html">java.awt.Graphics</a> g ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

this is not used, and is left over from an old version of the library.

### Parameters:
g - a Graphics

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=clear&unscoped_q=clear">[search for examples]</a>

***
<a name="getMouseDragEvent"></a>
# getMouseDragEvent
getMouseDragEvent( Object source, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Point.html">java.awt.Point</a> p1, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Point.html">java.awt.Point</a> p2, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> isModified ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/event/MouseDragEvent.html">org.das2.event.MouseDragEvent</a>

return the event for the gesture.  A mouse box event is returned.

### Parameters:
source - a Object
<br>p1 - a Point
<br>p2 - a Point
<br>isModified - a boolean

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/event/MouseDragEvent.html">org.das2.event.MouseDragEvent</a>


<a href="https://github.com/autoplot/dev/search?q=getMouseDragEvent&unscoped_q=getMouseDragEvent">[search for examples]</a>

***
<a name="getParent"></a>
# getParent
getParent(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvasComponent.html">org.das2.graph.DasCanvasComponent</a>



### Returns:
org.das2.graph.DasCanvasComponent


<a href="https://github.com/autoplot/dev/search?q=getParent&unscoped_q=getParent">[search for examples]</a>

***
<a name="isPointSelection"></a>
# isPointSelection
isPointSelection(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

indicates that MM.mousePointSelected() should called as new mouse events 
 come in.

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isPointSelection&unscoped_q=isPointSelection">[search for examples]</a>

***
<a name="isUpdatingDragSelection"></a>
# isUpdatingDragSelection
isUpdatingDragSelection(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

range selection events should be fired during drag.

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isUpdatingDragSelection&unscoped_q=isUpdatingDragSelection">[search for examples]</a>

***
<a name="setParent"></a>
# setParent
setParent( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvasComponent.html">org.das2.graph.DasCanvasComponent</a> parent ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
parent - a DasCanvasComponent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setParent&unscoped_q=setParent">[search for examples]</a>

