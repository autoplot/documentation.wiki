# org.autoplot.datasource.MetadataModelMaps various metadata models to set of canonical name/value pairs
 See QDataSet properties for list of properties.
MetadataModel( )


***
<a name="copyTree"></a>
# copyTree
copyTree( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/tree/TreeModel.html">javax.swing.tree.TreeModel</a> src ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/tree/TreeModel.html">javax.swing.tree.TreeModel</a>

method for copying tree when the tree does not provide random access.

### Parameters:
src - a TreeModel

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/tree/TreeModel.html">javax.swing.tree.TreeModel</a>


<a href="https://github.com/autoplot/dev/search?q=copyTree&unscoped_q=copyTree">[search for examples]</a>

***
<a name="createNullModel"></a>
# createNullModel
createNullModel(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/MetadataModel.html">org.autoplot.datasource.MetadataModel</a>



### Returns:
org.autoplot.datasource.MetadataModel


<a href="https://github.com/autoplot/dev/search?q=createNullModel&unscoped_q=createNullModel">[search for examples]</a>

***
<a name="getLabel"></a>
# getLabel
getLabel(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getLabel&unscoped_q=getLabel">[search for examples]</a>

***
<a name="getNode"></a>
# getNode
getNode( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> tree, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> path ) &rarr; Object

drills down through the Maps.  This returns value.

### Parameters:
tree - a java.util.Map
<br>path - a java.lang.String[]

### Returns:
a Object


<a href="https://github.com/autoplot/dev/search?q=getNode&unscoped_q=getNode">[search for examples]</a>

***
<a name="getNodeValue"></a>
# getNodeValue
getNodeValue( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> tree, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> path ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

drills down through the Maps.  This returns value.

### Parameters:
tree - a java.util.Map
<br>path - a java.lang.String[]

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>


<a href="https://github.com/autoplot/dev/search?q=getNodeValue&unscoped_q=getNodeValue">[search for examples]</a>

getNodeValue( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/tree/TreeModel.html">javax.swing.tree.TreeModel</a> tree, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> path ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
***
<a name="properties"></a>
# properties
properties( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> meta ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>

Derive QDataSet properties from inspection of the metadata tree.
 DEPEND_0, etc are Map&lt;String,Object&gt;.

### Parameters:
meta - model provided by DataSource

### Returns:
Map with properties such as QDataSet.TITLE

<a href="https://github.com/autoplot/dev/search?q=properties&unscoped_q=properties">[search for examples]</a>

