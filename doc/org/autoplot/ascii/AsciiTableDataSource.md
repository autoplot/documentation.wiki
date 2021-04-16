# org.autoplot.ascii.AsciiTableDataSourceDataSource for reading data in ASCII files, where each record is 
 one line of the file, and each record has the same number of fields.  
 This reads in each record and splits on the delimiter, which is typically
 guessed by examining the first 5 viable records.  This also supports
 combining times that are in several fields.  
 
 This also handles true CSV files, where a quoted field may contain a 
 newline character.  
 
 Last, a three or four column ASCII file containing two ISO8601 strings 
 for the first two columns is automatically treated as an "events list",
 a list of named intervals.
AsciiTableDataSource( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> uri )
Creates a new instance of AsciiTableDataSource

***
<a name="PARAM_INTERVAL_TAG"></a>
# PARAM_INTERVAL_TAG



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
<a name="getMetadata"></a>
# getMetadata
getMetadata( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>



### Parameters:
mon - a ProgressMonitor

### Returns:
java.util.Map


<a href="https://github.com/autoplot/dev/search?q=getMetadata&unscoped_q=getMetadata">[search for examples]</a>

***
<a name="parseColumns"></a>
# parseColumns
parseColumns( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> fieldCount ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return a list of column names, supporting:<ul>
 <li>field1,field3,field5
 <li>field1,field3-field5
 <li>field1,field3:field5  exclusive
 </ul>

### Parameters:
s - a String
<br>fieldCount - a int

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/int[].html">int[]</a>

### See Also:
<a href='#parseRangeStr'>parseRangeStr(java.lang.String, int)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=parseColumns&unscoped_q=parseColumns">[search for examples]</a>

