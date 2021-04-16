# org.autoplot.datasource.jython.JythonExtensionDataSourceFactoryCreates JythonExceptionDataSource's, which are data sources defined
 by Jython scripts, but the script need not be in the URI.
JythonExtensionDataSourceFactory( )


***
<a name="getDataSource"></a>
# getDataSource
getDataSource( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> uri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/DataSource.html">org.autoplot.datasource.DataSource</a>



### Parameters:
uri - a URI

### Returns:
org.autoplot.datasource.DataSource


<a href="https://github.com/autoplot/dev/search?q=getDataSource&unscoped_q=getDataSource">[search for examples]</a>

***
<a name="getInternalScriptForResource"></a>
# getInternalScriptForResource
getInternalScriptForResource( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> uri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

include an internal version of the script, so that the data source will
 work offline, for example when presenting the data source to a group
 of new users at a conference without network access.

### Parameters:
uri - the Autoplot URI.

### Returns:
null or the name of the file to use.

<a href="https://github.com/autoplot/dev/search?q=getInternalScriptForResource&unscoped_q=getInternalScriptForResource">[search for examples]</a>

***
<a name="getJydsUri"></a>
# getJydsUri
getJydsUri( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> uri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the URI which would be used for this resource, if it were 
 called directly.

### Parameters:
uri - a URI

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>


<a href="https://github.com/autoplot/dev/search?q=getJydsUri&unscoped_q=getJydsUri">[search for examples]</a>

***
<a name="getScriptForResource"></a>
# getScriptForResource
getScriptForResource( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> uri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

this is the lookup table from URI (*.sps) to script (readTypeSps.jyds)

### Parameters:
uri - the Autoplot URI.

### Returns:
string containing the script.

<a href="https://github.com/autoplot/dev/search?q=getScriptForResource&unscoped_q=getScriptForResource">[search for examples]</a>

