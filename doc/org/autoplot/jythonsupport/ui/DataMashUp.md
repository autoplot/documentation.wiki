# org.autoplot.jythonsupport.ui.DataMashUpGUI for specifying mashups, where a number of 
 data sets are loaded and combined.  These are implemented as small
 jython scripts, consisting only of declarations and an expression.
DataMashUp( )
Creates new form DataMashUp

***
<a name="enableTimeRange"></a>
# enableTimeRange
enableTimeRange(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=enableTimeRange&unscoped_q=enableTimeRange">[search for examples]</a>

***
<a name="getAsJythonInline"></a>
# getAsJythonInline
getAsJythonInline(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the mashup as a jython inline script.

### Returns:
the mashup as a jython inline script.

<a href="https://github.com/autoplot/dev/search?q=getAsJythonInline&unscoped_q=getAsJythonInline">[search for examples]</a>

getAsJythonInline( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/tree/TreeNode.html">javax.swing.tree.TreeNode</a> tn ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
***
<a name="insertElement"></a>
# insertElement
insertElement( Object array, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index, Object node ) &rarr; Object

insert element into array at index, as long as index is within the array
 or at the length of the array.

### Parameters:
array - array of elements
<br>index - index for insertion, which may be out of bounds for the array.
<br>node - the object to insert.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Object[].html">java.lang.Object[]</a>

### See Also:
<a href='.md'></a> <br>

<a href="https://github.com/autoplot/dev/search?q=insertElement&unscoped_q=insertElement">[search for examples]</a>

***
<a name="isDataMashupJythonInline"></a>
# isDataMashupJythonInline
isDataMashupJythonInline( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> jython ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the script conforms to the jython dashup requirements.

### Parameters:
jython - script.

### Returns:
true if the script conforms to the jython dashup requirements.

<a href="https://github.com/autoplot/dev/search?q=isDataMashupJythonInline&unscoped_q=isDataMashupJythonInline">[search for examples]</a>

***
<a name="main"></a>
# main
main( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> args ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
args - a java.lang.String[]

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=main&unscoped_q=main">[search for examples]</a>

***
<a name="printPath"></a>
# printPath
printPath( Object newPath ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

print the path to a string, comma delimited.

### Parameters:
newPath - a java.lang.Object[]

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>


<a href="https://github.com/autoplot/dev/search?q=printPath&unscoped_q=printPath">[search for examples]</a>

***
<a name="rename"></a>
# rename
rename( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> oldName, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> newName ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

rename the parameter and all usages within the tree.

### Parameters:
oldName - a String
<br>newName - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=rename&unscoped_q=rename">[search for examples]</a>

***
<a name="setAsJythonInline"></a>
# setAsJythonInline
setAsJythonInline( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> script ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

configure the mashup tool using the "vap+inline" URI.

### Parameters:
script - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setAsJythonInline&unscoped_q=setAsJythonInline">[search for examples]</a>

***
<a name="setIds"></a>
# setIds
setIds( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> ids ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the ids for each of the URIs.

### Parameters:
ids - list of Java identifiers.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setIds&unscoped_q=setIds">[search for examples]</a>

***
<a name="setResolver"></a>
# setResolver
setResolver( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/jythonsupport/ui/DataMashUp/Resolver.html">org.autoplot.jythonsupport.ui.DataMashUp.Resolver</a> r ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
r - a DataMashUp.Resolver

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setResolver&unscoped_q=setResolver">[search for examples]</a>

***
<a name="setUris"></a>
# setUris
setUris( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> uris ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the list of URIs.

### Parameters:
uris - a list of URIs.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setUris&unscoped_q=setUris">[search for examples]</a>

