# org.autoplot.AutoRangeUtil
AutoRangeUtil( )


***
<a name="autoRange"></a>
# autoRange
autoRange( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> hist, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> properties ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/AutoRangeUtil/AutoRangeDescriptor.html">org.autoplot.AutoRangeUtil.AutoRangeDescriptor</a>

this is a copy of the other autorange, lacking some of its hacks.  TODO: why?
 This is not used.

### Parameters:
hist - a QDataSet
<br>ds - a QDataSet
<br>properties - a java.util.Map

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/AutoRangeUtil/AutoRangeDescriptor.html">org.autoplot.AutoRangeUtil.AutoRangeDescriptor</a>

### See Also:
<a href='#autoRange'>autoRange(QDataSet, java.util.Map, boolean)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=autoRange&unscoped_q=autoRange">[search for examples]</a>

autoRange( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> properties ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/AutoRangeUtil/AutoRangeDescriptor.html">org.autoplot.AutoRangeUtil.AutoRangeDescriptor</a><br>
autoRange( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> properties, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> ignoreDsProps ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/AutoRangeUtil/AutoRangeDescriptor.html">org.autoplot.AutoRangeUtil.AutoRangeDescriptor</a><br>
***
<a name="bounds"></a>
# bounds
bounds( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> dataSet, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/RenderType.html">org.autoplot.RenderType</a> renderType ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

return the bounding qube for the given render type.  This was stolen from Test022.

### Parameters:
dataSet - a QDataSet
<br>renderType - a RenderType

### Returns:
bounding cube[3,2]

<a href="https://github.com/autoplot/dev/search?q=bounds&unscoped_q=bounds">[search for examples]</a>

