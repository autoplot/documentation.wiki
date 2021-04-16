# org.autoplot.spase.DOMTreeWalkerTreeModelThis class implements the Swing TreeModel interface so that the DOM tree
 returned by a TreeWalker can be displayed in a JTree component.
DOMTreeWalkerTreeModel( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/traversal/TreeWalker.html">org.w3c.dom.traversal.TreeWalker</a> walker )
Create a TreeModel for the specified TreeWalker

DOMTreeWalkerTreeModel( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Document.html">org.w3c.dom.Document</a> document )
Create a TreeModel for a TreeWalker that returns all nodes
 in the specified document

DOMTreeWalkerTreeModel( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a> element )
Create a TreeModel for a TreeWalker that returns the specified 
 element and all of its descendant nodes.

***
<a name="addTreeModelListener"></a>
# addTreeModelListener
addTreeModelListener( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/event/TreeModelListener.html">javax.swing.event.TreeModelListener</a> l ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
l - a TreeModelListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addTreeModelListener&unscoped_q=addTreeModelListener">[search for examples]</a>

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
getRoot(  ) &rarr; Object



### Returns:
java.lang.Object


<a href="https://github.com/autoplot/dev/search?q=getRoot&unscoped_q=getRoot">[search for examples]</a>

***
<a name="isLeaf"></a>
# isLeaf
isLeaf( Object node ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
node - a Object

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isLeaf&unscoped_q=isLeaf">[search for examples]</a>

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

***
<a name="removeTreeModelListener"></a>
# removeTreeModelListener
removeTreeModelListener( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/event/TreeModelListener.html">javax.swing.event.TreeModelListener</a> l ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
l - a TreeModelListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removeTreeModelListener&unscoped_q=removeTreeModelListener">[search for examples]</a>

***
<a name="valueForPathChanged"></a>
# valueForPathChanged
valueForPathChanged( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/tree/TreePath.html">javax.swing.tree.TreePath</a> path, Object newvalue ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
path - a TreePath
<br>newvalue - a Object

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=valueForPathChanged&unscoped_q=valueForPathChanged">[search for examples]</a>

