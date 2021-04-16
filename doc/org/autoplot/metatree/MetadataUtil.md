# org.autoplot.metatree.MetadataUtil
MetadataUtil( )


***
<a name="getMetadataModel"></a>
# getMetadataModel
getMetadataModel( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> t ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/MetadataModel.html">org.autoplot.datasource.MetadataModel</a>

return the MetadataModel object for this identifier, or null.

### Parameters:
t - the id of the model, such as "ISTP-CDF", or null.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/MetadataModel.html">org.autoplot.datasource.MetadataModel</a>


<a href="https://github.com/autoplot/dev/search?q=getMetadataModel&unscoped_q=getMetadataModel">[search for examples]</a>

***
<a name="getNode"></a>
# getNode
getNode( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Node.html">org.w3c.dom.Node</a> node, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> path ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Node.html">org.w3c.dom.Node</a>



### Parameters:
node - a Node
<br>path - a java.lang.String[]

### Returns:
org.w3c.dom.Node


<a href="https://github.com/autoplot/dev/search?q=getNode&unscoped_q=getNode">[search for examples]</a>

getNode( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> tree, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> path ) &rarr; Object<br>
***
<a name="normalizeFormatSpecifier"></a>
# normalizeFormatSpecifier
normalizeFormatSpecifier( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> spec ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

converts IDL and Fortran-style specs (F7.2) to Java/C style (%7.2f), or
 returns null when this cannot be done.

### Parameters:
spec - Java or Fortran style format

### Returns:
null if no conversion can be made, or Java style
### See Also:
<a href='String.md#format'>String#format(java.lang.String, java.lang.Object...)</a> <br>
<a href='https://git.uiowa.edu/jbf/autoplot/-/blob/master/doc/org/das2/qds/util/AsciiParser.md#getRegexForFormat'>org.das2.qds.util.AsciiParser#getRegexForFormat(java.lang.String)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=normalizeFormatSpecifier&unscoped_q=normalizeFormatSpecifier">[search for examples]</a>

***
<a name="sliceProperties"></a>
# sliceProperties
sliceProperties( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> properties, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> sliceDimension ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>

slice the properties to reduce rank.  TODO: This all needs review, since the QDataSet model is mature.

### Parameters:
properties - a java.util.Map
<br>sliceDimension - a int

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>

### See Also:
<a href='https://git.uiowa.edu/jbf/autoplot/-/blob/master/doc/DataSetOps/sliceProperties.md'>DataSetOps.sliceProperties</a> <br>

<a href="https://github.com/autoplot/dev/search?q=sliceProperties&unscoped_q=sliceProperties">[search for examples]</a>

***
<a name="sprocess"></a>
# sprocess
sprocess( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> c, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> properties ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>

run the DataSource-provided properties through sprocess.
 TODO: this has not been implemented for most operations, and this all needs to be reconsidered

### Parameters:
c - a String
<br>properties - a java.util.Map

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>


<a href="https://github.com/autoplot/dev/search?q=sprocess&unscoped_q=sprocess">[search for examples]</a>

***
<a name="toMetaTree"></a>
# toMetaTree
toMetaTree( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Node.html">org.w3c.dom.Node</a> node ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>

converts tree model node into canonical Map<String,Object>.  Branch nodes
 are HashMap<String,Object> as well.

### Parameters:
node - a Node

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>


<a href="https://github.com/autoplot/dev/search?q=toMetaTree&unscoped_q=toMetaTree">[search for examples]</a>

***
<a name="transposeProperties"></a>
# transposeProperties
transposeProperties( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> properties ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>



### Parameters:
properties - a java.util.Map

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>


<a href="https://github.com/autoplot/dev/search?q=transposeProperties&unscoped_q=transposeProperties">[search for examples]</a>

