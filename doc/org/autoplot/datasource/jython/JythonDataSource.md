# org.autoplot.datasource.jython.JythonDataSourceUse a jython script to read and process data from a number of sources.
 Special parameters:
 <li>  timerange  if used then TimeSeriesBrowse is added.
JythonDataSource( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> uri, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/jython/JythonDataSourceFactory.html">org.autoplot.datasource.jython.JythonDataSourceFactory</a> factory )


***
<a name="PARAM_SCRIPT"></a>
# PARAM_SCRIPT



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



### Parameters:
mon - a ProgressMonitor

### Returns:
java.util.Map


<a href="https://github.com/autoplot/dev/search?q=getMetadata&unscoped_q=getMetadata">[search for examples]</a>

***
<a name="reset"></a>
# reset
reset(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

explicitly reset the interpreter, which is cached to provide results.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=reset&unscoped_q=reset">[search for examples]</a>

***
<a name="resetURI"></a>
# resetURI
resetURI( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> surl ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
surl - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=resetURI&unscoped_q=resetURI">[search for examples]</a>

***
<a name="satisfies"></a>
# satisfies
satisfies( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> surl ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
surl - a String

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=satisfies&unscoped_q=satisfies">[search for examples]</a>

