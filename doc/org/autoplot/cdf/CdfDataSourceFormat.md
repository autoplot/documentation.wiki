# org.autoplot.cdf.CdfDataSourceFormatFormat the QDataSet into CDF tables, using Nand Lal's library.
 Datasets will be assigned names if they don't have a NAME property.
 If the append=T parameter is set, then variables should have names.
 if the bundle=T parameter is set, then bundles should be unbundled into separate variables.
CdfDataSourceFormat( )


***
<a name="canFormat"></a>
# canFormat
canFormat( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
ds - a QDataSet

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=canFormat&unscoped_q=canFormat">[search for examples]</a>

***
<a name="formatData"></a>
# formatData
formatData( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> uri, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> data, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
uri - a String
<br>data - a QDataSet
<br>mon - a ProgressMonitor

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=formatData&unscoped_q=formatData">[search for examples]</a>

***
<a name="getDescription"></a>
# getDescription
getDescription(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getDescription&unscoped_q=getDescription">[search for examples]</a>

***
<a name="streamData"></a>
# streamData
streamData( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> params, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Iterator.html">java.util.Iterator</a> data, <a href="https://docs.oracle.com/javase/9/docs/api/java/io/OutputStream.html">java.io.OutputStream</a> out ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
params - a java.util.Map
<br>data - a java.util.Iterator
<br>out - a OutputStream

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=streamData&unscoped_q=streamData">[search for examples]</a>

