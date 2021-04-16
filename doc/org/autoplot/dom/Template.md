# org.autoplot.dom.TemplateTemplate for making new nodes.  There's a lot to get right when 
 changing the dom, and this should help.  
 Make sure the node is mutable.  I added properties to the Connector
 and this was tricky because before it was not mutable.
Template( )


***
<a name="PROP_CONTROLLER"></a>
# PROP_CONTROLLER



***
<a name="copy"></a>
# copy
copy(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a>



### Returns:
org.autoplot.dom.DomNode


<a href="https://github.com/autoplot/dev/search?q=copy&unscoped_q=copy">[search for examples]</a>

***
<a name="diffs"></a>
# diffs
diffs( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a> node ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>



### Parameters:
node - a DomNode

### Returns:
java.util.List


<a href="https://github.com/autoplot/dev/search?q=diffs&unscoped_q=diffs">[search for examples]</a>

***
<a name="getController"></a>
# getController
getController(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/CanvasController.html">org.autoplot.dom.CanvasController</a>



### Returns:
org.autoplot.dom.CanvasController


<a href="https://github.com/autoplot/dev/search?q=getController&unscoped_q=getController">[search for examples]</a>

***
<a name="syncTo"></a>
# syncTo
syncTo( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a> n ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
n - a DomNode

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=syncTo&unscoped_q=syncTo">[search for examples]</a>

syncTo( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a> n, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> exclude ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
