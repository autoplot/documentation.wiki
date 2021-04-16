# org.das2.client.DasServerRepresents a remote Das 2.1 compliant server.  

 Use the create() method to instantiate new Das 2 server objects.  Each call to
 create() will only allocate a new server instance if no server matching the given URL
 has already been created.
***
<a name="authenticate"></a>
# authenticate
authenticate( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> user, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> passCrypt ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/client/Key.html">org.das2.client.Key</a>

Handles key based authentication

### Parameters:
user - a String
<br>passCrypt - a String

### Returns:
org.das2.client.Key


<a href="https://github.com/autoplot/dev/search?q=authenticate&unscoped_q=authenticate">[search for examples]</a>

***
<a name="changePassword"></a>
# <del>changePassword</del>
Deprecated: 
***
<a name="create"></a>
# create
create( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> url ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/client/DasServer.html">org.das2.client.DasServer</a>

Get a Das2 server instance.

### Parameters:
url - A Das2 resource URL.  Only the protocol, host, port and path information
            are used.  All other items, such as a GET query are ignored.

### Returns:
If a server matching the given url's protocol, host and path has already
 been created, that instance is returned, otherwise a new instance is created.

<a href="https://github.com/autoplot/dev/search?q=create&unscoped_q=create">[search for examples]</a>

***
<a name="createPlasmaWaveGroup"></a>
# createPlasmaWaveGroup
createPlasmaWaveGroup(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/client/DasServer.html">org.das2.client.DasServer</a>

return one DasServer to serve as an example.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/client/DasServer.html">org.das2.client.DasServer</a>


<a href="https://github.com/autoplot/dev/search?q=createPlasmaWaveGroup&unscoped_q=createPlasmaWaveGroup">[search for examples]</a>

***
<a name="getDataSetList"></a>
# getDataSetList
getDataSetList(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/tree/TreeModel.html">javax.swing.tree.TreeModel</a>



### Returns:
javax.swing.tree.TreeModel


<a href="https://github.com/autoplot/dev/search?q=getDataSetList&unscoped_q=getDataSetList">[search for examples]</a>

***
<a name="getDataSetListWithDiscovery"></a>
# getDataSetListWithDiscovery
getDataSetListWithDiscovery(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/tree/TreeModel.html">javax.swing.tree.TreeModel</a>



### Returns:
javax.swing.tree.TreeModel


<a href="https://github.com/autoplot/dev/search?q=getDataSetListWithDiscovery&unscoped_q=getDataSetListWithDiscovery">[search for examples]</a>

***
<a name="getHost"></a>
# getHost
getHost(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getHost&unscoped_q=getHost">[search for examples]</a>

***
<a name="getKey"></a>
# getKey
getKey( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> resource ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/client/Key.html">org.das2.client.Key</a>



### Parameters:
resource - a String

### Returns:
org.das2.client.Key


<a href="https://github.com/autoplot/dev/search?q=getKey&unscoped_q=getKey">[search for examples]</a>

***
<a name="getLogo"></a>
# getLogo
getLogo(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/ImageIcon.html">javax.swing.ImageIcon</a>



### Returns:
javax.swing.ImageIcon


<a href="https://github.com/autoplot/dev/search?q=getLogo&unscoped_q=getLogo">[search for examples]</a>

***
<a name="getName"></a>
# getName
getName(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

Query the remote DasServer for it's id string.
 For Das 2.1 servers this is handled by sending the GET query ?server=id.

### Returns:
A string containing the id, or the empty string if the query failed

<a href="https://github.com/autoplot/dev/search?q=getName&unscoped_q=getName">[search for examples]</a>

***
<a name="getPath"></a>
# getPath
getPath(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getPath&unscoped_q=getPath">[search for examples]</a>

***
<a name="getPort"></a>
# getPort
getPort(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getPort&unscoped_q=getPort">[search for examples]</a>

***
<a name="getProto"></a>
# getProto
getProto(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getProto&unscoped_q=getProto">[search for examples]</a>

***
<a name="getStandardDataStreamSource"></a>
# getStandardDataStreamSource
getStandardDataStreamSource( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> url ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/client/StandardDataStreamSource.html">org.das2.client.StandardDataStreamSource</a>



### Parameters:
url - a URL

### Returns:
org.das2.client.StandardDataStreamSource


<a href="https://github.com/autoplot/dev/search?q=getStandardDataStreamSource&unscoped_q=getStandardDataStreamSource">[search for examples]</a>

***
<a name="getStreamDescriptor"></a>
# getStreamDescriptor
getStreamDescriptor( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> dataSetID ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/stream/StreamDescriptor.html">org.das2.stream.StreamDescriptor</a>



### Parameters:
dataSetID - a URL

### Returns:
org.das2.stream.StreamDescriptor


<a href="https://github.com/autoplot/dev/search?q=getStreamDescriptor&unscoped_q=getStreamDescriptor">[search for examples]</a>

***
<a name="getURL"></a>
# getURL
getURL(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

Provide the Das2 Server location.  
 Note that more than one Das2 server may be present on a single host web-site.

### Returns:
A URL string containing protocol, host and path information.

<a href="https://github.com/autoplot/dev/search?q=getURL&unscoped_q=getURL">[search for examples]</a>

getURL( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> formData ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a><br>
***
<a name="groups"></a>
# <del>groups</del>
Deprecated: this is not used.
***
<a name="readServerResponse"></a>
# <del>readServerResponse</del>
Deprecated: 
***
<a name="setKey"></a>
# setKey
setKey( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/client/Key.html">org.das2.client.Key</a> key ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
key - a Key

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setKey&unscoped_q=setKey">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

