# org.autoplot.netCDF.NetCDFDataSourceFactoryFactory for NetCDF and HDF5 data sources.
NetCDFDataSourceFactory( )
Creates a new instance of NetCDFDataSourceFactory

***
<a name="getCapability"></a>
# getCapability
getCapability( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Class.html">java.lang.Class</a> clazz ) &rarr; Object



### Parameters:
clazz - a java.lang.Class

### Returns:
java.lang.Object


<a href="https://github.com/autoplot/dev/search?q=getCapability&unscoped_q=getCapability">[search for examples]</a>

***
<a name="getCompletions"></a>
# getCompletions
getCompletions( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/CompletionContext.html">org.autoplot.datasource.CompletionContext</a> cc, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>



### Parameters:
cc - a CompletionContext
<br>mon - a ProgressMonitor

### Returns:
java.util.List


<a href="https://github.com/autoplot/dev/search?q=getCompletions&unscoped_q=getCompletions">[search for examples]</a>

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
<a name="getMetadataModel"></a>
# getMetadataModel
getMetadataModel( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> url ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/MetadataModel.html">org.autoplot.datasource.MetadataModel</a>



### Parameters:
url - a URL

### Returns:
org.autoplot.datasource.MetadataModel


<a href="https://github.com/autoplot/dev/search?q=getMetadataModel&unscoped_q=getMetadataModel">[search for examples]</a>

***
<a name="getNumberOfRecords"></a>
# getNumberOfRecords
getNumberOfRecords( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> surl, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return the number of records of the variable.  The file will be 
 downloaded if it is not available.  This was introduced because
 we had a huge file where we needed to read in so many blocks at a time,
 instead of the entire file.

### Parameters:
surl - the URI, including the variable to read.
<br>mon - the monitor

### Returns:
the number of records.

<a href="https://github.com/autoplot/dev/search?q=getNumberOfRecords&unscoped_q=getNumberOfRecords">[search for examples]</a>

***
<a name="getParams"></a>
# getParams
getParams( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> ncFile, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>



### Parameters:
ncFile - a URI
<br>mon - a ProgressMonitor

### Returns:
java.util.Map


<a href="https://github.com/autoplot/dev/search?q=getParams&unscoped_q=getParams">[search for examples]</a>

***
<a name="reject"></a>
# reject
reject( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> surl, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> problems, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
surl - a String
<br>problems - a java.util.List
<br>mon - a ProgressMonitor

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=reject&unscoped_q=reject">[search for examples]</a>

