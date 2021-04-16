# org.autoplot.hapiserver.CsvDataFormatterComma Separated Value (CSV) formatter
CsvDataFormatter( )


***
<a name="finalize"></a>
# finalize
finalize( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/OutputStream.html">java.io.OutputStream</a> out ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
out - a OutputStream

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=finalize&unscoped_q=finalize">[search for examples]</a>

***
<a name="initialize"></a>
# initialize
initialize( <a href="https://docs.oracle.com/javase/9/docs/api/JSONObject.html">JSONObject</a> info, <a href="https://docs.oracle.com/javase/9/docs/api/java/io/OutputStream.html">java.io.OutputStream</a> out, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> record ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
info - a JSONObject
<br>out - a OutputStream
<br>record - a QDataSet

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=initialize&unscoped_q=initialize">[search for examples]</a>

***
<a name="initializeReader"></a>
# initializeReader
initializeReader( <a href="https://docs.oracle.com/javase/9/docs/api/JSONObject.html">JSONObject</a> info, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> record ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>



### Parameters:
info - a JSONObject
<br>record - a String

### Returns:
org.das2.qds.QDataSet


<a href="https://github.com/autoplot/dev/search?q=initializeReader&unscoped_q=initializeReader">[search for examples]</a>

***
<a name="main"></a>
# main
main( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> args ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
args - a java.lang.String[]

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=main&unscoped_q=main">[search for examples]</a>

***
<a name="readRecord"></a>
# readRecord
readRecord( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> record, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> recordInfo ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

read a record which has been formatted by this.

### Parameters:
record - the formatted record.
<br>recordInfo - example record which provides the units for parsing.

### Returns:
the parsed record.

<a href="https://github.com/autoplot/dev/search?q=readRecord&unscoped_q=readRecord">[search for examples]</a>

***
<a name="sendRecord"></a>
# sendRecord
sendRecord( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/OutputStream.html">java.io.OutputStream</a> out, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> record ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
out - a OutputStream
<br>record - a QDataSet

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=sendRecord&unscoped_q=sendRecord">[search for examples]</a>

