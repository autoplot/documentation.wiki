# org.autoplot.datasource.AbstractDataSourceFormatprovides getParam to extensions and the file part.
***
<a name="getBooleanParam"></a>
# getBooleanParam
getBooleanParam( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> deflt ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return the boolean parameter.  Note setUri must be called with
 the input URI.

### Parameters:
name - the parameter name.
<br>deflt - the default value should the parameter be missing or misformed.

### Returns:
the value

<a href="https://github.com/autoplot/dev/search?q=getBooleanParam&unscoped_q=getBooleanParam">[search for examples]</a>

***
<a name="getParam"></a>
# getParam
getParam( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> deflt ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the string parameter.  Note setUri must be called with
 the input URI.

### Parameters:
name - the parameter name.
<br>deflt - the default value should the parameter be missing.

### Returns:
the value

<a href="https://github.com/autoplot/dev/search?q=getParam&unscoped_q=getParam">[search for examples]</a>

***
<a name="getResourceURI"></a>
# getResourceURI
getResourceURI(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a>

return the URI (file part) of the

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a>


<a href="https://github.com/autoplot/dev/search?q=getResourceURI&unscoped_q=getResourceURI">[search for examples]</a>

***
<a name="maybeMkdirs"></a>
# maybeMkdirs
maybeMkdirs(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

If necessary attempt to create the folder which will contain the file, and
 throw an IOException if the folder cannot be created or written to.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=maybeMkdirs&unscoped_q=maybeMkdirs">[search for examples]</a>

***
<a name="streamData"></a>
# streamData
streamData( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> params, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Iterator.html">java.util.Iterator</a> data, <a href="https://docs.oracle.com/javase/9/docs/api/java/io/OutputStream.html">java.io.OutputStream</a> out ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the format also supports streaming where each record is
 formatted (roughly) as it is received, and there is a bound on the total 
 size needed for any request.

### Parameters:
params - a java.util.Map
<br>data - a java.util.Iterator
<br>out - a OutputStream

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>


<a href="https://github.com/autoplot/dev/search?q=streamData&unscoped_q=streamData">[search for examples]</a>

