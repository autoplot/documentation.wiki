# org.das2.graph.VectorPlotRendererDraw vectors as arrows, from a dataset[:,4] where
 dataset[0,:] is x,y,dx,dy.
VectorPlotRenderer( )


***
<a name="PROP_SCALE"></a>
# PROP_SCALE

property name for the scale.

***
<a name="acceptsData"></a>
# acceptsData
acceptsData( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the renderer accepts data in this form.  This
 renderer needs rank 2 data with 4 columns,

### Parameters:
ds - a QDataSet

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>


<a href="https://github.com/autoplot/dev/search?q=acceptsData&unscoped_q=acceptsData">[search for examples]</a>

***
<a name="doAutorange"></a>
# doAutorange
doAutorange( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

autorange on the data, returning a rank 2 bounds for the dataset.

### Parameters:
ds - the dataset to autorange.

### Returns:
a bounds dataset, where result[0,:] is the xrange and result[1,:] is the yrange.

<a href="https://github.com/autoplot/dev/search?q=doAutorange&unscoped_q=doAutorange">[search for examples]</a>

***
<a name="getScale"></a>
# getScale
getScale(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

get the scale relating the length of the vector (dx and dy, the last two 
 columns) to the positions of the vector (in the first two columns).

### Returns:
the scale

<a href="https://github.com/autoplot/dev/search?q=getScale&unscoped_q=getScale">[search for examples]</a>

***
<a name="render"></a>
# render
render( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics2D.html">java.awt.Graphics2D</a> g1, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> xAxis, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> yAxis ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
g1 - a Graphics2D
<br>xAxis - a DasAxis
<br>yAxis - a DasAxis

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=render&unscoped_q=render">[search for examples]</a>

***
<a name="setScale"></a>
# setScale
setScale( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> scale ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the scale relating the length of the vector (dx and dy, the last two 
 columns) to the positions of the vector (in the first two columns).
 Default is 1.

### Parameters:
scale - the new scale

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setScale&unscoped_q=setScale">[search for examples]</a>

