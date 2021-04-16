# org.das2.util.filesystem.FileSystemFilesystems provide an abstraction layer so that clients can access
 any hierarchy of files in a implementation-independent way.  For example,
 remote filesystems accessible via HTTP are accessible through the same
 interface as a local filesystem.
***
<a name="PROP_CASE_INSENSITIVE"></a>
# PROP_CASE_INSENSITIVE

Boolean.TRUE if the filesystem ignores case, such as Windows local filesystem.

***
<a name="NULL"></a>
# NULL

result from failed listing, etc.

***
<a name="create"></a>
# <del>create</del>
Deprecated: use create( URI root ) instead.
create( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileSystem.html">org.das2.util.filesystem.FileSystem</a><br>
create( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileSystem.html">org.das2.util.filesystem.FileSystem</a><br>
create( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> root, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileSystem.html">org.das2.util.filesystem.FileSystem</a><br>
create( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> root ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileSystem.html">org.das2.util.filesystem.FileSystem</a><br>
create( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> root, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileSystem.html">org.das2.util.filesystem.FileSystem</a><br>
***
<a name="createFileSystem"></a>
# createFileSystem
createFileSystem( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> directory ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileSystem.html">org.das2.util.filesystem.FileSystem</a>

create a new filesystem that is a part of this filesystem, rooted at
 directory.

### Parameters:
directory - subdirectory within the filesystem.

### Returns:
the new FileSystem

<a href="https://github.com/autoplot/dev/search?q=createFileSystem&unscoped_q=createFileSystem">[search for examples]</a>

***
<a name="getExceptionHandler"></a>
# getExceptionHandler
getExceptionHandler(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/ExceptionHandler.html">org.das2.util.ExceptionHandler</a>

return the exception handler.

### Returns:
the exception handler.

<a href="https://github.com/autoplot/dev/search?q=getExceptionHandler&unscoped_q=getExceptionHandler">[search for examples]</a>

***
<a name="getFileObject"></a>
# getFileObject
getFileObject( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> filename ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileObject.html">org.das2.util.filesystem.FileObject</a>

return the FileObject that corresponds to the name.

### Parameters:
filename - the file name within the filesystem

### Returns:
the FileObject

<a href="https://github.com/autoplot/dev/search?q=getFileObject&unscoped_q=getFileObject">[search for examples]</a>

***
<a name="getListing"></a>
# getListing
getListing( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileSystem/DirectoryEntry.html">org.das2.util.filesystem.FileSystem.DirectoryEntry</a> des ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

part of the refactoring to cache time stamps as well, this convenience method returns the old string.
 This returns des.name, plus '/' if it's a directory.

### Parameters:
des - array of directory entries.

### Returns:
des.name, and

<a href="https://github.com/autoplot/dev/search?q=getListing&unscoped_q=getListing">[search for examples]</a>

getListing( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> des ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
***
<a name="getLocalRoot"></a>
# getLocalRoot
getLocalRoot(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a>

return the folder that is a local copy of the filesystem. 
 For LocalFilesystem, this is the same as the filesystem.  For remote
 filesystems, this is a folder within their home directory.  
 Note File.getAbsolutePath() returns the string representation of this root.

### Returns:
the folder that is a local copy of the filesystem.

<a href="https://github.com/autoplot/dev/search?q=getLocalRoot&unscoped_q=getLocalRoot">[search for examples]</a>

***
<a name="getProperty"></a>
# getProperty
getProperty( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; Object

return a filesystem property, such as PROP_CASE_INSENSITIVE.

### Parameters:
name - property name, e.g. PROP_CASE_INSENSITIVE

### Returns:
the property value, e.g. Boolean.TRUE

<a href="https://github.com/autoplot/dev/search?q=getProperty&unscoped_q=getProperty">[search for examples]</a>

***
<a name="getRootURI"></a>
# getRootURI
getRootURI(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a>

return the URI identifying the root of the filesystem.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a>


<a href="https://github.com/autoplot/dev/search?q=getRootURI&unscoped_q=getRootURI">[search for examples]</a>

***
<a name="isDirectory"></a>
# isDirectory
isDirectory( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> filename ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the name is a directory.

### Parameters:
filename - the name

### Returns:
true if the name is a directory.

<a href="https://github.com/autoplot/dev/search?q=isDirectory&unscoped_q=isDirectory">[search for examples]</a>

***
<a name="listDirectory"></a>
# listDirectory
listDirectory( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> directory ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

returns a list of the names of the files in a directory.  Names ending
 in "/" are themselves directories, and the "/" is not part of the name.
 This is optional, and a directory may or may not be tagged with the trailing
 slash.

### Parameters:
directory - the directory name within the filesystem.

### Returns:
list of files and folders within the filesystem.

<a href="https://github.com/autoplot/dev/search?q=listDirectory&unscoped_q=listDirectory">[search for examples]</a>

listDirectory( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> directory, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> monitor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
listDirectory( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> directory, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> regex ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
listDirectory( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> directory, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> regex, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> monitor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
***
<a name="listDirectoryDeep"></a>
# listDirectoryDeep
listDirectoryDeep( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> directory, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> regex ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

do a deep listing of directories, resolving wildcards along the way.  Note this
 can be quite expensive, so be careful when levels are too deep.

### Parameters:
directory - location within the filesystem.
<br>regex - regular expression (.*\.dat) (not a glob like *.dat).

### Returns:
the entire path of each matching name, including the directory within the filesystem.

<a href="https://github.com/autoplot/dev/search?q=listDirectoryDeep&unscoped_q=listDirectoryDeep">[search for examples]</a>

***
<a name="peek"></a>
# peek
peek( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> root ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileSystem.html">org.das2.util.filesystem.FileSystem</a>

allow factories to peek, so they can see if there is a parent that is offline.

### Parameters:
root - the URI

### Returns:
null if not existing, or the filesystem for the URI.

<a href="https://github.com/autoplot/dev/search?q=peek&unscoped_q=peek">[search for examples]</a>

***
<a name="peekInstances"></a>
# peekInstances
peekInstances(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileSystem.html">org.das2.util.filesystem.FileSystem</a>

return a copy of all cached filesystems

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileSystem[].html">org.das2.util.filesystem.FileSystem[]</a>


<a href="https://github.com/autoplot/dev/search?q=peekInstances&unscoped_q=peekInstances">[search for examples]</a>

***
<a name="recreate"></a>
# recreate
recreate( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> root ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileSystem.html">org.das2.util.filesystem.FileSystem</a>

creates a FileSystem, removing and recreating it if it was in the cache.

### Parameters:
root - a URI

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileSystem.html">org.das2.util.filesystem.FileSystem</a>


<a href="https://github.com/autoplot/dev/search?q=recreate&unscoped_q=recreate">[search for examples]</a>

recreate( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> root, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileSystem.html">org.das2.util.filesystem.FileSystem</a><br>
***
<a name="registerFileSystemFactory"></a>
# registerFileSystemFactory
registerFileSystemFactory( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> proto, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileSystemFactory.html">org.das2.util.filesystem.FileSystemFactory</a> factory ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

register a code for handling a filesystem type.  For example, an
 FTP implementation can be registered to handle URIs like "ftp://autoplot.org/"

### Parameters:
proto - protocol identifier, like "ftp" "http" or "sftp"
<br>factory - the factory which will handle the URI.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=registerFileSystemFactory&unscoped_q=registerFileSystemFactory">[search for examples]</a>

***
<a name="reset"></a>
# reset
reset(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

remove all the cached FileSystem instances.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=reset&unscoped_q=reset">[search for examples]</a>

reset( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileSystem.html">org.das2.util.filesystem.FileSystem</a> fs ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="setExceptionHandler"></a>
# setExceptionHandler
setExceptionHandler( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/ExceptionHandler.html">org.das2.util.ExceptionHandler</a> eh ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the exception handler that is called when exceptions occur.

### Parameters:
eh - the exception handler.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setExceptionHandler&unscoped_q=setExceptionHandler">[search for examples]</a>

***
<a name="settings"></a>
# settings
settings(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileSystemSettings.html">org.das2.util.filesystem.FileSystemSettings</a>

access the file system settings.

### Returns:
the single settings object.

<a href="https://github.com/autoplot/dev/search?q=settings&unscoped_q=settings">[search for examples]</a>

***
<a name="splitUrl"></a>
# splitUrl
splitUrl( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> surl ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

returns a String[5]:<code><pre>
   [0] is proto "http://"
   [1] will be the host
   [2] is proto + path
   [3] is proto + path + file
   [4] is file ext
   [5] is params, not including ?.
 </pre></code>
 The URL must start with one of file:, ftp://, http://, https://, sftp://
 and "c:" is interpreted as "file:///c:..."

### Parameters:
surl - a URL string to parse.

### Returns:
the parsed URL.

<a href="https://github.com/autoplot/dev/search?q=splitUrl&unscoped_q=splitUrl">[search for examples]</a>

***
<a name="toCanonicalFilename"></a>
# toCanonicalFilename
toCanonicalFilename( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> filename ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

returns the canonical name /a/b/c.dat of a string that
 may contain backslashes and might not have the leading /
 and trailing slashes.  Also, double slashes (//) are
 removed.  Even for Windows files, forward slashes are used.

### Parameters:
filename - name

### Returns:
name with \ converted to /, etc.

<a href="https://github.com/autoplot/dev/search?q=toCanonicalFilename&unscoped_q=toCanonicalFilename">[search for examples]</a>

***
<a name="toCanonicalFolderName"></a>
# toCanonicalFolderName
toCanonicalFolderName( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

returns the canonical name (/a/b/) of a string that
 may contain backslashes and might not have the leading /
 and trailing slashes.  Also, double slashes (//) are
 removed.  Note this is the name of the FileObject
 within the FileSystem.

### Parameters:
name - folder name

### Returns:
name with \ converted to /, etc.

<a href="https://github.com/autoplot/dev/search?q=toCanonicalFolderName&unscoped_q=toCanonicalFolderName">[search for examples]</a>

