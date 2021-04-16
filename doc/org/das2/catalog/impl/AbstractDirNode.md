# org.das2.catalog.impl.AbstractDirNodeAll nodes which have child catalog nodes should inherit from this package
 private class.
 
 In addition to the 3-phase construction interface, this abstract class adds the
 ability to have sub-nodes, which is provided via the resolve() and nearest() 
 functions.
 
 The two main data members intended for inheritance are dSubNodes and sSep.
 If derived classes use this sub-node list and fill in their separator string
 the sub-node resolution can be handled by this class with out overriding 
 resolve() and nearest().
***
<a name="childPath"></a>
# childPath
childPath( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/catalog/DasNode.html">org.das2.catalog.DasNode</a> child ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Parameters:
child - a DasNode

### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=childPath&unscoped_q=childPath">[search for examples]</a>

***
<a name="get"></a>
# get
get( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> sChildId ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/catalog/DasNode.html">org.das2.catalog.DasNode</a>



### Parameters:
sChildId - a String

### Returns:
org.das2.catalog.DasNode


<a href="https://github.com/autoplot/dev/search?q=get&unscoped_q=get">[search for examples]</a>

***
<a name="list"></a>
# list
list(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String[]


<a href="https://github.com/autoplot/dev/search?q=list&unscoped_q=list">[search for examples]</a>

***
<a name="nearest"></a>
# nearest
nearest( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> sSubPath, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/catalog/DasNode.html">org.das2.catalog.DasNode</a>



### Parameters:
sSubPath - a String
<br>mon - a ProgressMonitor

### Returns:
org.das2.catalog.DasNode


<a href="https://github.com/autoplot/dev/search?q=nearest&unscoped_q=nearest">[search for examples]</a>

***
<a name="pathSeparator"></a>
# pathSeparator
pathSeparator( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Parameters:
mon - a ProgressMonitor

### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=pathSeparator&unscoped_q=pathSeparator">[search for examples]</a>

***
<a name="resolve"></a>
# resolve
resolve( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> sSubPath, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/catalog/DasNode.html">org.das2.catalog.DasNode</a>



### Parameters:
sSubPath - a String
<br>mon - a ProgressMonitor

### Returns:
org.das2.catalog.DasNode


<a href="https://github.com/autoplot/dev/search?q=resolve&unscoped_q=resolve">[search for examples]</a>

