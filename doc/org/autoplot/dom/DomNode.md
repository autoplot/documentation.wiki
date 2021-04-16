# org.autoplot.dom.DomNodeAutoplot's state is stored in a tree of nodes, with Java types constraining to particular abstractions.  Each node
 can have children, and implements:<ul>
  <li> copy -- make a copy of this node and its children.
  <li> syncTo -- make this node look like another node.  (e.g. undo to old state). syncTo can also be told to exclude properties.
  <li> diffs -- show differences between this and another node.
 </ul>
 All nodes have the property "id" which must be unique within the tree.  Each node has properties of the following types:<ul>
  <li> String
  <li>  double
  <li>  boolean
  <li>  Datum
  <li>  DatumRange
  <li>  Color
  <li>  RenderType
  <li>  PlotSymbol
  <li>  PsymConnector
  <li>  Enum
  <li>  Connector
  <li>  LegendPosition
  <li>  AnchorPosition
</ul>
 Any DomNode can be saved and restored using SerializeUtil, which uses Java introspection to look at all the properties.

 Some nodes currently have the method "setXAutomatically" where X is a property.  This is currently used to indicate who is setting
 the property.  For example, PlotElement has setComponentAutomatically for use when a slice is set automatically by the application.
 This is handled specially in SerializeUtil
DomNode( )


***
<a name="PROP_ID"></a>
# PROP_ID



***
<a name="addPropertyChangeListener"></a>
# addPropertyChangeListener
addPropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> propertyName, <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
propertyName - a String
<br>listener - a PropertyChangeListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addPropertyChangeListener&unscoped_q=addPropertyChangeListener">[search for examples]</a>

addPropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="boundCount"></a>
# boundCount
boundCount(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

try and find the leaks caused by binding...

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>


<a href="https://github.com/autoplot/dev/search?q=boundCount&unscoped_q=boundCount">[search for examples]</a>

***
<a name="childNodes"></a>
# childNodes
childNodes(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

return any child nodes.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>


<a href="https://github.com/autoplot/dev/search?q=childNodes&unscoped_q=childNodes">[search for examples]</a>

***
<a name="copy"></a>
# copy
copy(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a>

returns a deep copy of the node.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a>


<a href="https://github.com/autoplot/dev/search?q=copy&unscoped_q=copy">[search for examples]</a>

***
<a name="diffs"></a>
# diffs
diffs( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a> that ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

return a list of the differences between this and another node.  The
 differences describe how to mutate that node to make it like this
 node.

### Parameters:
that - a DomNode

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>


<a href="https://github.com/autoplot/dev/search?q=diffs&unscoped_q=diffs">[search for examples]</a>

***
<a name="getId"></a>
# getId
getId(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getId&unscoped_q=getId">[search for examples]</a>

***
<a name="removePropertyChangeListener"></a>
# removePropertyChangeListener
removePropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> propertyName, <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
propertyName - a String
<br>listener - a PropertyChangeListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removePropertyChangeListener&unscoped_q=removePropertyChangeListener">[search for examples]</a>

removePropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="setId"></a>
# setId
setId( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
id - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setId&unscoped_q=setId">[search for examples]</a>

***
<a name="syncTo"></a>
# syncTo
syncTo( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a> n ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

bulk assignment of properties.  When the node's children differ, then a controller should be used
 to implement the sync.
 Syncing should include the node's ID.

### Parameters:
n - a DomNode

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=syncTo&unscoped_q=syncTo">[search for examples]</a>

syncTo( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a> n, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> exclude ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

