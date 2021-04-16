# org.das2.qstream.AsciiTransferTypeTransfer type that represents data as formatted ASCII strings.  See
 also AsciiTimeTransferType, which represents UT times.
AsciiTransferType( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> sizeBytes, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> scientificNotation )


***
<a name="getByName"></a>
# getByName
getByName( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> properties ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qstream/TransferType.html">org.das2.qstream.TransferType</a>



### Parameters:
name - a String
<br>properties - a java.util.Map

### Returns:
org.das2.qstream.TransferType


<a href="https://github.com/autoplot/dev/search?q=getByName&unscoped_q=getByName">[search for examples]</a>

***
<a name="isAscii"></a>
# isAscii
isAscii(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isAscii&unscoped_q=isAscii">[search for examples]</a>

***
<a name="name"></a>
# name
name(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=name&unscoped_q=name">[search for examples]</a>

***
<a name="read"></a>
# read
read( <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/ByteBuffer.html">java.nio.ByteBuffer</a> buffer ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
buffer - a ByteBuffer

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=read&unscoped_q=read">[search for examples]</a>

***
<a name="sizeBytes"></a>
# sizeBytes
sizeBytes(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=sizeBytes&unscoped_q=sizeBytes">[search for examples]</a>

***
<a name="write"></a>
# write
write( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> d, <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/ByteBuffer.html">java.nio.ByteBuffer</a> buffer ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
d - a double
<br>buffer - a ByteBuffer

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=write&unscoped_q=write">[search for examples]</a>

