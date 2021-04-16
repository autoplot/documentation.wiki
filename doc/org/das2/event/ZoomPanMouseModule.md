# org.das2.event.ZoomPanMouseModuleProvide navigation similar to Google Maps, where drag events result a pan on the axes, and mouse wheel events
 are zoom in and zoom out.  This is typically attached to the middle mouse button.
ZoomPanMouseModule( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvasComponent.html">org.das2.graph.DasCanvasComponent</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> horizontalAxis, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> verticalAxis )
Creates a new instance of ZoomPanMouseModule

***
<a name="mouseDragged"></a>
# mouseDragged
mouseDragged( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/MouseEvent.html">java.awt.event.MouseEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
e - a MouseEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=mouseDragged&unscoped_q=mouseDragged">[search for examples]</a>

***
<a name="mousePressed"></a>
# mousePressed
mousePressed( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/MouseEvent.html">java.awt.event.MouseEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
e - a MouseEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=mousePressed&unscoped_q=mousePressed">[search for examples]</a>

***
<a name="mouseReleased"></a>
# mouseReleased
mouseReleased( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/MouseEvent.html">java.awt.event.MouseEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
e - a MouseEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=mouseReleased&unscoped_q=mouseReleased">[search for examples]</a>

***
<a name="mouseWheelMoved"></a>
# mouseWheelMoved
mouseWheelMoved( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/MouseWheelEvent.html">java.awt.event.MouseWheelEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

mouse wheel events zoom or pan rapidly.  With a physical wheel, I (jbf) found
 that I get 17ms per click, and this is managable.  With a touchpad on a mac,
 these events come much faster, like 10ms per click, which can disorient the
 operator.  So we limit the speed to 20ms per click, for now by dropping
 rapid clicks.

### Parameters:
e - a MouseWheelEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=mouseWheelMoved&unscoped_q=mouseWheelMoved">[search for examples]</a>

