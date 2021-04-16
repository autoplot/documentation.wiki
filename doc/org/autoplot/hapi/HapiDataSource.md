# org.autoplot.hapi.HapiDataSourceHAPI data source uses transactions with HAPI servers to collect data.
HapiDataSource( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> uri )


***
<a name="FILL_VALUE"></a>
# FILL_VALUE



***
<a name="cacheFolder"></a>
# cacheFolder
cacheFolder( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> url, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a>

return the folder containing data for this id.

### Parameters:
url - the hapi URL, such as http://jfaden.net/HapiServerDemo/hapi
<br>id - the ID, such as "Iowa City Conditions"

### Returns:
the folder containing the cache.

<a href="https://github.com/autoplot/dev/search?q=cacheFolder&unscoped_q=cacheFolder">[search for examples]</a>

***
<a name="getDataSet"></a>
# getDataSet
getDataSet( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> monitor ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>



### Parameters:
monitor - a ProgressMonitor

### Returns:
org.das2.qds.QDataSet


<a href="https://github.com/autoplot/dev/search?q=getDataSet&unscoped_q=getDataSet">[search for examples]</a>

***
<a name="getDataSetViaBinary"></a>
# getDataSetViaBinary
getDataSetViaBinary( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> totalFields, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> monitor, <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> url, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/hapi/HapiDataSource/ParamDescription.html">org.autoplot.hapi.HapiDataSource.ParamDescription</a> pds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> tr, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> nparam, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> nfields, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> useCacheUriParam ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

read the interval using binary.

### Parameters:
totalFields - a int
<br>monitor - a ProgressMonitor
<br>url - a URL
<br>pds - a org.autoplot.hapi.HapiDataSource.ParamDescription[]
<br>tr - a DatumRange
<br>nparam - a int
<br>nfields - a int[]
<br>useCacheUriParam - a String

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=getDataSetViaBinary&unscoped_q=getDataSetViaBinary">[search for examples]</a>

***
<a name="getDataSetViaCsv"></a>
# getDataSetViaCsv
getDataSetViaCsv( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> totalFields, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> monitor, <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> url, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/hapi/HapiDataSource/ParamDescription.html">org.autoplot.hapi.HapiDataSource.ParamDescription</a> pds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> tr, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> nparam, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> nfields, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> useCacheUriParam ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

read the interval using CSV.

### Parameters:
totalFields - a int
<br>monitor - a ProgressMonitor
<br>url - a URL
<br>pds - a org.autoplot.hapi.HapiDataSource.ParamDescription[]
<br>tr - a DatumRange
<br>nparam - a int
<br>nfields - a int[]
<br>useCacheUriParam - a String

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=getDataSetViaCsv&unscoped_q=getDataSetViaCsv">[search for examples]</a>

***
<a name="getHapiCache"></a>
# getHapiCache
getHapiCache(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the local folder of the cache for HAPI data.  This will end with
 a slash.

### Returns:
the local folder of the cache for HAPI data.

<a href="https://github.com/autoplot/dev/search?q=getHapiCache&unscoped_q=getHapiCache">[search for examples]</a>

***
<a name="getParameterDescriptions"></a>
# getParameterDescriptions
getParameterDescriptions( <a href="https://docs.oracle.com/javase/9/docs/api/JSONObject.html">JSONObject</a> doc ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/hapi/HapiDataSource/ParamDescription.html">org.autoplot.hapi.HapiDataSource.ParamDescription</a>



### Parameters:
doc - a JSONObject

### Returns:
org.autoplot.hapi.HapiDataSource.ParamDescription[]


<a href="https://github.com/autoplot/dev/search?q=getParameterDescriptions&unscoped_q=getParameterDescriptions">[search for examples]</a>

***
<a name="printCacheStats"></a>
# printCacheStats
printCacheStats(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

print the cache stats.

### Returns:
void (returns nothing)

### See Also:
<a href='https://sourceforge.net/p/autoplot/bugs/1996/'>https://sourceforge.net/p/autoplot/bugs/1996/</a> <br>

<a href="https://github.com/autoplot/dev/search?q=printCacheStats&unscoped_q=printCacheStats">[search for examples]</a>

