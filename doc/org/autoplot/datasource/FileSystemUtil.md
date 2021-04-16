# org.autoplot.datasource.FileSystemUtilMore abstract filesystem functions.
FileSystemUtil( )


***
<a name="copyFile"></a>
# copyFile
copyFile( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> partFile, <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> targetFile ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

copy the file to a new name.

### Parameters:
partFile - a File
<br>targetFile - a File

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>


<a href="https://github.com/autoplot/dev/search?q=copyFile&unscoped_q=copyFile">[search for examples]</a>

***
<a name="deleteFilesInTree"></a>
# deleteFilesInTree
deleteFilesInTree( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> root, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/FileSystemUtil/Check.html">org.autoplot.datasource.FileSystemUtil.Check</a> shouldDelete ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

deletes all files where shouldDelete returns true and empty 
 folders below root, and root.  If a directory is left empty, then it is also deleted.

### Parameters:
root - the root of the tree to start searching.  If root does not exist, return true!
<br>shouldDelete - an object which returns true if the file should be deleted, or if null is used, then any file is deleted.

### Returns:
true if the operation was successful.
### See Also:
<a href='https://git.uiowa.edu/jbf/autoplot/-/blob/master/doc/org/das2/util/filesystem/FileSystemUtil.md#deleteAllFiles'>org.das2.util.filesystem.FileSystemUtil#deleteAllFiles(java.io.File, java.lang.String)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=deleteFilesInTree&unscoped_q=deleteFilesInTree">[search for examples]</a>

***
<a name="doDownload"></a>
# <del>doDownload</del>
Deprecated: use DataSetURI.getFile instead
***
<a name="getNameRelativeTo"></a>
# getNameRelativeTo
getNameRelativeTo( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileSystem.html">org.das2.util.filesystem.FileSystem</a> fs, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> resource ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Parameters:
fs - a FileSystem
<br>resource - a String

### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getNameRelativeTo&unscoped_q=getNameRelativeTo">[search for examples]</a>

***
<a name="getPresentWorkingDirectory"></a>
# getPresentWorkingDirectory
getPresentWorkingDirectory(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a>

get the current working directory (pwd)

### Returns:
the current working directory.

<a href="https://github.com/autoplot/dev/search?q=getPresentWorkingDirectory&unscoped_q=getPresentWorkingDirectory">[search for examples]</a>

***
<a name="hasParent"></a>
# hasParent
hasParent( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> url ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the file has a parent which is resolvable.

### Parameters:
url - a URL

### Returns:
<pre>
 {@code
 from org.autoplot.datasource import FileSystemUtil
 print FileSystemUtil.hasParent(URL('http://autoplot.org/data/2016/ace_mag_2016_001.cdf'))  # True
 print FileSystemUtil.hasParent(URL('http://autoplot.org/Image:tabs.png'))  # False
 }
 </pre>

<a href="https://github.com/autoplot/dev/search?q=hasParent&unscoped_q=hasParent">[search for examples]</a>

***
<a name="isChildOf"></a>
# isChildOf
isChildOf( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> possibleParent, <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> maybeChild ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the possibleParent is a valid folder tree root, and maybeChild exists within tree.

### Parameters:
possibleParent - parent file.
<br>maybeChild - a file or folder which may exist within possibleParent.

### Returns:
true if possibleParent is a folder containing

<a href="https://github.com/autoplot/dev/search?q=isChildOf&unscoped_q=isChildOf">[search for examples]</a>

***
<a name="isLocalResource"></a>
# isLocalResource
isLocalResource( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> file ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the resource is local, and can therefore be trusted.  
 This was introduced to secure the server, where an Autoplot there could be 
 used to access local resources.  This returns true for file:/ references.
 Note this will also return true for sftp since the reference 
 may utilize keys private to the server.  Note too that a .jyds script
 that is not local could attempt to use local resources.  For this reason
 there is JythonDataSourceFactory.hasLocalReferences.
 
 "upload" is another magic element.  Paths containing "upload" are considered 
 remote.  This is to allow areas where content is uploaded.

### Parameters:
file - an Autoplot URI.

### Returns:
true if the uri is a reference to a local resource.

<a href="https://github.com/autoplot/dev/search?q=isLocalResource&unscoped_q=isLocalResource">[search for examples]</a>

***
<a name="resourceExists"></a>
# resourceExists
resourceExists( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> suri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

checks to see if the resource uri appears to represent an existing
 data source.  false indicates that the resource is known to not exist.
 true indicates that the resource does exist.

### Parameters:
suri - URI, such as http://server.org/data/asciitable.dat

### Returns:
true of the resource exists and can be downloaded.

<a href="https://github.com/autoplot/dev/search?q=resourceExists&unscoped_q=resourceExists">[search for examples]</a>

***
<a name="resourceIsLocal"></a>
# resourceIsLocal
resourceIsLocal( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> suri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

returns true if the resource is already in a local cache.

### Parameters:
suri - the URI containing a file resource.

### Returns:
true if the resource is already in a local cache.

<a href="https://github.com/autoplot/dev/search?q=resourceIsLocal&unscoped_q=resourceIsLocal">[search for examples]</a>

