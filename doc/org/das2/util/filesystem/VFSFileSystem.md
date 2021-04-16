# org.das2.util.filesystem.VFSFileSystemFileSystem provides additional abstraction to Apache VFS to implement das2 FileSystems, and provide
 SFTP access.
***
<a name="close"></a>
# close
close(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=close&unscoped_q=close">[search for examples]</a>

***
<a name="createVFSFileSystem"></a>
# createVFSFileSystem
createVFSFileSystem( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> root ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/VFSFileSystem.html">org.das2.util.filesystem.VFSFileSystem</a>



### Parameters:
root - a URI

### Returns:
org.das2.util.filesystem.VFSFileSystem


<a href="https://github.com/autoplot/dev/search?q=createVFSFileSystem&unscoped_q=createVFSFileSystem">[search for examples]</a>

createVFSFileSystem( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> root, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> createFolder ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/VFSFileSystem.html">org.das2.util.filesystem.VFSFileSystem</a><br>
***
<a name="getFileObject"></a>
# getFileObject
getFileObject( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> filename ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileObject.html">org.das2.util.filesystem.FileObject</a>



### Parameters:
filename - a String

### Returns:
org.das2.util.filesystem.FileObject


<a href="https://github.com/autoplot/dev/search?q=getFileObject&unscoped_q=getFileObject">[search for examples]</a>

***
<a name="getLocalRoot"></a>
# getLocalRoot
getLocalRoot(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a>



### Returns:
java.io.File


<a href="https://github.com/autoplot/dev/search?q=getLocalRoot&unscoped_q=getLocalRoot">[search for examples]</a>

***
<a name="isDirectory"></a>
# isDirectory
isDirectory( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> filename ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
filename - a String

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isDirectory&unscoped_q=isDirectory">[search for examples]</a>

***
<a name="isLocal"></a>
# isLocal
isLocal(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isLocal&unscoped_q=isLocal">[search for examples]</a>

***
<a name="listDirectory"></a>
# listDirectory
listDirectory( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> directory ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return a list of files and folders in the directory.
 Conventionally, folders are identified with a trailing slash.

### Parameters:
directory - a String

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String[].html">java.lang.String[]</a>


<a href="https://github.com/autoplot/dev/search?q=listDirectory&unscoped_q=listDirectory">[search for examples]</a>

listDirectory( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> directory, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> regex ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
