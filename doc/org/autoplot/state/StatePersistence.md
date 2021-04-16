# org.autoplot.state.StatePersistenceClass for serializing and deserializing application configuration.
***
<a name="currentScheme"></a>
# currentScheme
currentScheme(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/state/AbstractVapScheme.html">org.autoplot.state.AbstractVapScheme</a>

return the current DOM version, describing the scheme of the DOM.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/state/AbstractVapScheme.html">org.autoplot.state.AbstractVapScheme</a>


<a href="https://github.com/autoplot/dev/search?q=currentScheme&unscoped_q=currentScheme">[search for examples]</a>

***
<a name="getChildElement"></a>
# getChildElement
getChildElement( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> tagName ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a>

return the first child, if any, with the given tag name.

### Parameters:
parent - the node of the tree.
<br>tagName - the node to look for.

### Returns:
return the child or null if no such child exists.

<a href="https://github.com/autoplot/dev/search?q=getChildElement&unscoped_q=getChildElement">[search for examples]</a>

***
<a name="restoreState"></a>
# restoreState
restoreState( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> f ) &rarr; Object

restore the XML file, possibly promoting it.

### Parameters:
f - the xml vap file.

### Returns:
the dom object.

<a href="https://github.com/autoplot/dev/search?q=restoreState&unscoped_q=restoreState">[search for examples]</a>

restoreState( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a> in, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/LinkedHashMap.html">java.util.LinkedHashMap</a> deltas ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a><br>
restoreState( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a> in ) &rarr; Object<br>
***
<a name="saveState"></a>
# saveState
saveState( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> f, Object state ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
f - a File
<br>state - a Object

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=saveState&unscoped_q=saveState">[search for examples]</a>

saveState( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> f, Object state, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> sscheme ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
saveState( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/OutputStream.html">java.io.OutputStream</a> out, Object state, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> sscheme ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="writeDocument"></a>
# writeDocument
writeDocument( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/OutputStream.html">java.io.OutputStream</a> out, <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Document.html">org.w3c.dom.Document</a> document ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

write the document out to the file, hiding the details of the serializer.

### Parameters:
out - outputStream
<br>document - XML document object

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=writeDocument&unscoped_q=writeDocument">[search for examples]</a>

writeDocument( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> f, <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Document.html">org.w3c.dom.Document</a> document ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
