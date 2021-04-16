# org.autoplot.ascii.AsciiTableDataSourceFormatFormat the QDataSet into Ascii tables.  
 <ul>
 <li>header=rich include "rich ascii" metadata.
 <li>header=none don't include any headers.
 <li>tformat=iso8601 use ISO8601 times (like 2015-01-01T00:00Z)
 <li>tformat=hours+since+2015-01-01T00:00 use offsets. (timeformat and tformat are aliases)
 <li>tformat=$Y+$J+$H+$M+$S. (separate into columns for each component)
 <li>tformat=day
 <li>format=%5.2f use this formatter for data.
 </ul>
AsciiTableDataSourceFormat( )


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

format the data to an ASCII table file.  No controls are provided presently, but this
 may change.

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

