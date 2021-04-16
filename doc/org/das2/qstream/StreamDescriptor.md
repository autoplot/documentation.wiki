# org.das2.qstream.StreamDescriptorDescription of the Stream, and manages resources for the stream.
StreamDescriptor( <a href="https://docs.oracle.com/javase/9/docs/api/javax/xml/parsers/DocumentBuilderFactory.html">javax.xml.parsers.DocumentBuilderFactory</a> factory )


***
<a name="addDescriptor"></a>
# addDescriptor
addDescriptor( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qstream/Descriptor.html">org.das2.qstream.Descriptor</a> pd ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

add the descriptor to the stream, manually assigning it an id

### Parameters:
pd - a Descriptor

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addDescriptor&unscoped_q=addDescriptor">[search for examples]</a>

addDescriptor( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qstream/Descriptor.html">org.das2.qstream.Descriptor</a> pd, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> descriptorId ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="descriptorId"></a>
# descriptorId
descriptorId( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qstream/Descriptor.html">org.das2.qstream.Descriptor</a> pd ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

get the id for the descriptor.  Note packetDescriptors contain the id, 
 but this is not used.

### Parameters:
pd - the packet descriptor.

### Returns:
the id

<a href="https://github.com/autoplot/dev/search?q=descriptorId&unscoped_q=descriptorId">[search for examples]</a>

***
<a name="getByteOrder"></a>
# getByteOrder
getByteOrder(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/ByteOrder.html">java.nio.ByteOrder</a>



### Returns:
java.nio.ByteOrder


<a href="https://github.com/autoplot/dev/search?q=getByteOrder&unscoped_q=getByteOrder">[search for examples]</a>

***
<a name="getDomElement"></a>
# getDomElement
getDomElement(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a>



### Returns:
org.w3c.dom.Element


<a href="https://github.com/autoplot/dev/search?q=getDomElement&unscoped_q=getDomElement">[search for examples]</a>

***
<a name="hasDescriptor"></a>
# hasDescriptor
hasDescriptor( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qstream/Descriptor.html">org.das2.qstream.Descriptor</a> pd0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> descriptorId ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

If a second PacketDescriptor contains the same descriptor information, then the PacketDescriptor can be
 dropped.  This was introduced when two daily streams appended did not create a valid stream.
 
 It has the descriptor if:
 * the number is the same
 * the planes within are the same ids.

### Parameters:
pd0 - a Descriptor
<br>descriptorId - a int

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>


<a href="https://github.com/autoplot/dev/search?q=hasDescriptor&unscoped_q=hasDescriptor">[search for examples]</a>

***
<a name="isAsciiTypes"></a>
# isAsciiTypes
isAsciiTypes(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isAsciiTypes&unscoped_q=isAsciiTypes">[search for examples]</a>

***
<a name="newDocument"></a>
# newDocument
newDocument( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qstream/Descriptor.html">org.das2.qstream.Descriptor</a> descriptor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Document.html">org.w3c.dom.Document</a>

get the XML document that will contain the descriptor.  Note that
 a QStream will have many XML documents, one for each descriptor.  This
 keeps track of the documents for each descriptor.

### Parameters:
descriptor - the descriptor

### Returns:
the Document, which will have elements added to it.

<a href="https://github.com/autoplot/dev/search?q=newDocument&unscoped_q=newDocument">[search for examples]</a>

***
<a name="retireDescriptor"></a>
# retireDescriptor
retireDescriptor( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qstream/Descriptor.html">org.das2.qstream.Descriptor</a> pd ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

indicate that no more packets will be sent with this descriptor.
 This will free up the number so it can be reused.

### Parameters:
pd - the descriptor.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=retireDescriptor&unscoped_q=retireDescriptor">[search for examples]</a>

***
<a name="send"></a>
# send
send( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qstream/Descriptor.html">org.das2.qstream.Descriptor</a> pd, <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/channels/WritableByteChannel.html">java.nio.channels.WritableByteChannel</a> out ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
pd - a Descriptor
<br>out - a WritableByteChannel

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=send&unscoped_q=send">[search for examples]</a>

***
<a name="setAsciiTypes"></a>
# setAsciiTypes
setAsciiTypes( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> asciiTypes ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
asciiTypes - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setAsciiTypes&unscoped_q=setAsciiTypes">[search for examples]</a>

***
<a name="setByteOrder"></a>
# setByteOrder
setByteOrder( <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/ByteOrder.html">java.nio.ByteOrder</a> byteOrder ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
byteOrder - a ByteOrder

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setByteOrder&unscoped_q=setByteOrder">[search for examples]</a>

***
<a name="setDomElement"></a>
# setDomElement
setDomElement( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a> element ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
element - a Element

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDomElement&unscoped_q=setDomElement">[search for examples]</a>

