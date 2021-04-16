# org.das2.qstream.TransferTypeA transfer type is an encoding of a double on to the stream.  It must have a fixed length in bytes.
 Some are pure ASCII, and isAscii can be used to check this.
TransferType( )


***
<a name="allocate"></a>
# allocate
allocate( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> recordLengthBytes, <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/ByteOrder.html">java.nio.ByteOrder</a> byteOrder ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/ByteBuffer.html">java.nio.ByteBuffer</a>

convenient method which gently reminds that the ByteOrder needs to be
 specified with ByteBuffers.  ByteBuffers are created with big endian 
 turned on, but more often little endian is used.

### Parameters:
recordLengthBytes - a int
<br>byteOrder - a ByteOrder

### Returns:
the byte buffer with the order set.

<a href="https://github.com/autoplot/dev/search?q=allocate&unscoped_q=allocate">[search for examples]</a>

***
<a name="getForName"></a>
# getForName
getForName( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> ttype, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> properties ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qstream/TransferType.html">org.das2.qstream.TransferType</a>

returns a TranferType for the given name, or null if none is found.

### Parameters:
ttype - a String
<br>properties - map of dataset properties.  Introduced to pass in time Unit to AsciiTimeTransferType without unduly coupling codes.

### Returns:
returns a TranferType for the given name, or null if none is found.

<a href="https://github.com/autoplot/dev/search?q=getForName&unscoped_q=getForName">[search for examples]</a>

***
<a name="isAscii"></a>
# isAscii
isAscii(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the transfer type uses ASCII-encodings to represent data.
 It's assumed in this case that trailing whitespace can be modified for
 readability.

### Returns:
true if the type is ASCII-based.

<a href="https://github.com/autoplot/dev/search?q=isAscii&unscoped_q=isAscii">[search for examples]</a>

***
<a name="name"></a>
# name
name(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return a string identifying the TransferType.

### Returns:
the name

<a href="https://github.com/autoplot/dev/search?q=name&unscoped_q=name">[search for examples]</a>

***
<a name="read"></a>
# read
read( <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/ByteBuffer.html">java.nio.ByteBuffer</a> buffer ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

read the data from the buffer.  The implementations will increment the 
 buffer's position by sizeBytes.

### Parameters:
buffer - the container for the transfer type.

### Returns:
the value read

<a href="https://github.com/autoplot/dev/search?q=read&unscoped_q=read">[search for examples]</a>

***
<a name="sizeBytes"></a>
# sizeBytes
sizeBytes(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return the number of bytes used by the transfer type.

### Returns:
the size of the type in bytes.

<a href="https://github.com/autoplot/dev/search?q=sizeBytes&unscoped_q=sizeBytes">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

***
<a name="write"></a>
# write
write( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> d, <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/ByteBuffer.html">java.nio.ByteBuffer</a> buffer ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

write the data to the buffer.  The buffer's position should be incremented by sizeBytes.

### Parameters:
d - the value to write.
<br>buffer - the byte buffer positioned to receive sizeByte bytes.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=write&unscoped_q=write">[search for examples]</a>

