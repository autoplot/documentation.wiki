# org.autoplot.state.SerializeUtilUtility class for creating a Document from a DomNode.  Note that there is special
 handling for:<ul>
 <li>controller -- these nodes are dropped.
 <li>class -- this is noise from java.
 <li>*Automatically -- properties ending in "Automatically" are used to set another property.
 </ul>
 There may be other exceptional properties that are not documented here.
SerializeUtil( )


***
<a name="getDomElement"></a>
# getDomElement
getDomElement( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Document.html">org.w3c.dom.Document</a> document, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a> node, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/state/VapScheme.html">org.autoplot.state.VapScheme</a> scheme ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a>

Return the XML for the node.

### Parameters:
document - the document to which the node is added.
<br>node - the dom node (Application, Plot, PlotElement, etc.)
<br>scheme - the version of the vap that we are writing.  This identifies the scheme, but also provides names for nodes.

### Returns:
the Document (XML) element for the node.

<a href="https://github.com/autoplot/dev/search?q=getDomElement&unscoped_q=getDomElement">[search for examples]</a>

getDomElement( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Document.html">org.w3c.dom.Document</a> document, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a> node, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/state/VapScheme.html">org.autoplot.state.VapScheme</a> scheme, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> includeDefaults ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a><br>
***
<a name="getDomNode"></a>
# getDomNode
getDomNode( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a> element, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/state/VapScheme.html">org.autoplot.state.VapScheme</a> scheme ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a>

decode the DomNode from the document element.

### Parameters:
element - the DOM element
<br>scheme - the current version

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a>


<a href="https://github.com/autoplot/dev/search?q=getDomNode&unscoped_q=getDomNode">[search for examples]</a>

***
<a name="getElementForLeafNode"></a>
# getElementForLeafNode
getElementForLeafNode( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Document.html">org.w3c.dom.Document</a> document, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Class.html">java.lang.Class</a> propClass, Object value, Object defltValue ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a>

return the Element, or null if we can't handle it

### Parameters:
document - a Document
<br>propClass - a java.lang.Class
<br>value - a Object
<br>defltValue - a Object

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a>


<a href="https://github.com/autoplot/dev/search?q=getElementForLeafNode&unscoped_q=getElementForLeafNode">[search for examples]</a>

***
<a name="getLeafNode"></a>
# getLeafNode
getLeafNode( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a> element ) &rarr; Object



### Parameters:
element - a Element

### Returns:
java.lang.Object


<a href="https://github.com/autoplot/dev/search?q=getLeafNode&unscoped_q=getLeafNode">[search for examples]</a>

