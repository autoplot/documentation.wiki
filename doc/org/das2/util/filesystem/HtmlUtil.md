# org.das2.util.filesystem.HtmlUtilHTML utilities, such as getting a directory listing, where a "file" is a link
 below the directory we are listing, and read a URL into a String.
HtmlUtil( )


***
<a name="checkRedirect"></a>
# checkRedirect
checkRedirect( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URLConnection.html">java.net.URLConnection</a> urlConnection ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URLConnection.html">java.net.URLConnection</a>

check for 301, 302 or 303 redirects, and return a new connection in this case.
 This should be called immediately before the urlConnection.connect call,
 as this must connect to get the response code.

### Parameters:
urlConnection - if an HttpUrlConnection, check for 301 or 302; return connection otherwise.

### Returns:
a connection, typically the same one as passed in.
### See Also:
<a href='HttpUtil.md#checkRedirect'>HttpUtil#checkRedirect(java.net.URLConnection)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=checkRedirect&unscoped_q=checkRedirect">[search for examples]</a>

***
<a name="consumeStream"></a>
# consumeStream
consumeStream( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a> err ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

nice clients consume both the stderr and stdout coming from websites.
 This reads everything off of the stream and closes it.
 http://docs.oracle.com/javase/1.5.0/docs/guide/net/http-keepalive.html suggests that you "do not abandon connection"

### Parameters:
err - the input stream

### Returns:
void (returns nothing)

### See Also:
<a href='HttpUtil.md#consumeStream'>HttpUtil#consumeStream(java.io.InputStream)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=consumeStream&unscoped_q=consumeStream">[search for examples]</a>

***
<a name="getDirectoryListing"></a>
# getDirectoryListing
getDirectoryListing( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> url, <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a> urlStream ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a>

Get the listing of the web directory, returning links that are "under" the given URL.
 Note this does not handle off-line modes where we need to log into
 a website first, as is often the case for a hotel.

 This was refactored to support caching of listings by simply writing the content to disk.

### Parameters:
url - the address.
<br>urlStream - stream containing the URL content, which must be UTF-8 (or US-ASCII)

### Returns:
list of URIs referred to in the page.

<a href="https://github.com/autoplot/dev/search?q=getDirectoryListing&unscoped_q=getDirectoryListing">[search for examples]</a>

getDirectoryListing( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> url, <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a> urlStream, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> childCheck ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a><br>
getDirectoryListing( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> url ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a><br>
***
<a name="getInputStream"></a>
# getInputStream
getInputStream( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> url ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a>

get the inputStream, following redirects if a 301 or 302 is encountered.  
 The scientist may be prompted for a password, but only if "user@" is
 in the URL.
 
 Note this does not explicitly close the connections
 to the server, and Java may not know to release the resources.  
 TODO: fix this by wrapping the input stream and closing the connection
 when the stream is closed.  This was done in Autoplot's DataSetURI.downloadResourceAsTempFile

### Parameters:
url - a URL

### Returns:
input stream
### See Also:
<a href='https://git.uiowa.edu/jbf/autoplot/-/blob/master/doc/org/autoplot/datasource/DataSetURI.md#downloadResourceAsTempFile'>org.autoplot.datasource.DataSetURI#downloadResourceAsTempFile</a> <br>

<a href="https://github.com/autoplot/dev/search?q=getInputStream&unscoped_q=getInputStream">[search for examples]</a>

***
<a name="getLinks"></a>
# getLinks
getLinks( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> url, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> content ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

return the links found in the content, using url as the context.

### Parameters:
url - null or the url for the context.
<br>content - the html content.

### Returns:
a list of URLs.

<a href="https://github.com/autoplot/dev/search?q=getLinks&unscoped_q=getLinks">[search for examples]</a>

***
<a name="getMetadata"></a>
# getMetadata
getMetadata( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> url, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> props ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>

return the metadata about a URL.  This will support http, https,
 and ftp, and will check for redirects.  This will 
 allow caching of head requests.

### Parameters:
url - ftp,https, or http URL
<br>props - a java.util.Map

### Returns:
the metadata
### See Also:
<a href='HttpUtil.md#getMetadata'>HttpUtil#getMetadata(java.net.URL, java.util.Map)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=getMetadata&unscoped_q=getMetadata">[search for examples]</a>

***
<a name="isDirectory"></a>
# isDirectory
isDirectory( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> url ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
url - a URL

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isDirectory&unscoped_q=isDirectory">[search for examples]</a>

***
<a name="readToString"></a>
# readToString
readToString( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> url ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

read the contents of the URL into a string, assuming UTF-8 encoding.

### Parameters:
url - a URL

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>


<a href="https://github.com/autoplot/dev/search?q=readToString&unscoped_q=readToString">[search for examples]</a>

