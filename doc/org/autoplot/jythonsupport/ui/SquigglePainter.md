# org.autoplot.jythonsupport.ui.SquigglePainter
SquigglePainter( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a> color )


***
<a name="paintLayer"></a>
# paintLayer
paintLayer( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics.html">java.awt.Graphics</a> g1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> offs0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> offs1, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Shape.html">java.awt.Shape</a> bounds, <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/text/JTextComponent.html">javax.swing.text.JTextComponent</a> c, <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/text/View.html">javax.swing.text.View</a> view ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Shape.html">java.awt.Shape</a>

Paints a portion of a highlight.

### Parameters:
g1 - the graphics context
<br>offs0 - the starting model offset >= 0
<br>offs1 - the ending model offset >= offs1
<br>bounds - the bounding box of the view, which is not
	       necessarily the region to paint.
<br>c - the editor
<br>view - View painting for

### Returns:
region drawing occured in

<a href="https://github.com/autoplot/dev/search?q=paintLayer&unscoped_q=paintLayer">[search for examples]</a>

