# org.das2.dataset.TableUtil
TableUtil( )


***
<a name="checkForNaN"></a>
# checkForNaN
checkForNaN( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/TableDataSet.html">org.das2.dataset.TableDataSet</a> tds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
tds - a TableDataSet

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=checkForNaN&unscoped_q=checkForNaN">[search for examples]</a>

***
<a name="closestDatum"></a>
# closestDatum
closestDatum( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/TableDataSet.html">org.das2.dataset.TableDataSet</a> table, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> x, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> y ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>



### Parameters:
table - a TableDataSet
<br>x - a Datum
<br>y - a Datum

### Returns:
org.das2.datum.Datum


<a href="https://github.com/autoplot/dev/search?q=closestDatum&unscoped_q=closestDatum">[search for examples]</a>

***
<a name="closestRow"></a>
# closestRow
closestRow( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/TableDataSet.html">org.das2.dataset.TableDataSet</a> table, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> itable, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> datum ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Parameters:
table - a TableDataSet
<br>itable - a int
<br>datum - a Datum

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=closestRow&unscoped_q=closestRow">[search for examples]</a>

closestRow( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/TableDataSet.html">org.das2.dataset.TableDataSet</a> table, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> itable, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> x, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
***
<a name="collapse"></a>
# collapse
collapse( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/TableDataSet.html">org.das2.dataset.TableDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> offset, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> length ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/VectorDataSet.html">org.das2.dataset.VectorDataSet</a>



### Parameters:
ds - a TableDataSet
<br>offset - a int
<br>length - a int

### Returns:
org.das2.dataset.VectorDataSet


<a href="https://github.com/autoplot/dev/search?q=collapse&unscoped_q=collapse">[search for examples]</a>

***
<a name="dumpToAsciiStream"></a>
# dumpToAsciiStream
dumpToAsciiStream( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/TableDataSet.html">org.das2.dataset.TableDataSet</a> tds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> xmin, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> xmax, <a href="https://docs.oracle.com/javase/9/docs/api/java/io/OutputStream.html">java.io.OutputStream</a> out ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
tds - a TableDataSet
<br>xmin - a Datum
<br>xmax - a Datum
<br>out - a OutputStream

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=dumpToAsciiStream&unscoped_q=dumpToAsciiStream">[search for examples]</a>

dumpToAsciiStream( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/TableDataSet.html">org.das2.dataset.TableDataSet</a> tds, <a href="https://docs.oracle.com/javase/9/docs/api/java/io/OutputStream.html">java.io.OutputStream</a> out ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
dumpToAsciiStream( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/TableDataSet.html">org.das2.dataset.TableDataSet</a> tds, <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/channels/WritableByteChannel.html">java.nio.channels.WritableByteChannel</a> out ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="dumpToBinaryStream"></a>
# dumpToBinaryStream
dumpToBinaryStream( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/TableDataSet.html">org.das2.dataset.TableDataSet</a> tds, <a href="https://docs.oracle.com/javase/9/docs/api/java/io/OutputStream.html">java.io.OutputStream</a> out ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
tds - a TableDataSet
<br>out - a OutputStream

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=dumpToBinaryStream&unscoped_q=dumpToBinaryStream">[search for examples]</a>

***
<a name="dumpToDas2Stream"></a>
# dumpToDas2Stream
dumpToDas2Stream( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> tds, <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/channels/WritableByteChannel.html">java.nio.channels.WritableByteChannel</a> out, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> asciiTransferTypes, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> sendStreamDescriptor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Write das2stream directly from QDataSet.

### Parameters:
tds - rank 2 table or rank 3 join of tables.
<br>out - output channel which will receive the stream.
<br>asciiTransferTypes - if true then use ascii to transfer data.
<br>sendStreamDescriptor - if true send the stream header, if false don't output it.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=dumpToDas2Stream&unscoped_q=dumpToDas2Stream">[search for examples]</a>

dumpToDas2Stream( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/TableDataSet.html">org.das2.dataset.TableDataSet</a> tds, <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/channels/WritableByteChannel.html">java.nio.channels.WritableByteChannel</a> out, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> asciiTransferTypes, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> sendStreamDescriptor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="getDatumVector"></a>
# getDatumVector
getDatumVector( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/TableDataSet.html">org.das2.dataset.TableDataSet</a> tds, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/DatumVector.html">org.das2.datum.DatumVector</a>



### Parameters:
tds - a TableDataSet
<br>i - a int

### Returns:
org.das2.datum.DatumVector


<a href="https://github.com/autoplot/dev/search?q=getDatumVector&unscoped_q=getDatumVector">[search for examples]</a>

***
<a name="getLargestYTag"></a>
# getLargestYTag
getLargestYTag( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/TableDataSet.html">org.das2.dataset.TableDataSet</a> tds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>



### Parameters:
tds - a TableDataSet

### Returns:
org.das2.datum.Datum


<a href="https://github.com/autoplot/dev/search?q=getLargestYTag&unscoped_q=getLargestYTag">[search for examples]</a>

***
<a name="getNextRow"></a>
# getNextRow
getNextRow( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/TableDataSet.html">org.das2.dataset.TableDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> itable, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> datum ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return the first row after the datum.  Handles mono decreasing.

### Parameters:
ds - a TableDataSet
<br>itable - a int
<br>datum - a Datum

### Returns:
the row which is greater than or equal to the datum

<a href="https://github.com/autoplot/dev/search?q=getNextRow&unscoped_q=getNextRow">[search for examples]</a>

***
<a name="getPreviousRow"></a>
# getPreviousRow
getPreviousRow( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/TableDataSet.html">org.das2.dataset.TableDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> itable, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> datum ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return the first row before the datum.  Handles mono decreasing.

### Parameters:
ds - a TableDataSet
<br>itable - a int
<br>datum - a Datum

### Returns:
the row which is less than or equal to the datum

<a href="https://github.com/autoplot/dev/search?q=getPreviousRow&unscoped_q=getPreviousRow">[search for examples]</a>

***
<a name="getSmallestYTag"></a>
# getSmallestYTag
getSmallestYTag( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/TableDataSet.html">org.das2.dataset.TableDataSet</a> tds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>



### Parameters:
tds - a TableDataSet

### Returns:
org.das2.datum.Datum


<a href="https://github.com/autoplot/dev/search?q=getSmallestYTag&unscoped_q=getSmallestYTag">[search for examples]</a>

***
<a name="getYTagArrayDouble"></a>
# getYTagArrayDouble
getYTagArrayDouble( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/TableDataSet.html">org.das2.dataset.TableDataSet</a> table, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> itable, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
table - a TableDataSet
<br>itable - a int
<br>units - a Units

### Returns:
double[]


<a href="https://github.com/autoplot/dev/search?q=getYTagArrayDouble&unscoped_q=getYTagArrayDouble">[search for examples]</a>

***
<a name="getYTagsDatumVector"></a>
# getYTagsDatumVector
getYTagsDatumVector( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/TableDataSet.html">org.das2.dataset.TableDataSet</a> tds, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> itable ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/DatumVector.html">org.das2.datum.DatumVector</a>



### Parameters:
tds - a TableDataSet
<br>itable - a int

### Returns:
org.das2.datum.DatumVector


<a href="https://github.com/autoplot/dev/search?q=getYTagsDatumVector&unscoped_q=getYTagsDatumVector">[search for examples]</a>

***
<a name="guessYTagWidth"></a>
# guessYTagWidth
guessYTagWidth( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/TableDataSet.html">org.das2.dataset.TableDataSet</a> table ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>



### Parameters:
table - a TableDataSet

### Returns:
org.das2.datum.Datum


<a href="https://github.com/autoplot/dev/search?q=guessYTagWidth&unscoped_q=guessYTagWidth">[search for examples]</a>

guessYTagWidth( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/TableDataSet.html">org.das2.dataset.TableDataSet</a> table, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> itable ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a><br>
***
<a name="tableIndexAt"></a>
# tableIndexAt
tableIndexAt( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/TableDataSet.html">org.das2.dataset.TableDataSet</a> table, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Parameters:
table - a TableDataSet
<br>i - a int

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=tableIndexAt&unscoped_q=tableIndexAt">[search for examples]</a>

***
<a name="tableMax"></a>
# tableMax
tableMax( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/TableDataSet.html">org.das2.dataset.TableDataSet</a> tds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
tds - a TableDataSet
<br>units - a Units

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=tableMax&unscoped_q=tableMax">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/TableDataSet.html">org.das2.dataset.TableDataSet</a> tds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Parameters:
tds - a TableDataSet

### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

