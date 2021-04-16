# org.autoplot.spase.DOMWalker
DOMWalker( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/traversal/TreeWalker.html">org.w3c.dom.traversal.TreeWalker</a> walker )
Create a TreeModel for the specified TreeWalker

DOMWalker( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Document.html">org.w3c.dom.Document</a> document )
Create a TreeModel for a TreeWalker that returns all nodes
 in the specified document

DOMWalker( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a> element )
Create a TreeModel for a TreeWalker that returns the specified 
 element and all of its descendant nodes.

***
<a name="getAttributes"></a>
# getAttributes
getAttributes( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Node.html">org.w3c.dom.Node</a> node ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>



### Parameters:
node - a Node

### Returns:
java.util.Map


<a href="https://github.com/autoplot/dev/search?q=getAttributes&unscoped_q=getAttributes">[search for examples]</a>

***
<a name="getChild"></a>
# getChild
getChild( Object parent, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index ) &rarr; Object



### Parameters:
parent - a Object
<br>index - a int

### Returns:
java.lang.Object


<a href="https://github.com/autoplot/dev/search?q=getChild&unscoped_q=getChild">[search for examples]</a>

***
<a name="getChildCount"></a>
# getChildCount
getChildCount( Object node ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Parameters:
node - a Object

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getChildCount&unscoped_q=getChildCount">[search for examples]</a>

***
<a name="getIndexOfChild"></a>
# getIndexOfChild
getIndexOfChild( Object parent, Object child ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Parameters:
parent - a Object
<br>child - a Object

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getIndexOfChild&unscoped_q=getIndexOfChild">[search for examples]</a>

***
<a name="getRoot"></a>
# getRoot
getRoot(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Node.html">org.w3c.dom.Node</a>



### Returns:
org.w3c.dom.Node


<a href="https://github.com/autoplot/dev/search?q=getRoot&unscoped_q=getRoot">[search for examples]</a>

***
<a name="main"></a>
# main
main( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> args ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

This main() method demonstrates the use of this class, the use of the
 Xerces DOM parser, and the creation of a DOM Level 2 TreeWalker object.

### Parameters:
args - a java.lang.String[]

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=main&unscoped_q=main">[search for examples]</a>

