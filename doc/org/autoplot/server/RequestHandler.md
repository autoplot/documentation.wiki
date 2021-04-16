# org.autoplot.server.RequestHandlerHandles requests coming in from the server.
 TODO: check against --script option in Autoplot.  JythonMain had a problem with imports.
RequestHandler( )


***
<a name="handleRequest"></a>
# handleRequest
handleRequest( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a> in, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/ApplicationModel.html">org.autoplot.ApplicationModel</a> model, <a href="https://docs.oracle.com/javase/9/docs/api/java/io/OutputStream.html">java.io.OutputStream</a> out, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/server/RequestListener.html">org.autoplot.server.RequestListener</a> rlistener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

process the python code in data.  
 return null or in the future the data to send back.

### Parameters:
in - a InputStream
<br>model - a ApplicationModel
<br>out - a OutputStream
<br>rlistener - the

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>


<a href="https://github.com/autoplot/dev/search?q=handleRequest&unscoped_q=handleRequest">[search for examples]</a>

