# org.das2.graph.SelectionUtilutilities for managing selection feedback, where we have a glow to indicate 
 focus.
SelectionUtil( )


***
<a name="NULL"></a>
# NULL



***
<a name="getSelectionArea"></a>
# getSelectionArea
getSelectionArea( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/Renderer.html">org.das2.graph.Renderer</a> r ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Shape.html">java.awt.Shape</a>

returns the selection area, or SelectionUtil.NULL.

### Parameters:
r - the renderer, one of a list of coded renderers

### Returns:
the renderer-specific selection area, or the current bounds of the renderer parent.
 TODO: this should be part of the Renderer interface.

<a href="https://github.com/autoplot/dev/search?q=getSelectionArea&unscoped_q=getSelectionArea">[search for examples]</a>

getSelectionArea( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvasComponent.html">org.das2.graph.DasCanvasComponent</a> cc ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Shape.html">java.awt.Shape</a><br>
