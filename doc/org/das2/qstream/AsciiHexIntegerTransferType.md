# org.das2.qstream.AsciiHexIntegerTransferTypeformat as hex, useful for RGB colors, where the color is represented as
 0xRRGGBB.
AsciiHexIntegerTransferType( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> sizeBytes )


***
<a name="getByName"></a>
# getByName
getByName( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> ttype, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> properties ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qstream/TransferType.html">org.das2.qstream.TransferType</a>



### Parameters:
ttype - a String
<br>properties - a java.util.Map

### Returns:
org.das2.qstream.TransferType


<a href="https://github.com/autoplot/dev/search?q=getByName&unscoped_q=getByName">[search for examples]</a>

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
<a name="write"></a>
# write
write( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> d, <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/ByteBuffer.html">java.nio.ByteBuffer</a> buffer ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
d - a double
<br>buffer - a ByteBuffer

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=write&unscoped_q=write">[search for examples]</a>

