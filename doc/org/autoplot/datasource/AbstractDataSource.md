# org.autoplot.datasource.AbstractDataSourceBase class for file-based DataSources that keeps track of the uri, makes
 the parameters available, manages capabilities and has do-nothing
 implementations for rarely-used methods of DataSource.

 Also this provides the filePollUpdating parameter and Updating capability.
AbstractDataSource( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> uri )


***
<a name="addCability"></a>
# <del>addCability</del>
Deprecated: use addCapability
***
<a name="addCapability"></a>
# addCapability
addCapability( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Class.html">java.lang.Class</a> clazz, Object o ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

attach a capability

### Parameters:
clazz - the capability class.
<br>o - an implementation.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addCapability&unscoped_q=addCapability">[search for examples]</a>

***
<a name="asynchronousLoad"></a>
# asynchronousLoad
asynchronousLoad(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=asynchronousLoad&unscoped_q=asynchronousLoad">[search for examples]</a>

***
<a name="getCapability"></a>
# getCapability
getCapability( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Class.html">java.lang.Class</a> clazz ) &rarr; Object

attempt to get a capability.  null will be returned if the 
 capability doesn't exist.

### Parameters:
clazz - the capability class.

### Returns:
null or an implementation of a capability.

<a href="https://github.com/autoplot/dev/search?q=getCapability&unscoped_q=getCapability">[search for examples]</a>

***
<a name="getDataSet"></a>
# getDataSet
getDataSet( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>



### Parameters:
mon - a ProgressMonitor

### Returns:
org.das2.qds.QDataSet


<a href="https://github.com/autoplot/dev/search?q=getDataSet&unscoped_q=getDataSet">[search for examples]</a>

***
<a name="getMetadata"></a>
# getMetadata
getMetadata( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>

abstract class version returns an empty tree.  Override this method
 to provide metadata.

### Parameters:
mon - progress monitor

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>


<a href="https://github.com/autoplot/dev/search?q=getMetadata&unscoped_q=getMetadata">[search for examples]</a>

***
<a name="getMetadataModel"></a>
# getMetadataModel
getMetadataModel(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/MetadataModel.html">org.autoplot.datasource.MetadataModel</a>

return a MetadataModel object that can make the metadata canonical.
 For example, ISTPMetadataModel interprets the metadata returned from CDF files,
 but this same model can be used with HDF files.  This returns a null model
 that does no interpretation, and some data sources will override this.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/MetadataModel.html">org.autoplot.datasource.MetadataModel</a>


<a href="https://github.com/autoplot/dev/search?q=getMetadataModel&unscoped_q=getMetadataModel">[search for examples]</a>

***
<a name="getProperties"></a>
# getProperties
getProperties(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>

return metadata in canonical form using the metadata model.  If there
 are no properties or a null model, then an empty map is returned.
 Note, getMetadataModel should return non-null, and getMetadata should return non-null,
 but this guards against the mistake.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>


<a href="https://github.com/autoplot/dev/search?q=getProperties&unscoped_q=getProperties">[search for examples]</a>

***
<a name="getURI"></a>
# getURI
getURI(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getURI&unscoped_q=getURI">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

