# org.autoplot.binarydatasource.BinaryDataSourceBinaryDataSource returns data backed by binary data files.  Data
 is downloaded using the usual mechanisms, then mapped into memory
 using Java NIO, and presented as a QDataSet using BufferDataSet.
BinaryDataSource( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> uri )


***
<a name="getDataSet"></a>
# getDataSet
getDataSet( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>



### Parameters:
mon - a ProgressMonitor

### Returns:
org.das2.qds.QDataSet


<a href="https://github.com/autoplot/dev/search?q=getDataSet&unscoped_q=getDataSet">[search for examples]</a>

***
<a name="parseRecFormat"></a>
# parseRecFormat
parseRecFormat( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> recFormat ) &rarr; Object

returns [ int[] offsets, Object[] types, Integer count, Integer recSizeBytes ].

### Parameters:
recFormat - a String

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Object[].html">java.lang.Object[]</a>


<a href="https://github.com/autoplot/dev/search?q=parseRecFormat&unscoped_q=parseRecFormat">[search for examples]</a>

