# org.das2.graph.LookupAxisThis is like a TCA, but is an axis which has ticks positioned by another axis.
LookupAxis( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> axis )


***
<a name="paintComponent"></a>
# paintComponent
paintComponent( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics.html">java.awt.Graphics</a> g ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
g - a Graphics

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=paintComponent&unscoped_q=paintComponent">[search for examples]</a>

***
<a name="resize"></a>
# resize
resize(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=resize&unscoped_q=resize">[search for examples]</a>

***
<a name="setAxis"></a>
# setAxis
setAxis( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> axis ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the axis.  This must be in units convertible to xx.
 This must be a vertical axis with ticks on the left side, for now.

### Parameters:
axis - the axis.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setAxis&unscoped_q=setAxis">[search for examples]</a>

***
<a name="setDataSet"></a>
# setDataSet
setDataSet( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> yy ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
yy - a QDataSet

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDataSet&unscoped_q=setDataSet">[search for examples]</a>

setDataSet( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> xx, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> yy ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="updateTicks"></a>
# updateTicks
updateTicks(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

the axis has changed, so update the tick positions.
 preconditions: the axis ticks have changed.
 postconditions: new x values have been calculated in xpos and fpos

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=updateTicks&unscoped_q=updateTicks">[search for examples]</a>

