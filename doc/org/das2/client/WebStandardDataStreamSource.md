# org.das2.client.WebStandardDataStreamSource
WebStandardDataStreamSource( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/client/DasServer.html">org.das2.client.DasServer</a> server, <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> url )


***
<a name="authenticate"></a>
# authenticate
authenticate( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> restrictedResourceLabel ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
restrictedResourceLabel - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=authenticate&unscoped_q=authenticate">[search for examples]</a>

***
<a name="getDasServer"></a>
# getDasServer
getDasServer(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/client/DasServer.html">org.das2.client.DasServer</a>



### Returns:
org.das2.client.DasServer


<a href="https://github.com/autoplot/dev/search?q=getDasServer&unscoped_q=getDasServer">[search for examples]</a>

***
<a name="getDevel"></a>
# getDevel
getDevel(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

use the develop version of the reader instead of the
 production version.

### Returns:
the devel string used instead of production server.

<a href="https://github.com/autoplot/dev/search?q=getDevel&unscoped_q=getDevel">[search for examples]</a>

***
<a name="getInputStream"></a>
# getInputStream
getInputStream( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/client/StreamDataSetDescriptor.html">org.das2.client.StreamDataSetDescriptor</a> dsd, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> start, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> end ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a>



### Parameters:
dsd - a StreamDataSetDescriptor
<br>start - a Datum
<br>end - a Datum

### Returns:
java.io.InputStream


<a href="https://github.com/autoplot/dev/search?q=getInputStream&unscoped_q=getInputStream">[search for examples]</a>

***
<a name="getKey"></a>
# getKey
getKey(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/client/Key.html">org.das2.client.Key</a>

Getter for property key.

### Returns:
Value of property key.

<a href="https://github.com/autoplot/dev/search?q=getKey&unscoped_q=getKey">[search for examples]</a>

***
<a name="getLastRequestURL"></a>
# getLastRequestURL
getLastRequestURL(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

Getter for property lastRequestURL.

### Returns:
Value of property lastRequestURL.

<a href="https://github.com/autoplot/dev/search?q=getLastRequestURL&unscoped_q=getLastRequestURL">[search for examples]</a>

***
<a name="getReducedInputStream"></a>
# getReducedInputStream
getReducedInputStream( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/client/StreamDataSetDescriptor.html">org.das2.client.StreamDataSetDescriptor</a> dsd, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> start, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> end, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> timeResolution ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a>



### Parameters:
dsd - a StreamDataSetDescriptor
<br>start - a Datum
<br>end - a Datum
<br>timeResolution - a Datum

### Returns:
java.io.InputStream


<a href="https://github.com/autoplot/dev/search?q=getReducedInputStream&unscoped_q=getReducedInputStream">[search for examples]</a>

***
<a name="isCompress"></a>
# isCompress
isCompress(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

Getter for property compress.

### Returns:
Value of property compress.

<a href="https://github.com/autoplot/dev/search?q=isCompress&unscoped_q=isCompress">[search for examples]</a>

***
<a name="isLegacyStream"></a>
# isLegacyStream
isLegacyStream(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isLegacyStream&unscoped_q=isLegacyStream">[search for examples]</a>

***
<a name="isRedirect"></a>
# isRedirect
isRedirect(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

Getter for property redirect.

### Returns:
Value of property redirect.

<a href="https://github.com/autoplot/dev/search?q=isRedirect&unscoped_q=isRedirect">[search for examples]</a>

***
<a name="reset"></a>
# reset
reset(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=reset&unscoped_q=reset">[search for examples]</a>

***
<a name="setCompress"></a>
# setCompress
setCompress( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> compress ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property compress.

### Parameters:
compress - New value of property compress.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setCompress&unscoped_q=setCompress">[search for examples]</a>

***
<a name="setDevel"></a>
# setDevel
setDevel( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> devel ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

use the develop version of the reader instead of the
 production version.  If a reader was in dasHome/readers,
 then use the one in /home/DEVEL/readers/ instead.

### Parameters:
devel - string identifying the developer.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDevel&unscoped_q=setDevel">[search for examples]</a>

***
<a name="setLastRequestURL"></a>
# setLastRequestURL
setLastRequestURL( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> url ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
url - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setLastRequestURL&unscoped_q=setLastRequestURL">[search for examples]</a>

***
<a name="setRedirect"></a>
# setRedirect
setRedirect( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> redirect ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property redirect.

### Parameters:
redirect - New value of property redirect.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setRedirect&unscoped_q=setRedirect">[search for examples]</a>

