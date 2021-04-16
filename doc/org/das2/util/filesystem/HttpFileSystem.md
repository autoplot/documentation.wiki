# org.das2.util.filesystem.HttpFileSystemMake a web folder accessible.  This assumes listings are provided in html form by requesting links ending in a slash.
 For example, http://autoplot.org/data/pngwalk/.  Links to resources "outside" of the filesystem are not considered part of
 the filesystem.  Again, this assumes listings are HTML content, and I suspect this will be changing (xml+client-side-xslt)...
***
<a name="createHttpFileSystem"></a>
# createHttpFileSystem
createHttpFileSystem( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> rooturi ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/HttpFileSystem.html">org.das2.util.filesystem.HttpFileSystem</a>

Create a filesystem from the URI.  Note "user@" will be added to the 
 URI if credentials are needed and added automatically.

### Parameters:
rooturi - a URI

### Returns:
the filesystem.

<a href="https://github.com/autoplot/dev/search?q=createHttpFileSystem&unscoped_q=createHttpFileSystem">[search for examples]</a>

***
<a name="isDirectory"></a>
# isDirectory
isDirectory( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> filename ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

dumb method looks for / in parent directory's listing.  Since we have
 to list the parent, then IOException can be thrown.

### Parameters:
filename - a String

### Returns:
true if the name appears to be a directory (folder).

<a href="https://github.com/autoplot/dev/search?q=isDirectory&unscoped_q=isDirectory">[search for examples]</a>

***
<a name="isRegexNoWild"></a>
# isRegexNoWild
isRegexNoWild( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> regex ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the regular expression for the file is actually a single
 file with no wildcards.  This is tricky because for years a single period
 (".") has been left in the name, so that "." matches ".", and really 
 screen.png would match screen_png.  To contain this logic, this routine
 is introduced.  Presently it just checks for "screen.png" so that a 
 pngwalk of each screenshot (http://autoplot.org/jnlp/v$x/screen.png) can
 be made, which is useful when looking for old versions.

### Parameters:
regex - a String

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>


<a href="https://github.com/autoplot/dev/search?q=isRegexNoWild&unscoped_q=isRegexNoWild">[search for examples]</a>

***
<a name="listDirectory"></a>
# listDirectory
listDirectory( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> directory ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

list the directory, using the cached entry from listDirectoryFromMemory, or
 by HtmlUtil.getDirectoryListing.  If there is a ro_cache, then add extra entries from here as well.
 Note the following extentions are hidden: .css, .php, .jnlp, .part.

### Parameters:
directory - name within the filesystem

### Returns:
names within the directory

<a href="https://github.com/autoplot/dev/search?q=listDirectory&unscoped_q=listDirectory">[search for examples]</a>

listDirectory( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> directory, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> regex ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
***
<a name="maybeUpdateDirectoryEntry"></a>
# maybeUpdateDirectoryEntry
maybeUpdateDirectoryEntry( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> filename, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> force ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileSystem/DirectoryEntry.html">org.das2.util.filesystem.FileSystem.DirectoryEntry</a>

HTTP listings are really done by querying the single file, so support this by issuing a head request

### Parameters:
filename - filename within the system
<br>force - if true, then guarantee a listing and throw an IOException if it cannot be done.

### Returns:
the DirectoryEntry showing size and date.

<a href="https://github.com/autoplot/dev/search?q=maybeUpdateDirectoryEntry&unscoped_q=maybeUpdateDirectoryEntry">[search for examples]</a>

