# org.das2.qstream.FormatStreamHandlerWrites the stream based on the messages sent to it.  This overlaps with the SimpleStreamFormatter,
 but was needed to support streams.  The SimpleStreamFormatter took a QDataSet and formatted it.  This formats
 based on the callbacks.

 Note the library was poorly designed, and this is pretty simple because most of the hard work is buried within
 the StreamDescriptor.  StreamDescriptor should be simplified, and the code should be moved to here.
FormatStreamHandler( )


***
<a name="createStreamDescriptor"></a>
# createStreamDescriptor
createStreamDescriptor( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> asciiTypes, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> isBigEndian ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qstream/StreamDescriptor.html">org.das2.qstream.StreamDescriptor</a>

create a stream descriptor packet.  TODO: createPacketDescriptor.  See SerialStreamFormatter for examples of how this
 would be done.

### Parameters:
name - a String
<br>asciiTypes - a boolean
<br>isBigEndian - a boolean

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qstream/StreamDescriptor.html">org.das2.qstream.StreamDescriptor</a>


<a href="https://github.com/autoplot/dev/search?q=createStreamDescriptor&unscoped_q=createStreamDescriptor">[search for examples]</a>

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
<a name="setOutputStream"></a>
# setOutputStream
setOutputStream( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/OutputStream.html">java.io.OutputStream</a> outs ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
outs - a OutputStream

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setOutputStream&unscoped_q=setOutputStream">[search for examples]</a>

***
<a name="setWritableByteChannel"></a>
# setWritableByteChannel
setWritableByteChannel( <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/channels/WritableByteChannel.html">java.nio.channels.WritableByteChannel</a> outs ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
outs - a WritableByteChannel

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setWritableByteChannel&unscoped_q=setWritableByteChannel">[search for examples]</a>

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

