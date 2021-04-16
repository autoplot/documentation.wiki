# org.das2.qstream.PacketDescriptor
***
<a name="addPlane"></a>
# addPlane
addPlane( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qstream/PlaneDescriptor.html">org.das2.qstream.PlaneDescriptor</a> planeDescriptor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
planeDescriptor - a PlaneDescriptor

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addPlane&unscoped_q=addPlane">[search for examples]</a>

***
<a name="clone"></a>
# clone
clone(  ) &rarr; Object



### Returns:
java.lang.Object


<a href="https://github.com/autoplot/dev/search?q=clone&unscoped_q=clone">[search for examples]</a>

***
<a name="getDomElement"></a>
# getDomElement
getDomElement(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a>



### Returns:
org.w3c.dom.Element


<a href="https://github.com/autoplot/dev/search?q=getDomElement&unscoped_q=getDomElement">[search for examples]</a>

***
<a name="getPacketId"></a>
# getPacketId
getPacketId(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return the packet ID, which is a number from 1-99.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>


<a href="https://github.com/autoplot/dev/search?q=getPacketId&unscoped_q=getPacketId">[search for examples]</a>

***
<a name="getPlanes"></a>
# getPlanes
getPlanes(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

return the list of planes in an unmodifiable list.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>


<a href="https://github.com/autoplot/dev/search?q=getPlanes&unscoped_q=getPlanes">[search for examples]</a>

***
<a name="isStream"></a>
# isStream
isStream(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

If true, then slices of the dataset fill each packet.

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isStream&unscoped_q=isStream">[search for examples]</a>

***
<a name="setDomElement"></a>
# setDomElement
setDomElement( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a> packetElement ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
packetElement - a Element

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDomElement&unscoped_q=setDomElement">[search for examples]</a>

***
<a name="setPacketId"></a>
# setPacketId
setPacketId( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> packetId ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

keep track of the packet ID, which is a number from 1-99.

### Parameters:
packetId - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setPacketId&unscoped_q=setPacketId">[search for examples]</a>

***
<a name="setStream"></a>
# setStream
setStream( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> stream ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
stream - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setStream&unscoped_q=setStream">[search for examples]</a>

***
<a name="setStreamRank"></a>
# setStreamRank
setStreamRank( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> streamRank ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

number of dimensions being streamed.  Zero means all the data is
 found in the first packet (no streaming).  One means a qube is being
 streamed.  Two means a this packet is one qube of a higher rank dataset.

### Parameters:
streamRank - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setStreamRank&unscoped_q=setStreamRank">[search for examples]</a>

***
<a name="sizeBytes"></a>
# sizeBytes
sizeBytes(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

calculate the number of bytes in each packet.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>


<a href="https://github.com/autoplot/dev/search?q=sizeBytes&unscoped_q=sizeBytes">[search for examples]</a>

***
<a name="streamRank"></a>
# streamRank
streamRank(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=streamRank&unscoped_q=streamRank">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

