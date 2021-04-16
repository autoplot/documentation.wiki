# org.das2.stream.StreamTool
***
<a name="advanceTo"></a>
# advanceTo
advanceTo( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a> in, <a href="https://docs.oracle.com/javase/9/docs/api/byte.html">byte</a> delim ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/byte.html">byte</a>



### Parameters:
in - a InputStream
<br>delim - a byte[]

### Returns:
byte[]


<a href="https://github.com/autoplot/dev/search?q=advanceTo&unscoped_q=advanceTo">[search for examples]</a>

***
<a name="formatHeader"></a>
# formatHeader
formatHeader( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Document.html">org.w3c.dom.Document</a> document, <a href="https://docs.oracle.com/javase/9/docs/api/java/io/Writer.html">java.io.Writer</a> writer ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
document - a Document
<br>writer - a Writer

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=formatHeader&unscoped_q=formatHeader">[search for examples]</a>

***
<a name="processPropertiesElement"></a>
# processPropertiesElement
processPropertiesElement( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a> element ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>



### Parameters:
element - a Element

### Returns:
java.util.Map


<a href="https://github.com/autoplot/dev/search?q=processPropertiesElement&unscoped_q=processPropertiesElement">[search for examples]</a>

***
<a name="processPropertiesMap"></a>
# processPropertiesMap
processPropertiesMap( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Document.html">org.w3c.dom.Document</a> document, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> properties ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a>



### Parameters:
document - a Document
<br>properties - a java.util.Map

### Returns:
org.w3c.dom.Element


<a href="https://github.com/autoplot/dev/search?q=processPropertiesMap&unscoped_q=processPropertiesMap">[search for examples]</a>

***
<a name="readStream"></a>
# readStream
readStream( <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/channels/ReadableByteChannel.html">java.nio.channels.ReadableByteChannel</a> stream, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/stream/StreamHandler.html">org.das2.stream.StreamHandler</a> handler ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
stream - a ReadableByteChannel
<br>handler - a StreamHandler

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=readStream&unscoped_q=readStream">[search for examples]</a>

***
<a name="readXML"></a>
# readXML
readXML( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/PushbackInputStream.html">java.io.PushbackInputStream</a> in ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/byte.html">byte</a>

Read off XML data from the InputStream up to the termination of the XML.
 XML data is returned in a byte array.  The InputStream is left just
 following the XML terminator.  Processing is done with as little interpretation
 as possible, so invalid XML will cause problems with little feedback about
 what's wrong.

### Parameters:
in - a PushbackInputStream

### Returns:
byte[]


<a href="https://github.com/autoplot/dev/search?q=readXML&unscoped_q=readXML">[search for examples]</a>

readXML( <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/ByteBuffer.html">java.nio.ByteBuffer</a> input ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/ByteBuffer.html">java.nio.ByteBuffer</a><br>
