# org.das2.util.filesystem.WebFileSystemBase class for HTTP and FTP-based filesystems.  A local cache is kept of
 the files.
***
<a name="LISTING_TIMEOUT_MS"></a>
# LISTING_TIMEOUT_MS

we keep a cached listing in on disk.  This is backed by the website.

***
<a name="MEMORY_LISTING_TIMEOUT_MS"></a>
# MEMORY_LISTING_TIMEOUT_MS

we keep a cached listing in memory for performance.  This is backed by the .listing file.

***
<a name="HTTP_CHECK_TIMESTAMP_LIMIT_MS"></a>
# HTTP_CHECK_TIMESTAMP_LIMIT_MS

timestamp checks will occur no more often than this.

***
<a name="PROP_OFFLINE"></a>
# PROP_OFFLINE

if true, then the remote filesystem is not accessible, but local cache
 copies may be accessed.  See FileSystemSettings.allowOffline

***
<a name="PROP_READ_ONLY_CACHE"></a>
# PROP_READ_ONLY_CACHE

alternate location to check for file before downloading.

***
<a name="addPropertyChangeListener"></a>
# addPropertyChangeListener
addPropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
listener - a PropertyChangeListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addPropertyChangeListener&unscoped_q=addPropertyChangeListener">[search for examples]</a>

***
<a name="cacheListing"></a>
# cacheListing
cacheListing( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> directory, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileSystem/DirectoryEntry.html">org.das2.util.filesystem.FileSystem.DirectoryEntry</a> listing ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
directory - a String
<br>listing - a org.das2.util.filesystem.FileSystem.DirectoryEntry[]

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=cacheListing&unscoped_q=cacheListing">[search for examples]</a>

***
<a name="consumeStream"></a>
# <del>consumeStream</del>
Deprecated: see HtmlUtil.consumeStream.
***
<a name="getDownloadDirectory"></a>
# getDownloadDirectory
getDownloadDirectory(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a>



### Returns:
java.io.File


<a href="https://github.com/autoplot/dev/search?q=getDownloadDirectory&unscoped_q=getDownloadDirectory">[search for examples]</a>

***
<a name="getFileObject"></a>
# getFileObject
getFileObject( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> filename ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileObject.html">org.das2.util.filesystem.FileObject</a>

Return the handle for this file.  This is not the file itself, and 
 accessing this object does not necessarily download the resource.  This will be a 
 container for file metadata, in addition to providing access to the data
 file itself.

### Parameters:
filename - the name of the file within the filesystem.

### Returns:
a FileObject for the file

<a href="https://github.com/autoplot/dev/search?q=getFileObject&unscoped_q=getFileObject">[search for examples]</a>

***
<a name="getLocalName"></a>
# getLocalName
getLocalName( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> file ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the name of the File within the FileSystem, where File is a local
 file within the local copy of the filesystem.

### Parameters:
file - a File

### Returns:
the name within the filesystem

<a href="https://github.com/autoplot/dev/search?q=getLocalName&unscoped_q=getLocalName">[search for examples]</a>

getLocalName( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> url ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
***
<a name="getLocalRoot"></a>
# getLocalRoot
getLocalRoot(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a>



### Returns:
java.io.File


<a href="https://github.com/autoplot/dev/search?q=getLocalRoot&unscoped_q=getLocalRoot">[search for examples]</a>

***
<a name="getLocalRootAbsPath"></a>
# <del>getLocalRootAbsPath</del>
Deprecated: use getLocalRoot().getAbsolutePath()
***
<a name="getOfflineMessage"></a>
# getOfflineMessage
getOfflineMessage(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the reason (if any provided) why the filesystem is offline,

### Returns:
the message for the response code

<a href="https://github.com/autoplot/dev/search?q=getOfflineMessage&unscoped_q=getOfflineMessage">[search for examples]</a>

***
<a name="getOfflineResponseCode"></a>
# getOfflineResponseCode
getOfflineResponseCode(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

if non-zero, the response code (e.g. 403) why the filesystem is offline.

### Returns:
the response code.

<a href="https://github.com/autoplot/dev/search?q=getOfflineResponseCode&unscoped_q=getOfflineResponseCode">[search for examples]</a>

***
<a name="getPartFile"></a>
# getPartFile
getPartFile( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> localFile ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a>

return a name where the download is to be staged.  This will
 be unique for any process.  We make the following assumptions:
 <ul>
 <li> multiple Java processes will be using and modifying the file database.
 <li> java processes may be on different machines
 <li> an ID conflict may occur should two processes have the same UID, hostname, and are started at the same clock time millisecond.
 </ul>
 See https://sourceforge.net/p/autoplot/bugs/1301/

### Parameters:
localFile - a File

### Returns:
the temporary filename to use.

<a href="https://github.com/autoplot/dev/search?q=getPartFile&unscoped_q=getPartFile">[search for examples]</a>

***
<a name="getProtocol"></a>
# getProtocol
getProtocol(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/WebProtocol.html">org.das2.util.filesystem.WebProtocol</a>

return the protocol object, which allows access to the metadata.  This
 may go away, so do not depend on this for production code.

### Returns:
the protocol object.

<a href="https://github.com/autoplot/dev/search?q=getProtocol&unscoped_q=getProtocol">[search for examples]</a>

***
<a name="getReadOnlyCache"></a>
# getReadOnlyCache
getReadOnlyCache(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a>



### Returns:
java.io.File


<a href="https://github.com/autoplot/dev/search?q=getReadOnlyCache&unscoped_q=getReadOnlyCache">[search for examples]</a>

***
<a name="getRootURL"></a>
# getRootURL
getRootURL(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a>

return the root of the filesystem as a URL.
 Since the root is stored as a URI and "ftp://jbf@mysite.com:@ftpproxy.net/temp/" is a legal address, check for this case.

### Returns:
the root of the filesystem as a URL.

<a href="https://github.com/autoplot/dev/search?q=getRootURL&unscoped_q=getRootURL">[search for examples]</a>

***
<a name="getURI"></a>
# getURI
getURI( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> filename ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a>

return the URI for the internal filename

### Parameters:
filename - internal filename

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a>


<a href="https://github.com/autoplot/dev/search?q=getURI&unscoped_q=getURI">[search for examples]</a>

***
<a name="getURL"></a>
# getURL
getURL( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> filename ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a>

return the URL for the internal filename

### Parameters:
filename - internal filename

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a>


<a href="https://github.com/autoplot/dev/search?q=getURL&unscoped_q=getURL">[search for examples]</a>

***
<a name="isAppletMode"></a>
# isAppletMode
isAppletMode(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isAppletMode&unscoped_q=isAppletMode">[search for examples]</a>

***
<a name="isDirectory"></a>
# isDirectory
isDirectory( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> filename ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the name refers to a directory, not a file.

### Parameters:
filename - a String

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>


<a href="https://github.com/autoplot/dev/search?q=isDirectory&unscoped_q=isDirectory">[search for examples]</a>

***
<a name="isListingCached"></a>
# isListingCached
isListingCached( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> directory ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the listing file (.listing) is available in the 
 file system cache, and is still fresh.  LISTING_TIMEOUT_MS controls
 the freshness, where files older than LISTING_TIMEOUT_MS milliseconds
 will not be used.  Note the timestamp on the file comes from the server
 providing the listing, so the age may be negative when clocks are not
 synchronized.

### Parameters:
directory - a String

### Returns:
true if the listing is cached.

<a href="https://github.com/autoplot/dev/search?q=isListingCached&unscoped_q=isListingCached">[search for examples]</a>

***
<a name="isOffline"></a>
# isOffline
isOffline(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isOffline&unscoped_q=isOffline">[search for examples]</a>

***
<a name="listDirectory"></a>
# listDirectory
listDirectory( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> directory ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the directory listing for the name.

### Parameters:
directory - a String

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String[].html">java.lang.String[]</a>


<a href="https://github.com/autoplot/dev/search?q=listDirectory&unscoped_q=listDirectory">[search for examples]</a>

listDirectory( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> directory, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> regex ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
***
<a name="localRoot"></a>
# localRoot
localRoot( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> root ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a>

return the local root for the URI.

### Parameters:
root - the URI such as http://das2.org/data/

### Returns:
/home/jbf/autoplot_data/fscache/http/das2.org/data/

<a href="https://github.com/autoplot/dev/search?q=localRoot&unscoped_q=localRoot">[search for examples]</a>

***
<a name="maybeUpdateDirectoryEntry"></a>
# maybeUpdateDirectoryEntry
maybeUpdateDirectoryEntry( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> filename, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> force ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileSystem/DirectoryEntry.html">org.das2.util.filesystem.FileSystem.DirectoryEntry</a>

trigger an update of the in-memory listing, or check to see if it is in memory.

### Parameters:
filename - the particular file for which we need a listing.
<br>force - if true, then list if it isn't available.

### Returns:
null if the listing is not available, or if the element is not in the folder, the DirectoryEntry otherwise.

<a href="https://github.com/autoplot/dev/search?q=maybeUpdateDirectoryEntry&unscoped_q=maybeUpdateDirectoryEntry">[search for examples]</a>

***
<a name="removePropertyChangeListener"></a>
# removePropertyChangeListener
removePropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
listener - a PropertyChangeListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removePropertyChangeListener&unscoped_q=removePropertyChangeListener">[search for examples]</a>

***
<a name="resetListCache"></a>
# resetListCache
resetListCache( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> directory ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

From FTPBeanFileSystem.

### Parameters:
directory - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=resetListCache&unscoped_q=resetListCache">[search for examples]</a>

***
<a name="resetListingCache"></a>
# resetListingCache
resetListingCache(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

reset the .listing files and the ram-memory caches.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=resetListingCache&unscoped_q=resetListingCache">[search for examples]</a>

***
<a name="setAppletMode"></a>
# setAppletMode
setAppletMode( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> applet ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
applet - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setAppletMode&unscoped_q=setAppletMode">[search for examples]</a>

***
<a name="setOffline"></a>
# setOffline
setOffline( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> offline ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
offline - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setOffline&unscoped_q=setOffline">[search for examples]</a>

***
<a name="setReadOnlyCache"></a>
# setReadOnlyCache
setReadOnlyCache( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> f ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
f - a File

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setReadOnlyCache&unscoped_q=setReadOnlyCache">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

