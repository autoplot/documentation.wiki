# org.das2.event.DragRendererA DragRenderer provides the feedback to the human operator
 of what their mousing is doing.  It applies constraints to the
 drag as well. It promotes the AWT mouse events into events
 that represent the operation, implementing for example mouse
 gestures.
***
<a name="ghostColor"></a>
# ghostColor

use this color when drawing ghostly backgrounds for contrast.

***
<a name="clear"></a>
# clear
clear( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics.html">java.awt.Graphics</a> g ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

clears whatever renderDrag rendered.  This is not used by the DasMouseInputAdapter,
 but must still be supported for now.  Originally the drag renderer would have
 to unpaint itself as well, but this is no longer used.

### Parameters:
g - the graphics context

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=clear&unscoped_q=clear">[search for examples]</a>

***
<a name="getMouseDragEvent"></a>
# getMouseDragEvent
getMouseDragEvent( Object source, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Point.html">java.awt.Point</a> p1, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Point.html">java.awt.Point</a> p2, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> isModified ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/event/MouseDragEvent.html">org.das2.event.MouseDragEvent</a>

promotes the drag begin and end into a mouseDragEvent.

### Parameters:
source - a Object
<br>p1 - the click point
<br>p2 - the current mouse position during drag and release.
<br>isModified - a boolean

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/event/MouseDragEvent.html">org.das2.event.MouseDragEvent</a>


<a href="https://github.com/autoplot/dev/search?q=getMouseDragEvent&unscoped_q=getMouseDragEvent">[search for examples]</a>

***
<a name="isPointSelection"></a>
# isPointSelection
isPointSelection(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

indicates that the mouse module's mousePointSelected() should be called as new mouse events come in.

### Returns:
true if the mouse module should receive events during the drag.

<a href="https://github.com/autoplot/dev/search?q=isPointSelection&unscoped_q=isPointSelection">[search for examples]</a>

***
<a name="isUpdatingDragSelection"></a>
# isUpdatingDragSelection
isUpdatingDragSelection(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

range selection events should be fired during drag.

### Returns:
true if selection events should be fired during drag.

<a href="https://github.com/autoplot/dev/search?q=isUpdatingDragSelection&unscoped_q=isUpdatingDragSelection">[search for examples]</a>

***
<a name="renderDrag"></a>
# renderDrag
renderDrag( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics.html">java.awt.Graphics</a> g, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Point.html">java.awt.Point</a> p1, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Point.html">java.awt.Point</a> p2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Rectangle.html">java.awt.Rectangle</a>

draws the drag for mousing from p1 to p2, and returns an array of
 Rectangles covering the rendering.  If nothing is drawn, then an 
 array of length zero should be returned, and nulls are allowed in the
 array. p1 and p2, and g are in the canvas frame of reference.

### Parameters:
g - the graphics context for rendering
<br>p1 - the click point
<br>p2 - the current mouse position during drag and release.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Rectangle[].html">java.awt.Rectangle[]</a>


<a href="https://github.com/autoplot/dev/search?q=renderDrag&unscoped_q=renderDrag">[search for examples]</a>

