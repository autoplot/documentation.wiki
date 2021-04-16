# org.das2.stream.StreamDescriptorRepresents the global properties of the stream, that are accessible to
 datasets within.
StreamDescriptor( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a> element )
Creates a new instance of StreamProperties

StreamDescriptor( )


***
<a name="addYMulti"></a>
# addYMulti
addYMulti( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/stream/StreamScalarDescriptor.html">org.das2.stream.StreamScalarDescriptor</a> y ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
y - a StreamScalarDescriptor

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addYMulti&unscoped_q=addYMulti">[search for examples]</a>

***
<a name="addYScan"></a>
# addYScan
addYScan( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/stream/StreamYScanDescriptor.html">org.das2.stream.StreamYScanDescriptor</a> y ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
y - a StreamYScanDescriptor

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addYScan&unscoped_q=addYScan">[search for examples]</a>

***
<a name="clone"></a>
# clone
clone(  ) &rarr; Object



### Returns:
java.lang.Object


<a href="https://github.com/autoplot/dev/search?q=clone&unscoped_q=clone">[search for examples]</a>

***
<a name="createHeader"></a>
# createHeader
createHeader( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Document.html">org.w3c.dom.Document</a> document ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Parameters:
document - a Document

### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=createHeader&unscoped_q=createHeader">[search for examples]</a>

***
<a name="createLegacyDescriptor"></a>
# createLegacyDescriptor
createLegacyDescriptor( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/BufferedReader.html">java.io.BufferedReader</a> in ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/stream/StreamDescriptor.html">org.das2.stream.StreamDescriptor</a>



### Parameters:
in - a BufferedReader

### Returns:
org.das2.stream.StreamDescriptor


<a href="https://github.com/autoplot/dev/search?q=createLegacyDescriptor&unscoped_q=createLegacyDescriptor">[search for examples]</a>

***
<a name="getCompression"></a>
# getCompression
getCompression(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

Getter for property compression.

### Returns:
Value of property compression.

<a href="https://github.com/autoplot/dev/search?q=getCompression&unscoped_q=getCompression">[search for examples]</a>

***
<a name="getDOMElement"></a>
# getDOMElement
getDOMElement( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Document.html">org.w3c.dom.Document</a> document ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a>



### Parameters:
document - a Document

### Returns:
org.w3c.dom.Element


<a href="https://github.com/autoplot/dev/search?q=getDOMElement&unscoped_q=getDOMElement">[search for examples]</a>

***
<a name="getProperties"></a>
# getProperties
getProperties(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>



### Returns:
java.util.Map


<a href="https://github.com/autoplot/dev/search?q=getProperties&unscoped_q=getProperties">[search for examples]</a>

***
<a name="getProperty"></a>
# getProperty
getProperty( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; Object



### Parameters:
name - a String

### Returns:
java.lang.Object


<a href="https://github.com/autoplot/dev/search?q=getProperty&unscoped_q=getProperty">[search for examples]</a>

***
<a name="getSizeBytes"></a>
# getSizeBytes
getSizeBytes(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getSizeBytes&unscoped_q=getSizeBytes">[search for examples]</a>

***
<a name="getXDescriptor"></a>
# getXDescriptor
getXDescriptor(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/stream/StreamXDescriptor.html">org.das2.stream.StreamXDescriptor</a>



### Returns:
org.das2.stream.StreamXDescriptor


<a href="https://github.com/autoplot/dev/search?q=getXDescriptor&unscoped_q=getXDescriptor">[search for examples]</a>

***
<a name="getYDescriptors"></a>
# getYDescriptors
getYDescriptors(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>



### Returns:
java.util.List


<a href="https://github.com/autoplot/dev/search?q=getYDescriptors&unscoped_q=getYDescriptors">[search for examples]</a>

***
<a name="parseHeader"></a>
# parseHeader
parseHeader( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/Reader.html">java.io.Reader</a> header ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Document.html">org.w3c.dom.Document</a>



### Parameters:
header - a Reader

### Returns:
org.w3c.dom.Document


<a href="https://github.com/autoplot/dev/search?q=parseHeader&unscoped_q=parseHeader">[search for examples]</a>

***
<a name="read"></a>
# read
read( <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/ByteBuffer.html">java.nio.ByteBuffer</a> input ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/DatumVector.html">org.das2.datum.DatumVector</a>



### Parameters:
input - a ByteBuffer

### Returns:
org.das2.datum.DatumVector


<a href="https://github.com/autoplot/dev/search?q=read&unscoped_q=read">[search for examples]</a>

***
<a name="setCompression"></a>
# setCompression
setCompression( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> compression ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property compression.

### Parameters:
compression - New value of property compression.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setCompression&unscoped_q=setCompression">[search for examples]</a>

***
<a name="setProperty"></a>
# setProperty
setProperty( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, Object value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
name - a String
<br>value - a Object

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setProperty&unscoped_q=setProperty">[search for examples]</a>

***
<a name="setXDescriptor"></a>
# setXDescriptor
setXDescriptor( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/stream/StreamXDescriptor.html">org.das2.stream.StreamXDescriptor</a> x ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
x - a StreamXDescriptor

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setXDescriptor&unscoped_q=setXDescriptor">[search for examples]</a>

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
write( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/DatumVector.html">org.das2.datum.DatumVector</a> input, <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/ByteBuffer.html">java.nio.ByteBuffer</a> output ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
input - a DatumVector
<br>output - a ByteBuffer

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=write&unscoped_q=write">[search for examples]</a>

