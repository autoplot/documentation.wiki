# org.das2.dataset.VectorUtil
VectorUtil( )


***
<a name="closestXTag"></a>
# closestXTag
closestXTag( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> datum ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Parameters:
ds - a DataSet
<br>datum - a Datum

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=closestXTag&unscoped_q=closestXTag">[search for examples]</a>

closestXTag( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> x, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
***
<a name="dumpToAsciiStream"></a>
# dumpToAsciiStream
dumpToAsciiStream( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/VectorDataSet.html">org.das2.dataset.VectorDataSet</a> vds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> xmin, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> xmax, <a href="https://docs.oracle.com/javase/9/docs/api/java/io/OutputStream.html">java.io.OutputStream</a> out ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
vds - a VectorDataSet
<br>xmin - a Datum
<br>xmax - a Datum
<br>out - a OutputStream

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=dumpToAsciiStream&unscoped_q=dumpToAsciiStream">[search for examples]</a>

dumpToAsciiStream( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/VectorDataSet.html">org.das2.dataset.VectorDataSet</a> vds, <a href="https://docs.oracle.com/javase/9/docs/api/java/io/OutputStream.html">java.io.OutputStream</a> out ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
dumpToAsciiStream( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/VectorDataSet.html">org.das2.dataset.VectorDataSet</a> vds, <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/channels/WritableByteChannel.html">java.nio.channels.WritableByteChannel</a> out ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="dumpToBinaryStream"></a>
# dumpToBinaryStream
dumpToBinaryStream( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/VectorDataSet.html">org.das2.dataset.VectorDataSet</a> vds, <a href="https://docs.oracle.com/javase/9/docs/api/java/io/OutputStream.html">java.io.OutputStream</a> out ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
vds - a VectorDataSet
<br>out - a OutputStream

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=dumpToBinaryStream&unscoped_q=dumpToBinaryStream">[search for examples]</a>

***
<a name="dumpToDas2Stream"></a>
# dumpToDas2Stream
dumpToDas2Stream( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/VectorDataSet.html">org.das2.dataset.VectorDataSet</a> vds, <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/channels/WritableByteChannel.html">java.nio.channels.WritableByteChannel</a> out, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> asciiTransferTypes, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> sendStreamDescriptor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

write the data to a das2Stream

### Parameters:
vds - a VectorDataSet
<br>out - a WritableByteChannel
<br>asciiTransferTypes - a boolean
<br>sendStreamDescriptor - if false, then don't send the stream and don't close

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=dumpToDas2Stream&unscoped_q=dumpToDas2Stream">[search for examples]</a>

***
<a name="finiteDerivative"></a>
# finiteDerivative
finiteDerivative( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/VectorDataSet.html">org.das2.dataset.VectorDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> n ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/VectorDataSet.html">org.das2.dataset.VectorDataSet</a>

Return the finite difference derivative of the dataset, between elements that
 are n steps apart.
 Because we don't have a general-purpose way to divide units, the units returned
 are dimensionless.

### Parameters:
ds - a VectorDataSet
<br>n - a int

### Returns:
org.das2.dataset.VectorDataSet


<a href="https://github.com/autoplot/dev/search?q=finiteDerivative&unscoped_q=finiteDerivative">[search for examples]</a>

***
<a name="getXTagArrayDouble"></a>
# getXTagArrayDouble
getXTagArrayDouble( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a> vds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
vds - a DataSet
<br>units - a Units

### Returns:
double[]


<a href="https://github.com/autoplot/dev/search?q=getXTagArrayDouble&unscoped_q=getXTagArrayDouble">[search for examples]</a>

***
<a name="median"></a>
# median
median( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/VectorDataSet.html">org.das2.dataset.VectorDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>



### Parameters:
ds - a VectorDataSet

### Returns:
org.das2.datum.Datum


<a href="https://github.com/autoplot/dev/search?q=median&unscoped_q=median">[search for examples]</a>

***
<a name="reduce2D"></a>
# reduce2D
reduce2D( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> xds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> start, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> finish, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> xLimit, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> yLimit ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

produce a simpler version of the dataset by averaging adjacent data.
 code taken from org.das2.graph.GraphUtil.reducePath.  Adjacent points are
 averaged together until a point is found that is not in the bin, and then
 a new bin is started.  The bin's lower bounds are integer multiples
 of xLimit and yLimit.

 If yLimit is null, then averaging is done for all points in the x bin,
 regardless of how close they are in Y.  This is similarly true when
 xLimit is null.

 xLimit and yLimit are rank 0 datasets, so that they can indicate that binning
 should be done in log space rather than linear.  In this case, a SCALE_TYPE
 for the dataset should be "log" and its unit should be convertible to
 Units.logERatio (for example, Units.log10Ratio or Units.percentIncrease).
 Note when either is log, then averaging is done in the log space.

### Parameters:
xds - the x tags
<br>ds - the y tags
<br>start - first index.
<br>finish - last (non-inclusive) index.
<br>xLimit - the size of the bins or null to indicate no limit.
<br>yLimit - the size of the bins or null to indicate no limit.

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=reduce2D&unscoped_q=reduce2D">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/VectorDataSet.html">org.das2.dataset.VectorDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Parameters:
ds - a VectorDataSet

### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

