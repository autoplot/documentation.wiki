# org.das2.graph.ArrowAn arrow component that lives on the canvas, and utility methods
 for drawing arrows.
Arrow( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a> c, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Point.html">java.awt.Point</a> head, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Point.html">java.awt.Point</a> tail )


***
<a name="paintArrow"></a>
# paintArrow
paintArrow( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics2D.html">java.awt.Graphics2D</a> g, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Point.html">java.awt.Point</a> head, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Point.html">java.awt.Point</a> tail, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> headSize, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/Arrow/HeadStyle.html">org.das2.graph.Arrow.HeadStyle</a> style ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

paint the arrow with the given thickness and head style.

### Parameters:
g - the graphics context.
<br>head - the point locating the head of the arrow
<br>tail - the point locating the tail of the arrow
<br>headSize - the size of the arrow head.
<br>style - HeadStyle.DRAFTING, etc.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=paintArrow&unscoped_q=paintArrow">[search for examples]</a>

paintArrow( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics2D.html">java.awt.Graphics2D</a> g, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/geom/Point2D.html">java.awt.geom.Point2D</a> head, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/geom/Point2D.html">java.awt.geom.Point2D</a> tail, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> headSize, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/Arrow/HeadStyle.html">org.das2.graph.Arrow.HeadStyle</a> style ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="resize"></a>
# resize
resize(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=resize&unscoped_q=resize">[search for examples]</a>

