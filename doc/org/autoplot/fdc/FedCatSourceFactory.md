# org.autoplot.fdc.FedCatSourceFactoryGenerates data sources based off URIs of the form: vap+dfc:LOCATION
FedCatSourceFactory( )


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

Break a catalog URI down into parts
 
 Federated Catalog Paths are very different from many Autoplot URIs,
 provide parsing for these.

### Parameters:
uri - a URI

### Returns:
A Map<String,String> that always has the following keys:
         "handler" - Should always be 'vap+dc'
         "rootUrl" - The URL to the root node, will often be null, meaning that the
                     URLs must be found in the global catalog
         "path"    - The sub path of interest offset from the root URL
         "params"  - The query parameters.  Will be null for default datasets

<a href="https://github.com/autoplot/dev/search?q=getDataSource&unscoped_q=getDataSource">[search for examples]</a>

***
<a name="isFileResource"></a>
# isFileResource
isFileResource(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isFileResource&unscoped_q=isFileResource">[search for examples]</a>

***
<a name="reject"></a>
# reject
reject( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> sUrl, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> lProblems, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

We have to reject the URI in order to pop up the inspection dialog box. 
 This makes sense because if the URI is good, folks just want to see the data.

### Parameters:
sUrl - a String
<br>lProblems - a java.util.List
<br>mon - a ProgressMonitor

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>


<a href="https://github.com/autoplot/dev/search?q=reject&unscoped_q=reject">[search for examples]</a>

***
<a name="supportsDiscovery"></a>
# supportsDiscovery
supportsDiscovery(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

This data source is pretty much only discovery, so of course we return true here.

### Returns:
true

<a href="https://github.com/autoplot/dev/search?q=supportsDiscovery&unscoped_q=supportsDiscovery">[search for examples]</a>

