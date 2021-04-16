# org.das2.event.LabelDragRendererLabelDragRenderer draws a label at the current mouse location.  Typically
 this one overrides this class and calls the setLabel and super.renderDrag
 classes.
LabelDragRenderer( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvasComponent.html">org.das2.graph.DasCanvasComponent</a> parent )
create an instance.

LabelDragRenderer( )
create an instance, and presumably the mouse module will set the parent.

***
<a name="clear"></a>
# clear
clear( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics.html">java.awt.Graphics</a> g ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
g - a Graphics

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=clear&unscoped_q=clear">[search for examples]</a>

***
<a name="getMouseDragEvent"></a>
# getMouseDragEvent
getMouseDragEvent( Object source, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Point.html">java.awt.Point</a> p1, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Point.html">java.awt.Point</a> p2, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> isModified ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/event/MouseDragEvent.html">org.das2.event.MouseDragEvent</a>

This method is called by the DMIA on mouse release.  We use this to infer the mouse release
 and hide the Window.  Note this assumes isUpdatingDragSelection is false!
 TODO: DMIA should call clear so this is more explicit.

### Parameters:
source - a Object
<br>p1 - a Point
<br>p2 - a Point
<br>isModified - a boolean

### Returns:
the DragEvent

<a href="https://github.com/autoplot/dev/search?q=getMouseDragEvent&unscoped_q=getMouseDragEvent">[search for examples]</a>

***
<a name="isPointSelection"></a>
# isPointSelection
isPointSelection(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isPointSelection&unscoped_q=isPointSelection">[search for examples]</a>

***
<a name="isTooltip"></a>
# isTooltip
isTooltip(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isTooltip&unscoped_q=isTooltip">[search for examples]</a>

***
<a name="isUpdatingDragSelection"></a>
# isUpdatingDragSelection
isUpdatingDragSelection(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isUpdatingDragSelection&unscoped_q=isUpdatingDragSelection">[search for examples]</a>

***
<a name="renderDrag"></a>
# renderDrag
renderDrag( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics.html">java.awt.Graphics</a> g, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Point.html">java.awt.Point</a> p1, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Point.html">java.awt.Point</a> p2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Rectangle.html">java.awt.Rectangle</a>



### Parameters:
g - a Graphics
<br>p1 - a Point
<br>p2 - a Point

### Returns:
java.awt.Rectangle[]


<a href="https://github.com/autoplot/dev/search?q=renderDrag&unscoped_q=renderDrag">[search for examples]</a>

***
<a name="setLabel"></a>
# setLabel
setLabel( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the label to be drawn.  This should be done before this object's renderDrag is called.

### Parameters:
s - the label, which can contain Granny control sequences like !A and !n.

### Returns:
void (returns nothing)

### See Also:
<a href='http://autoplot.org/help#Granny_Strings'>http://autoplot.org/help#Granny_Strings</a> <br>

<a href="https://github.com/autoplot/dev/search?q=setLabel&unscoped_q=setLabel">[search for examples]</a>

***
<a name="setTooltip"></a>
# setTooltip
setTooltip( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> tooltip ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
tooltip - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setTooltip&unscoped_q=setTooltip">[search for examples]</a>

