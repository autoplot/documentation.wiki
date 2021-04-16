# org.das2.qstream.QDataSetStreamHandlerreads a stream and produces QDataSets representing the data found on the stream. The stream is read in, and
 then getDataSet or getDataSet(name) is called to retrieve datasets.
QDataSetStreamHandler( )


***
<a name="BUILDER_JOIN_CHILDREN"></a>
# BUILDER_JOIN_CHILDREN



***
<a name="flattenJoin"></a>
# flattenJoin
flattenJoin( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/MutablePropertyDataSet.html">org.das2.qds.MutablePropertyDataSet</a>

since an appended series of rank 1 datasets will return as a rank 2 join, this utility provides a
 standard place to flatten it. This will also flatten DEPENDNAME_0.

### Parameters:
ds - rank 2 or 3 join dataset.

### Returns:
rank 1 or 2 dataset.

<a href="https://github.com/autoplot/dev/search?q=flattenJoin&unscoped_q=flattenJoin">[search for examples]</a>

***
<a name="getDataSet"></a>
# getDataSet
getDataSet( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

return the dataset from the stream.

### Parameters:
name - the name of the dataset to retrieve.

### Returns:
the dataset

<a href="https://github.com/autoplot/dev/search?q=getDataSet&unscoped_q=getDataSet">[search for examples]</a>

getDataSet(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="getDataSetNames"></a>
# getDataSetNames
getDataSetNames(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

return a list of available datasets

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>


<a href="https://github.com/autoplot/dev/search?q=getDataSetNames&unscoped_q=getDataSetNames">[search for examples]</a>

***
<a name="getDataSetNamesAndDescriptions"></a>
# getDataSetNamesAndDescriptions
getDataSetNamesAndDescriptions(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>

return a list of available datasets and their label (or name if not available).

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>


<a href="https://github.com/autoplot/dev/search?q=getDataSetNamesAndDescriptions&unscoped_q=getDataSetNamesAndDescriptions">[search for examples]</a>

***
<a name="getReadPackets"></a>
# getReadPackets
getReadPackets(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

if true, then packets are interpreted.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>


<a href="https://github.com/autoplot/dev/search?q=getReadPackets&unscoped_q=getReadPackets">[search for examples]</a>

***
<a name="isFlattenableJoin"></a>
# isFlattenableJoin
isFlattenableJoin( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

If the dataset is a join of appendable datasets, then we can append them to reduce the rank by 1 and
 make one long time series. These datasets should be equivalent, however most of the system doesn't
 implement this (and probably never will). So this is a bit of a kludge, where I don't want to flatten a
 dataset automatically, but we probably want to.

### Parameters:
ds - a join dataset of rank 2 or rank 3.

### Returns:
true if the data can be joined.

<a href="https://github.com/autoplot/dev/search?q=isFlattenableJoin&unscoped_q=isFlattenableJoin">[search for examples]</a>

***
<a name="packet"></a>
# packet
packet( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qstream/PacketDescriptor.html">org.das2.qstream.PacketDescriptor</a> pd, <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/ByteBuffer.html">java.nio.ByteBuffer</a> data ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
pd - a PacketDescriptor
<br>data - a ByteBuffer

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=packet&unscoped_q=packet">[search for examples]</a>

***
<a name="packetDescriptor"></a>
# packetDescriptor
packetDescriptor( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qstream/PacketDescriptor.html">org.das2.qstream.PacketDescriptor</a> pd ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
pd - a PacketDescriptor

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=packetDescriptor&unscoped_q=packetDescriptor">[search for examples]</a>

***
<a name="setReadPackets"></a>
# setReadPackets
setReadPackets( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> val ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set this is false if you just want to look at the empty dataset metadata.

### Parameters:
val - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setReadPackets&unscoped_q=setReadPackets">[search for examples]</a>

***
<a name="streamClosed"></a>
# streamClosed
streamClosed( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qstream/StreamDescriptor.html">org.das2.qstream.StreamDescriptor</a> sd ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
sd - a StreamDescriptor

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=streamClosed&unscoped_q=streamClosed">[search for examples]</a>

***
<a name="streamComment"></a>
# streamComment
streamComment( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qstream/StreamComment.html">org.das2.qstream.StreamComment</a> se ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
se - a StreamComment

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=streamComment&unscoped_q=streamComment">[search for examples]</a>

***
<a name="streamDescriptor"></a>
# streamDescriptor
streamDescriptor( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qstream/StreamDescriptor.html">org.das2.qstream.StreamDescriptor</a> sd ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
sd - a StreamDescriptor

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=streamDescriptor&unscoped_q=streamDescriptor">[search for examples]</a>

***
<a name="streamException"></a>
# streamException
streamException( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qstream/StreamException.html">org.das2.qstream.StreamException</a> se ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
se - a StreamException

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=streamException&unscoped_q=streamException">[search for examples]</a>

