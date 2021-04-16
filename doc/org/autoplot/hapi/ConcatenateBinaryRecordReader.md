# org.autoplot.hapi.ConcatenateBinaryRecordReaderconcatenates multiple readers so that they appear as one reader.
ConcatenateBinaryRecordReader( )


***
<a name="close"></a>
# close
close(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=close&unscoped_q=close">[search for examples]</a>

***
<a name="concatenateReader"></a>
# concatenateReader
concatenateReader( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/hapi/AbstractBinaryRecordReader.html">org.autoplot.hapi.AbstractBinaryRecordReader</a> r ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

add the reader to the readers, so that this reader will be used after the
 others are used.

### Parameters:
r - a AbstractBinaryRecordReader

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=concatenateReader&unscoped_q=concatenateReader">[search for examples]</a>

***
<a name="readRecord"></a>
# readRecord
readRecord( <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/ByteBuffer.html">java.nio.ByteBuffer</a> buf ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Parameters:
buf - a ByteBuffer

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=readRecord&unscoped_q=readRecord">[search for examples]</a>

