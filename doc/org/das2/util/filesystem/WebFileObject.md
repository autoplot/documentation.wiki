# org.das2.util.filesystem.WebFileObject
***
<a name="METADATA_FRESH_TIMEOUT_MS"></a>
# METADATA_FRESH_TIMEOUT_MS



***
<a name="canRead"></a>
# canRead
canRead(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=canRead&unscoped_q=canRead">[search for examples]</a>

***
<a name="exists"></a>
# exists
exists(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=exists&unscoped_q=exists">[search for examples]</a>

***
<a name="getChannel"></a>
# getChannel
getChannel( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> monitor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/channels/ReadableByteChannel.html">java.nio.channels.ReadableByteChannel</a>

return a Channel for the resource.  If the resource can be made locally available, a FileChannel is returned.

### Parameters:
monitor - a ProgressMonitor

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/channels/ReadableByteChannel.html">java.nio.channels.ReadableByteChannel</a>


<a href="https://github.com/autoplot/dev/search?q=getChannel&unscoped_q=getChannel">[search for examples]</a>

***
<a name="getChildren"></a>
# getChildren
getChildren(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileObject.html">org.das2.util.filesystem.FileObject</a>



### Returns:
org.das2.util.filesystem.FileObject[]


<a href="https://github.com/autoplot/dev/search?q=getChildren&unscoped_q=getChildren">[search for examples]</a>

***
<a name="getFile"></a>
# getFile
getFile( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> monitor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a>

return the file for the WebFileObject.

### Parameters:
monitor - a ProgressMonitor

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a>


<a href="https://github.com/autoplot/dev/search?q=getFile&unscoped_q=getFile">[search for examples]</a>

***
<a name="getInputStream"></a>
# getInputStream
getInputStream( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> monitor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a>



### Parameters:
monitor - a ProgressMonitor

### Returns:
java.io.InputStream


<a href="https://github.com/autoplot/dev/search?q=getInputStream&unscoped_q=getInputStream">[search for examples]</a>

***
<a name="getNameExt"></a>
# getNameExt
getNameExt(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getNameExt&unscoped_q=getNameExt">[search for examples]</a>

***
<a name="getParent"></a>
# getParent
getParent(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileObject.html">org.das2.util.filesystem.FileObject</a>



### Returns:
a WebFileObject referencing the parent directory.

<a href="https://github.com/autoplot/dev/search?q=getParent&unscoped_q=getParent">[search for examples]</a>

***
<a name="getSize"></a>
# getSize
getSize(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a>

return the fileObject size in bytes.  This may contact the server to get the size, and this
 caches the size.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a>


<a href="https://github.com/autoplot/dev/search?q=getSize&unscoped_q=getSize">[search for examples]</a>

***
<a name="isData"></a>
# isData
isData(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isData&unscoped_q=isData">[search for examples]</a>

***
<a name="isFolder"></a>
# isFolder
isFolder(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isFolder&unscoped_q=isFolder">[search for examples]</a>

***
<a name="isLocal"></a>
# isLocal
isLocal(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

returns true is the file is locally available, meaning clients can 
 call getFile() and the readable File reference will be available in
 interactive time.  For FileObjects from HttpFileSystem, a HEAD request
 is made to ensure that the local file is as new as the website one (when offline=false).

### Returns:
true if the file is local and can be used without web access.

<a href="https://github.com/autoplot/dev/search?q=isLocal&unscoped_q=isLocal">[search for examples]</a>

***
<a name="isReadOnly"></a>
# isReadOnly
isReadOnly(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isReadOnly&unscoped_q=isReadOnly">[search for examples]</a>

***
<a name="isRoot"></a>
# isRoot
isRoot(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isRoot&unscoped_q=isRoot">[search for examples]</a>

***
<a name="lastModified"></a>
# lastModified
lastModified(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Date.html">java.util.Date</a>



### Returns:
java.util.Date


<a href="https://github.com/autoplot/dev/search?q=lastModified&unscoped_q=lastModified">[search for examples]</a>

***
<a name="removeLocalFile"></a>
# removeLocalFile
removeLocalFile(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=removeLocalFile&unscoped_q=removeLocalFile">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

