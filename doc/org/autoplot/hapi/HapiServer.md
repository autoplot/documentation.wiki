# org.autoplot.hapi.HapiServerUtility methods for interacting with HAPI servers.
HapiServer( )


***
<a name="UTF8"></a>
# UTF8

all transactions must be done in UTF-8

***
<a name="createURL"></a>
# createURL
createURL( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> server, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> append ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a>

return the URL by appending the text to the end of the server URL.  This
 avoids extra slashes, etc.

### Parameters:
server - a URL
<br>append - a String

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a>


<a href="https://github.com/autoplot/dev/search?q=createURL&unscoped_q=createURL">[search for examples]</a>

createURL( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> server, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> append, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> singletonMap ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a><br>
***
<a name="getCatalog"></a>
# getCatalog
getCatalog( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> server ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/JSONArray.html">JSONArray</a>

return the list of datasets available at the server.  
 This should not be called from the event thread.

### Parameters:
server - the root of the server, which should should contain "catalog"

### Returns:
list of catalog entries, which have "id" and "title" tags.

<a href="https://github.com/autoplot/dev/search?q=getCatalog&unscoped_q=getCatalog">[search for examples]</a>

***
<a name="getCatalogIds"></a>
# getCatalogIds
getCatalogIds( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> server ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

return the list of datasets available at the server.
 This should not be called from the event thread.

### Parameters:
server - the root of the server, which should should contain "catalog"

### Returns:
list of dataset ids

<a href="https://github.com/autoplot/dev/search?q=getCatalogIds&unscoped_q=getCatalogIds">[search for examples]</a>

***
<a name="getDataURL"></a>
# getDataURL
getDataURL( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> server, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> tr, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> parameters ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a>

return the URL for data requests.

### Parameters:
server - a URL
<br>id - string like "data4" or "spase://..."
<br>tr - the time range
<br>parameters - zero-length, or a comma-delineated list of parameters.

### Returns:
the request, with the ID and parameters URL encoded.

<a href="https://github.com/autoplot/dev/search?q=getDataURL&unscoped_q=getDataURL">[search for examples]</a>

***
<a name="getInfo"></a>
# getInfo
getInfo( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> server, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/JSONObject.html">JSONObject</a>

return the info as a JSONObject.
 This should not be called from the event thread.

### Parameters:
server - HAPI server.
<br>id - the parameter id.

### Returns:
JSONObject containing information.

<a href="https://github.com/autoplot/dev/search?q=getInfo&unscoped_q=getInfo">[search for examples]</a>

***
<a name="getInfoURL"></a>
# getInfoURL
getInfoURL( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> server, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a>

return the URL for getting info.

### Parameters:
server - a URL
<br>id - a String

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a>


<a href="https://github.com/autoplot/dev/search?q=getInfoURL&unscoped_q=getInfoURL">[search for examples]</a>

***
<a name="getKnownServers"></a>
# getKnownServers
getKnownServers(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

get known servers.

### Returns:
known servers

<a href="https://github.com/autoplot/dev/search?q=getKnownServers&unscoped_q=getKnownServers">[search for examples]</a>

***
<a name="getKnownServersArray"></a>
# getKnownServersArray
getKnownServersArray(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

get known servers

### Returns:
known servers

<a href="https://github.com/autoplot/dev/search?q=getKnownServersArray&unscoped_q=getKnownServersArray">[search for examples]</a>

***
<a name="getParameters"></a>
# getParameters
getParameters( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> server, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/JSONArray.html">JSONArray</a>



### Parameters:
server - a URL
<br>id - a String

### Returns:
JSONArray


<a href="https://github.com/autoplot/dev/search?q=getParameters&unscoped_q=getParameters">[search for examples]</a>

***
<a name="getRange"></a>
# getRange
getRange( <a href="https://docs.oracle.com/javase/9/docs/api/JSONObject.html">JSONObject</a> info ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>

return the range of available data. For example, Polar/Hydra data is available
 from 1996-03-20 to 2008-04-15.  Note this supports old schemas.

### Parameters:
info - a JSONObject

### Returns:
the range of available data.

<a href="https://github.com/autoplot/dev/search?q=getRange&unscoped_q=getRange">[search for examples]</a>

***
<a name="getSampleTimeRange"></a>
# getSampleTimeRange
getSampleTimeRange( <a href="https://docs.oracle.com/javase/9/docs/api/JSONObject.html">JSONObject</a> info ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>

return a time which is a suitable time to discover the data.

### Parameters:
info - a JSONObject

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>


<a href="https://github.com/autoplot/dev/search?q=getSampleTimeRange&unscoped_q=getSampleTimeRange">[search for examples]</a>

***
<a name="listHapiServers"></a>
# listHapiServers
listHapiServers(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

add the default known servers, plus the ones we know about.  
 The zeroth server will be the last server used.
 This should not be called from the event thread.

### Returns:
list of server URLs.

<a href="https://github.com/autoplot/dev/search?q=listHapiServers&unscoped_q=listHapiServers">[search for examples]</a>

***
<a name="listHapiServersArray"></a>
# listHapiServersArray
listHapiServersArray(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

add the default known servers, plus the ones we know about.

### Returns:
list of servers

<a href="https://github.com/autoplot/dev/search?q=listHapiServersArray&unscoped_q=listHapiServersArray">[search for examples]</a>

***
<a name="readFromCachedURL"></a>
# readFromCachedURL
readFromCachedURL( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> url, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> type ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the resource, if cached, or null if the data is not cached.

### Parameters:
url - a URL
<br>type - "json" (the extension) or "" for no additional extension.

### Returns:
the data or null.

<a href="https://github.com/autoplot/dev/search?q=readFromCachedURL&unscoped_q=readFromCachedURL">[search for examples]</a>

***
<a name="readFromFile"></a>
# readFromFile
readFromFile( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> f ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

read the file into a string.

### Parameters:
f - non-empty file

### Returns:
String containing file contents.

<a href="https://github.com/autoplot/dev/search?q=readFromFile&unscoped_q=readFromFile">[search for examples]</a>

***
<a name="readFromURL"></a>
# readFromURL
readFromURL( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> url, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> type ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

read data from the URL.

### Parameters:
url - the URL to read from
<br>type - the extension to use for the cache file (JSON).

### Returns:
non-empty string

<a href="https://github.com/autoplot/dev/search?q=readFromURL&unscoped_q=readFromURL">[search for examples]</a>

***
<a name="urlEncode"></a>
# urlEncode
urlEncode( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

make sure spaces are encoded.

### Parameters:
id - a String

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>


<a href="https://github.com/autoplot/dev/search?q=urlEncode&unscoped_q=urlEncode">[search for examples]</a>

***
<a name="writeToCachedURL"></a>
# writeToCachedURL
writeToCachedURL( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> url, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> type, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> data ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

write the data (for example, an info response) to a cache file.  This is called
 from readFromURL to cache the data.

### Parameters:
url - the resource location, query param id is handled specially, but others are ignored.
<br>type - "json" (the extension), or "" if no extension should be added.
<br>data - the data.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=writeToCachedURL&unscoped_q=writeToCachedURL">[search for examples]</a>

