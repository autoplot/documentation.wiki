# org.das2.graph.Painterinterface for objects that can paint on a graphics context from the canvas.
 We introduce the interface so that objects can be painted without having
 the overhead of full Swing components.
***
<a name="paint"></a>
# paint
paint( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics2D.html">java.awt.Graphics2D</a> g ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

the graphics context, in the canvas coordinates, is provided for additional
 painting.

### Parameters:
g - the graphics context.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=paint&unscoped_q=paint">[search for examples]</a>

