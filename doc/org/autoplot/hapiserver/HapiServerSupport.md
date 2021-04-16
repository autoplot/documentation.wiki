# org.autoplot.hapiserver.HapiServerSupport
HapiServerSupport( )


***
<a name="getCatalog"></a>
# getCatalog
getCatalog(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/JSONArray.html">JSONArray</a>



### Returns:
JSONArray


<a href="https://github.com/autoplot/dev/search?q=getCatalog&unscoped_q=getCatalog">[search for examples]</a>

***
<a name="getCatalogIds"></a>
# getCatalogIds
getCatalogIds(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

return the list of datasets available at the server

### Returns:
list of dataset ids

<a href="https://github.com/autoplot/dev/search?q=getCatalogIds&unscoped_q=getCatalogIds">[search for examples]</a>

***
<a name="getExampleRange"></a>
# getExampleRange
getExampleRange( <a href="https://docs.oracle.com/javase/9/docs/api/JSONObject.html">JSONObject</a> info ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>



### Parameters:
info - a JSONObject

### Returns:
org.das2.datum.DatumRange


<a href="https://github.com/autoplot/dev/search?q=getExampleRange&unscoped_q=getExampleRange">[search for examples]</a>

***
<a name="getRange"></a>
# getRange
getRange( <a href="https://docs.oracle.com/javase/9/docs/api/JSONObject.html">JSONObject</a> info ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>

return the range of available data. For example, Polar/Hydra data is available
 from 1996-03-20 to 2008-04-15.

### Parameters:
info - a JSONObject

### Returns:
the range of available data, or null if it is not available.

<a href="https://github.com/autoplot/dev/search?q=getRange&unscoped_q=getRange">[search for examples]</a>

***
<a name="readJSON"></a>
# readJSON
readJSON( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> jsonFile ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/JSONObject.html">JSONObject</a>

read the JSONObject from the file.

### Parameters:
jsonFile - file containing JSONObject.

### Returns:
the JSONObject

<a href="https://github.com/autoplot/dev/search?q=readJSON&unscoped_q=readJSON">[search for examples]</a>

