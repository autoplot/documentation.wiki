# org.das2.dataset.test.RipplesDataSetDescriptor
RipplesDataSetDescriptor( )


RipplesDataSetDescriptor( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> x1, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> y1, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> p1, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> x2, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> y2, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> p2, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> nx, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> ny )
creates a DataSetDescriptor (note the range and resolution is ignored--an unneccessary use
 since Render now has setDataSet method) that is the sum of two ripples.

***
<a name="getDataSetImpl"></a>
# getDataSetImpl
getDataSetImpl( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> start, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> end, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> resolution, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> monitor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a>



### Parameters:
start - a Datum
<br>end - a Datum
<br>resolution - a Datum
<br>monitor - a ProgressMonitor

### Returns:
org.das2.dataset.DataSet


<a href="https://github.com/autoplot/dev/search?q=getDataSetImpl&unscoped_q=getDataSetImpl">[search for examples]</a>

***
<a name="getXUnits"></a>
# getXUnits
getXUnits(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a>



### Returns:
org.das2.datum.Units


<a href="https://github.com/autoplot/dev/search?q=getXUnits&unscoped_q=getXUnits">[search for examples]</a>

***
<a name="getYUnits"></a>
# getYUnits
getYUnits(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a>



### Returns:
org.das2.datum.Units


<a href="https://github.com/autoplot/dev/search?q=getYUnits&unscoped_q=getYUnits">[search for examples]</a>

***
<a name="getZUnits"></a>
# getZUnits
getZUnits(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a>



### Returns:
org.das2.datum.Units


<a href="https://github.com/autoplot/dev/search?q=getZUnits&unscoped_q=getZUnits">[search for examples]</a>

