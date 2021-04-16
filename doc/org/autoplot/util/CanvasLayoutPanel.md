# org.autoplot.util.CanvasLayoutPanelThis is the small GUI in the upper left corner of the layout tab, which
 shows abstractly where plots sit in relation to one another, for
 reference.
CanvasLayoutPanel( )


***
<a name="PROP_COMPONENT"></a>
# PROP_COMPONENT



***
<a name="PROP_SELECTEDCOMPONENTS"></a>
# PROP_SELECTEDCOMPONENTS



***
<a name="addComponentType"></a>
# addComponentType
addComponentType( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Class.html">java.lang.Class</a> c, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a> color ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

mark this type of component with the given color.

### Parameters:
c - the class of the component, like org.das2.graph.DasPlot.class
<br>color - the color, like Color.BLUE

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addComponentType&unscoped_q=addComponentType">[search for examples]</a>

***
<a name="getCanvasComponentAt"></a>
# getCanvasComponentAt
getCanvasComponentAt( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> x, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> y ) &rarr; Object

return the plot component at the position on this GUI.

### Parameters:
x - the x position, 0 is left side of this component.
<br>y - the x position, 0 is top of this component.

### Returns:
DasPlot, DasAxis, etc.

<a href="https://github.com/autoplot/dev/search?q=getCanvasComponentAt&unscoped_q=getCanvasComponentAt">[search for examples]</a>

***
<a name="getCanvasComponentsWithin"></a>
# getCanvasComponentsWithin
getCanvasComponentsWithin( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Rectangle.html">java.awt.Rectangle</a> r ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

get the canvas components within the rectangle.

### Parameters:
r - rectangle within the GUI.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>


<a href="https://github.com/autoplot/dev/search?q=getCanvasComponentsWithin&unscoped_q=getCanvasComponentsWithin">[search for examples]</a>

***
<a name="getComponent"></a>
# getComponent
getComponent(  ) &rarr; Object

get the primary selected component.

### Returns:
a Object


<a href="https://github.com/autoplot/dev/search?q=getComponent&unscoped_q=getComponent">[search for examples]</a>

***
<a name="getSelectedComponents"></a>
# getSelectedComponents
getSelectedComponents(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

get the user-selected components.

### Returns:
a list containing the components.

<a href="https://github.com/autoplot/dev/search?q=getSelectedComponents&unscoped_q=getSelectedComponents">[search for examples]</a>

***
<a name="setComponent"></a>
# setComponent
setComponent( Object component ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the primary selected component.

### Parameters:
component - null or the selected component.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setComponent&unscoped_q=setComponent">[search for examples]</a>

***
<a name="setContainer"></a>
# setContainer
setContainer( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a> c ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

this is the JComponent we are monitoring.  If this is a
 DasCanvas, then a special listener is added for repaints.

### Parameters:
c - a DasCanvas

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setContainer&unscoped_q=setContainer">[search for examples]</a>

***
<a name="setRectangleSelect"></a>
# setRectangleSelect
setRectangleSelect( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Rectangle.html">java.awt.Rectangle</a> r ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the bounds of the selecting rectangle, to provide feedback.

### Parameters:
r - a Rectangle

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setRectangleSelect&unscoped_q=setRectangleSelect">[search for examples]</a>

***
<a name="setSelectedComponents"></a>
# setSelectedComponents
setSelectedComponents( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> selectedComponents ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the selected components.

### Parameters:
selectedComponents - a java.util.List

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setSelectedComponents&unscoped_q=setSelectedComponents">[search for examples]</a>

setSelectedComponents( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Rectangle.html">java.awt.Rectangle</a> r ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
