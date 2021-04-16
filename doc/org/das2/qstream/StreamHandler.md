# org.das2.qstream.StreamHandlerThis describes an object that is able to receive a stream from StreamTool.readStream, which breaks the stream up
 into descriptors and packets.  This was copied from das2's das2stream library to create QStream, which is to replace it.
 See http://das2.org/wiki/index.php/Das2/QStreams
***
<a name="packet"></a>
# packet
packet( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qstream/PacketDescriptor.html">org.das2.qstream.PacketDescriptor</a> pd, <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/ByteBuffer.html">java.nio.ByteBuffer</a> data ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

receive a data packet from the stream.  The packet descriptor is used to describe the packet contents,
 and the ByteBuffer contains the bytes.  The byte buffer will have its position at the beginning of the data, and the limit
 will be the end of the data.  Note for filters, the buffer must be reset!

### Parameters:
pd - PacketDescriptor describing the data.
<br>data - ByteBuffer containing the data.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=packet&unscoped_q=packet">[search for examples]</a>

***
<a name="packetDescriptor"></a>
# packetDescriptor
packetDescriptor( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qstream/PacketDescriptor.html">org.das2.qstream.PacketDescriptor</a> pd ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

description of a new packet type. This packetDescriptor will also be sent as packets of data are received.

### Parameters:
pd - a PacketDescriptor

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=packetDescriptor&unscoped_q=packetDescriptor">[search for examples]</a>

***
<a name="streamClosed"></a>
# streamClosed
streamClosed( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qstream/StreamDescriptor.html">org.das2.qstream.StreamDescriptor</a> sd ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

indicates the stream end is encountered.

### Parameters:
sd - a StreamDescriptor

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=streamClosed&unscoped_q=streamClosed">[search for examples]</a>

***
<a name="streamComment"></a>
# streamComment
streamComment( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qstream/StreamComment.html">org.das2.qstream.StreamComment</a> sd ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

comments on the stream.

### Parameters:
sd - a StreamComment

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=streamComment&unscoped_q=streamComment">[search for examples]</a>

***
<a name="streamDescriptor"></a>
# streamDescriptor
streamDescriptor( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qstream/StreamDescriptor.html">org.das2.qstream.StreamDescriptor</a> sd ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

initial description of the stream.  This contains global properties of the stream.
 TODO: should codes expect only one of these?  I think most probably do, but the spec says we should be able to pick up
 in the middle, implying that steamDescriptors may be resent.

### Parameters:
sd - a StreamDescriptor

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=streamDescriptor&unscoped_q=streamDescriptor">[search for examples]</a>

***
<a name="streamException"></a>
# streamException
streamException( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qstream/StreamException.html">org.das2.qstream.StreamException</a> se ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

This is used to indicate an exception occurred in the source.

### Parameters:
se - a StreamException

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=streamException&unscoped_q=streamException">[search for examples]</a>

