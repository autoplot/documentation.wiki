# org.das2.stream.PacketDescriptorRepresents the global properties of the stream, that are accessible to
 datasets within.
PacketDescriptor( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a> element )
creates a new PacketDescriptor

PacketDescriptor( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> id, <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a> element )
creates a new PacketDescriptor

PacketDescriptor( )


***
<a name="addYDescriptor"></a>
# addYDescriptor
addYDescriptor( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/stream/SkeletonDescriptor.html">org.das2.stream.SkeletonDescriptor</a> y ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
y - a SkeletonDescriptor

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addYDescriptor&unscoped_q=addYDescriptor">[search for examples]</a>

***
<a name="clone"></a>
# clone
clone(  ) &rarr; Object



### Returns:
java.lang.Object


<a href="https://github.com/autoplot/dev/search?q=clone&unscoped_q=clone">[search for examples]</a>

***
<a name="createLegacyPacketDescriptor"></a>
# createLegacyPacketDescriptor
createLegacyPacketDescriptor( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> dsdf ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/stream/PacketDescriptor.html">org.das2.stream.PacketDescriptor</a>



### Parameters:
dsdf - a java.util.Map

### Returns:
org.das2.stream.PacketDescriptor


<a href="https://github.com/autoplot/dev/search?q=createLegacyPacketDescriptor&unscoped_q=createLegacyPacketDescriptor">[search for examples]</a>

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
<a name="getId"></a>
# getId
getId(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return the ID associated with this packet type, or -99 if no id
 has been assigned.

### Returns:
the id or -99

<a href="https://github.com/autoplot/dev/search?q=getId&unscoped_q=getId">[search for examples]</a>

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
<a name="getYCount"></a>
# getYCount
getYCount(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getYCount&unscoped_q=getYCount">[search for examples]</a>

***
<a name="getYDescriptor"></a>
# getYDescriptor
getYDescriptor( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/stream/SkeletonDescriptor.html">org.das2.stream.SkeletonDescriptor</a>



### Parameters:
index - a int

### Returns:
org.das2.stream.SkeletonDescriptor


<a href="https://github.com/autoplot/dev/search?q=getYDescriptor&unscoped_q=getYDescriptor">[search for examples]</a>

***
<a name="getYDescriptors"></a>
# getYDescriptors
getYDescriptors(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

Returns a List of SkeletonDescriptor instances that represent the y
 planes in a packet.  The List is unmodifiable and will throw an exception
 if any attempt is made to alter the list.  The contents of the list will
 not be updated if a yDescriptor is added to this packet descriptor.

### Returns:
a List of y planes

<a href="https://github.com/autoplot/dev/search?q=getYDescriptors&unscoped_q=getYDescriptors">[search for examples]</a>

***
<a name="read"></a>
# read
read( <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/ByteBuffer.html">java.nio.ByteBuffer</a> input ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/DatumVector.html">org.das2.datum.DatumVector</a>



### Parameters:
input - a ByteBuffer

### Returns:
org.das2.datum.DatumVector[]


<a href="https://github.com/autoplot/dev/search?q=read&unscoped_q=read">[search for examples]</a>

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
write( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> xTag, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/DatumVector.html">org.das2.datum.DatumVector</a> vectors, <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/ByteBuffer.html">java.nio.ByteBuffer</a> output ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
xTag - a Datum
<br>vectors - a org.das2.datum.DatumVector[]
<br>output - a ByteBuffer

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=write&unscoped_q=write">[search for examples]</a>

