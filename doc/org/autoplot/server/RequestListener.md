# org.autoplot.server.RequestListener
RequestListener( )


***
<a name="PROP_READDATA"></a>
# PROP_READDATA



***
<a name="PROP_SOCKET"></a>
# PROP_SOCKET



***
<a name="PROP_PORT"></a>
# PROP_PORT



***
<a name="PROP_DATA"></a>
# PROP_DATA



***
<a name="PROP_LISTENING"></a>
# PROP_LISTENING



***
<a name="PROP_REQUESTCOUNT"></a>
# PROP_REQUESTCOUNT



***
<a name="addPropertyChangeListener"></a>
# addPropertyChangeListener
addPropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Add PropertyChangeListener.

### Parameters:
listener - a PropertyChangeListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addPropertyChangeListener&unscoped_q=addPropertyChangeListener">[search for examples]</a>

addPropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> propertyName, <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="getData"></a>
# getData
getData(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

Get the value of data

### Returns:
the value of data

<a href="https://github.com/autoplot/dev/search?q=getData&unscoped_q=getData">[search for examples]</a>

***
<a name="getOutputStream"></a>
# getOutputStream
getOutputStream(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/io/OutputStream.html">java.io.OutputStream</a>



### Returns:
java.io.OutputStream


<a href="https://github.com/autoplot/dev/search?q=getOutputStream&unscoped_q=getOutputStream">[search for examples]</a>

***
<a name="getPort"></a>
# getPort
getPort(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return the port being used.  Note if the port was zero, this
 will be assigned the port that was used.

### Returns:
the port being used.

<a href="https://github.com/autoplot/dev/search?q=getPort&unscoped_q=getPort">[search for examples]</a>

***
<a name="getRequestCount"></a>
# getRequestCount
getRequestCount(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getRequestCount&unscoped_q=getRequestCount">[search for examples]</a>

***
<a name="getSocket"></a>
# getSocket
getSocket(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/net/Socket.html">java.net.Socket</a>



### Returns:
java.net.Socket


<a href="https://github.com/autoplot/dev/search?q=getSocket&unscoped_q=getSocket">[search for examples]</a>

***
<a name="isListening"></a>
# isListening
isListening(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isListening&unscoped_q=isListening">[search for examples]</a>

***
<a name="isReadData"></a>
# isReadData
isReadData(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isReadData&unscoped_q=isReadData">[search for examples]</a>

***
<a name="removePropertyChangeListener"></a>
# removePropertyChangeListener
removePropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Remove PropertyChangeListener.

### Parameters:
listener - a PropertyChangeListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removePropertyChangeListener&unscoped_q=removePropertyChangeListener">[search for examples]</a>

removePropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> propertyName, <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="setData"></a>
# setData
setData( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> newdata ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Set the value of data

### Parameters:
newdata - new value of data

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setData&unscoped_q=setData">[search for examples]</a>

***
<a name="setListening"></a>
# setListening
setListening( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> newlistening ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
newlistening - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setListening&unscoped_q=setListening">[search for examples]</a>

***
<a name="setPort"></a>
# setPort
setPort( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> newport ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

this may be zero to request that a port be chosen, or non-zero
 for the port number.

### Parameters:
newport - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setPort&unscoped_q=setPort">[search for examples]</a>

***
<a name="setReadData"></a>
# setReadData
setReadData( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> newreadData ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
newreadData - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setReadData&unscoped_q=setReadData">[search for examples]</a>

***
<a name="setRequestCount"></a>
# setRequestCount
setRequestCount( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> newrequestCount ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
newrequestCount - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setRequestCount&unscoped_q=setRequestCount">[search for examples]</a>

***
<a name="setSocket"></a>
# setSocket
setSocket( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/Socket.html">java.net.Socket</a> newsocket ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
newsocket - a Socket

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setSocket&unscoped_q=setSocket">[search for examples]</a>

***
<a name="startListening"></a>
# startListening
startListening(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=startListening&unscoped_q=startListening">[search for examples]</a>

***
<a name="stopListening"></a>
# stopListening
stopListening(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=stopListening&unscoped_q=stopListening">[search for examples]</a>

