# org.autoplot.servlet.ServletUtilUtilities for the servlets
ServletUtil( )


***
<a name="checkSecurity"></a>
# checkSecurity
checkSecurity( <a href="https://docs.oracle.com/javase/9/docs/api/HttpServletResponse.html">HttpServletResponse</a> response, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> suri, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> vap ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/servlet/ServletUtil/SecurityResponse.html">org.autoplot.servlet.ServletUtil.SecurityResponse</a>

This checks the whitelist for the URI, and also inserts headers into the response.

### Parameters:
response - a HttpServletResponse
<br>id - null or the id, which is mapped to a URI.
<br>suri - null or the uri.
<br>vap - null or the vap

### Returns:
true if the URI is whitelisted

<a href="https://github.com/autoplot/dev/search?q=checkSecurity&unscoped_q=checkSecurity">[search for examples]</a>

***
<a name="dumpWhitelistToLogger"></a>
# dumpWhitelistToLogger
dumpWhitelistToLogger( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/logging/Level.html">java.util.logging.Level</a> level ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

dump the whitelist to the logger at the given level.

### Parameters:
level - the level to log at.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=dumpWhitelistToLogger&unscoped_q=dumpWhitelistToLogger">[search for examples]</a>

***
<a name="getIdMap"></a>
# getIdMap
getIdMap(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>

return the id map, checking no more than once per 5 seconds, and
 creating an empty file if one is not found.  
 See HOME/autoplot_data/server/

### Returns:
map from one string to another.

<a href="https://github.com/autoplot/dev/search?q=getIdMap&unscoped_q=getIdMap">[search for examples]</a>

***
<a name="getIntParameter"></a>
# getIntParameter
getIntParameter( <a href="https://docs.oracle.com/javase/9/docs/api/HttpServletRequest.html">HttpServletRequest</a> request, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> dval ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Parameters:
request - a HttpServletRequest
<br>name - a String
<br>dval - a int

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getIntParameter&unscoped_q=getIntParameter">[search for examples]</a>

***
<a name="getServletContact"></a>
# getServletContact
getServletContact(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the contact info for the server

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>


<a href="https://github.com/autoplot/dev/search?q=getServletContact&unscoped_q=getServletContact">[search for examples]</a>

***
<a name="getServletHome"></a>
# getServletHome
getServletHome(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a>



### Returns:
java.io.File


<a href="https://github.com/autoplot/dev/search?q=getServletHome&unscoped_q=getServletHome">[search for examples]</a>

***
<a name="getStringParameter"></a>
# getStringParameter
getStringParameter( <a href="https://docs.oracle.com/javase/9/docs/api/HttpServletRequest.html">HttpServletRequest</a> request, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> dval ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Parameters:
request - a HttpServletRequest
<br>name - a String
<br>dval - a String

### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getStringParameter&unscoped_q=getStringParameter">[search for examples]</a>

***
<a name="getWhiteList"></a>
# getWhiteList
getWhiteList(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

return the whitelist, checking no more than once per 5 seconds, and
 creating the default file if one is not found.  
 See HOME/autoplot_data/server/whitelist.txt

### Returns:
list of regular expressions to allow.

<a href="https://github.com/autoplot/dev/search?q=getWhiteList&unscoped_q=getWhiteList">[search for examples]</a>

***
<a name="isWhitelisted"></a>
# isWhitelisted
isWhitelisted( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> suri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the suri is whitelisted, meaning we trust that 
 content from this address will not harm the server.

### Parameters:
suri - the uri.

### Returns:
true if the suri is whitelisted.

<a href="https://github.com/autoplot/dev/search?q=isWhitelisted&unscoped_q=isWhitelisted">[search for examples]</a>

***
<a name="securityCheckPart2"></a>
# securityCheckPart2
securityCheckPart2( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/servlet/ServletUtil/SecurityResponse.html">org.autoplot.servlet.ServletUtil.SecurityResponse</a> sr ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

this is the part that throws the exception if security violation occurs.

### Parameters:
sr - a ServletUtil.SecurityResponse

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=securityCheckPart2&unscoped_q=securityCheckPart2">[search for examples]</a>

