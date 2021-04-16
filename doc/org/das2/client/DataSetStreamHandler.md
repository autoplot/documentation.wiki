# org.das2.client.DataSetStreamHandler
DataSetStreamHandler( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> extraProperties, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> monitor )
create a DataSetStreamHandler.

***
<a name="getDataSet"></a>
# getDataSet
getDataSet(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a>

return the dataset collected or null if no packets were received.

### Returns:
the dataset collected or null if no packets were received.

<a href="https://github.com/autoplot/dev/search?q=getDataSet&unscoped_q=getDataSet">[search for examples]</a>

***
<a name="getReadPackets"></a>
# getReadPackets
getReadPackets(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=getReadPackets&unscoped_q=getReadPackets">[search for examples]</a>

***
<a name="packet"></a>
# packet
packet( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/stream/PacketDescriptor.html">org.das2.stream.PacketDescriptor</a> pd, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> xTag, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/DatumVector.html">org.das2.datum.DatumVector</a> vectors ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
pd - a PacketDescriptor
<br>xTag - a Datum
<br>vectors - a org.das2.datum.DatumVector[]

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=packet&unscoped_q=packet">[search for examples]</a>

***
<a name="packetDescriptor"></a>
# packetDescriptor
packetDescriptor( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/stream/PacketDescriptor.html">org.das2.stream.PacketDescriptor</a> pd ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
pd - a PacketDescriptor

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=packetDescriptor&unscoped_q=packetDescriptor">[search for examples]</a>

***
<a name="setReadPackets"></a>
# setReadPackets
setReadPackets( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> b ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
b - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setReadPackets&unscoped_q=setReadPackets">[search for examples]</a>

***
<a name="streamClosed"></a>
# streamClosed
streamClosed( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/stream/StreamDescriptor.html">org.das2.stream.StreamDescriptor</a> sd ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
sd - a StreamDescriptor

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=streamClosed&unscoped_q=streamClosed">[search for examples]</a>

***
<a name="streamComment"></a>
# streamComment
streamComment( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/stream/StreamComment.html">org.das2.stream.StreamComment</a> sc ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
sc - a StreamComment

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=streamComment&unscoped_q=streamComment">[search for examples]</a>

***
<a name="streamDescriptor"></a>
# streamDescriptor
streamDescriptor( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/stream/StreamDescriptor.html">org.das2.stream.StreamDescriptor</a> sd ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
sd - a StreamDescriptor

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=streamDescriptor&unscoped_q=streamDescriptor">[search for examples]</a>

***
<a name="streamException"></a>
# streamException
streamException( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/stream/StreamException.html">org.das2.stream.StreamException</a> se ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
se - a StreamException

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=streamException&unscoped_q=streamException">[search for examples]</a>

