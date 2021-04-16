# org.autoplot.hapiserver.BinaryDataFormatterFormat to binary types.  Note that TransferTypes use doubles to communicate,
 so floating point numbers may not format precisely.
BinaryDataFormatter( )


***
<a name="finalize"></a>
# finalize
finalize( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/OutputStream.html">java.io.OutputStream</a> out ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

perform any final operations to the stream.  This 
 DOES NOT close the stream!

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
<a name="sendRecord"></a>
# sendRecord
sendRecord( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/OutputStream.html">java.io.OutputStream</a> out, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> record ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
out - a OutputStream
<br>record - a QDataSet

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=sendRecord&unscoped_q=sendRecord">[search for examples]</a>

