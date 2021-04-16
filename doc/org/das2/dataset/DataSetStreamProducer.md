# org.das2.dataset.DataSetStreamProducerConfigurable class for serializing a DataSet into a das2Stream.  This class
 handles both VectorDataSets and TableDataSets, and uses java beans properties
 to control how the stream is produced.  This code subsumes the functionality
 of TableUtil.dumpToDas2Stream and VectorUtil.dumpToDas2Stream.
DataSetStreamProducer( )
Creates a new instance of DataSetStreamProducer

***
<a name="getDataSet"></a>
# getDataSet
getDataSet(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a>

Getter for property dataSet.

### Returns:
Value of property dataSet.

<a href="https://github.com/autoplot/dev/search?q=getDataSet&unscoped_q=getDataSet">[search for examples]</a>

***
<a name="isAsciiTransferTypes"></a>
# isAsciiTransferTypes
isAsciiTransferTypes(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

Getter for property asciiTransferTypes.

### Returns:
Value of property asciiTransferTypes.

<a href="https://github.com/autoplot/dev/search?q=isAsciiTransferTypes&unscoped_q=isAsciiTransferTypes">[search for examples]</a>

***
<a name="isCompressed"></a>
# isCompressed
isCompressed(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

Getter for property compressed.

### Returns:
Value of property compressed.

<a href="https://github.com/autoplot/dev/search?q=isCompressed&unscoped_q=isCompressed">[search for examples]</a>

***
<a name="setAsciiTransferTypes"></a>
# setAsciiTransferTypes
setAsciiTransferTypes( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> asciiTransferTypes ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

If true, use ascii-type transfer types when creating the stream, so the 
 stream is more easily read by humans and stream-naive parsers.

### Parameters:
asciiTransferTypes - New value of property asciiTransferTypes.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setAsciiTransferTypes&unscoped_q=setAsciiTransferTypes">[search for examples]</a>

***
<a name="setCompressed"></a>
# setCompressed
setCompressed( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> compressed ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

If true, create a compressed stream.

### Parameters:
compressed - New value of property compressed.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setCompressed&unscoped_q=setCompressed">[search for examples]</a>

***
<a name="setDataSet"></a>
# setDataSet
setDataSet( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a> dataSet ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property dataSet.

### Parameters:
dataSet - New value of property dataSet.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDataSet&unscoped_q=setDataSet">[search for examples]</a>

***
<a name="writeStream"></a>
# writeStream
writeStream( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/OutputStream.html">java.io.OutputStream</a> out ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

convenient method for writing to an OutputStream.  Simply
 uses Channels.newChannel to create a WritableByteChannel.

### Parameters:
out - a OutputStream

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=writeStream&unscoped_q=writeStream">[search for examples]</a>

writeStream( <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/channels/WritableByteChannel.html">java.nio.channels.WritableByteChannel</a> out ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
