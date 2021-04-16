# org.das2.util.ByteBufferInputStreamAn input stream that wraps an NIO ByteBuffer.  Reading from this stream
 will update the ByteBuffers position.  Calling mark() on this input stream
 will set the mark on the underlying buffer.
ByteBufferInputStream( <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/ByteBuffer.html">java.nio.ByteBuffer</a> buffer )
Creates a new instance of ByteBufferInputStream

***
<a name="available"></a>
# available
available(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=available&unscoped_q=available">[search for examples]</a>

***
<a name="close"></a>
# close
close(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=close&unscoped_q=close">[search for examples]</a>

***
<a name="getByteBuffer"></a>
# getByteBuffer
getByteBuffer(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/ByteBuffer.html">java.nio.ByteBuffer</a>



### Returns:
java.nio.ByteBuffer


<a href="https://github.com/autoplot/dev/search?q=getByteBuffer&unscoped_q=getByteBuffer">[search for examples]</a>

***
<a name="mark"></a>
# mark
mark( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> readlimit ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
readlimit - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=mark&unscoped_q=mark">[search for examples]</a>

***
<a name="markSupported"></a>
# markSupported
markSupported(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=markSupported&unscoped_q=markSupported">[search for examples]</a>

***
<a name="read"></a>
# read
read(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=read&unscoped_q=read">[search for examples]</a>

read( <a href="https://docs.oracle.com/javase/9/docs/api/byte.html">byte</a> b ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
read( <a href="https://docs.oracle.com/javase/9/docs/api/byte.html">byte</a> b, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> off, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
***
<a name="reset"></a>
# reset
reset(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=reset&unscoped_q=reset">[search for examples]</a>

***
<a name="skip"></a>
# skip
skip( <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a> n ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a>



### Parameters:
n - a long

### Returns:
long


<a href="https://github.com/autoplot/dev/search?q=skip&unscoped_q=skip">[search for examples]</a>

