# org.das2.graph.DasCanvasComponentInterfaceAll entities on the DasCanvas are DasCanvasComponents.
***
<a name="paintComponent"></a>
# paintComponent
paintComponent( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics.html">java.awt.Graphics</a> g ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

this paints the component, the point 0,0 always refers to the upper-left corner
 of the canvas.

### Parameters:
g - a Graphics

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=paintComponent&unscoped_q=paintComponent">[search for examples]</a>

***
<a name="resize"></a>
# resize
resize(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

This is called when the canvas is resized or something has happened to make the
 boundries change.  This code should call the setBounds( Rectangle )

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=resize&unscoped_q=resize">[search for examples]</a>

