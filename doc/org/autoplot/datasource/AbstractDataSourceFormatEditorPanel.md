# org.autoplot.datasource.AbstractDataSourceFormatEditorPanelbase implements useful features.  This was introduced initially to 
 provide a boolean parameter to the HDF5DataSourceFormatEditorPanel.
***
<a name="getBooleanParam"></a>
# getBooleanParam
getBooleanParam( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> deflt ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return the boolean parameter.  Note setUri must be called with
 the input URI.

### Parameters:
name - the parameter name.
<br>deflt - the default value should the parameter be missing or misformed.

### Returns:
the value

<a href="https://github.com/autoplot/dev/search?q=getBooleanParam&unscoped_q=getBooleanParam">[search for examples]</a>

***
<a name="getParam"></a>
# getParam
getParam( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> deflt ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the string parameter.  Note setUri must be called with
 the input URI.

### Parameters:
name - the parameter name.
<br>deflt - the default value should the parameter be missing.

### Returns:
the value

<a href="https://github.com/autoplot/dev/search?q=getParam&unscoped_q=getParam">[search for examples]</a>

***
<a name="setURI"></a>
# setURI
setURI( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> uri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
uri - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setURI&unscoped_q=setURI">[search for examples]</a>

