# org.das2.graph.PsymType-safe enumeration class for the psym property of
 a <code>DasSymbolPlot</code>, with values for none, dots, circles, etc.
***
<a name="NONE"></a>
# NONE



***
<a name="DOTS"></a>
# DOTS



***
<a name="CIRCLES"></a>
# CIRCLES



***
<a name="TRIANGLES"></a>
# TRIANGLES



***
<a name="CROSS"></a>
# CROSS



***
<a name="draw"></a>
# draw
draw( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics.html">java.awt.Graphics</a> g, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> x, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> y, <a href="https://docs.oracle.com/javase/9/docs/api/float.html">float</a> size ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Draw the psym at the given coordinates.
 if <code>drawsLines()</code> returns false, then the
 ix and iy parameters are ignored.

### Parameters:
g - the graphics context.
<br>x - the x position of the middle of the symbol
<br>y - the y position of the middle of the symbol
<br>size - size of the symbol

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=draw&unscoped_q=draw">[search for examples]</a>

***
<a name="drawListIcon"></a>
# drawListIcon
drawListIcon( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics2D.html">java.awt.Graphics2D</a> g, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> x, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> y ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
g - a Graphics2D
<br>x - a int
<br>y - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=drawListIcon&unscoped_q=drawListIcon">[search for examples]</a>

***
<a name="drawTriangle"></a>
# drawTriangle
drawTriangle( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics.html">java.awt.Graphics</a> g, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> x, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> y, <a href="https://docs.oracle.com/javase/9/docs/api/float.html">float</a> size ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
g - a Graphics
<br>x - a double
<br>y - a double
<br>size - a float

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=drawTriangle&unscoped_q=drawTriangle">[search for examples]</a>

***
<a name="getListIcon"></a>
# getListIcon
getListIcon(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/Icon.html">javax.swing.Icon</a>



### Returns:
javax.swing.Icon


<a href="https://github.com/autoplot/dev/search?q=getListIcon&unscoped_q=getListIcon">[search for examples]</a>

***
<a name="getListLabel"></a>
# getListLabel
getListLabel(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getListLabel&unscoped_q=getListLabel">[search for examples]</a>

***
<a name="parsePsym"></a>
# parsePsym
parsePsym( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> str ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/Psym.html">org.das2.graph.Psym</a>

return a Psym for the name, like none, dots, circles, etc.

### Parameters:
str - the name, e.g. none, dots, etc.

### Returns:
Psym.NONE, Psym.DOTS, etc.

<a href="https://github.com/autoplot/dev/search?q=parsePsym&unscoped_q=parsePsym">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

