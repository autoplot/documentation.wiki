# org.das2.util.filesystem.VFSFileObjectThis class is part of a wrapper for the Apache Commons VFS.

 NOTE: At the moment, many situations where the Commons VFS throws a FileSystemException
 will result in a RuntimeException from this code.  A better way of handling these
 exceptions should probably be found.
***
<a name="canRead"></a>
# canRead
canRead(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=canRead&unscoped_q=canRead">[search for examples]</a>

***
<a name="canWrite"></a>
# canWrite
canWrite(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=canWrite&unscoped_q=canWrite">[search for examples]</a>

***
<a name="close"></a>
# close
close(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=close&unscoped_q=close">[search for examples]</a>

***
<a name="createFile"></a>
# createFile
createFile(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Create the file named by this VFSFileObject. Also creates any necessary
 ancestor folders.  Does nothing if file already exists and is a file (not a folder).

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=createFile&unscoped_q=createFile">[search for examples]</a>

***
<a name="createFolder"></a>
# createFolder
createFolder(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Create a folder named by this VFSFileObject.  This method will also create
 any necessary ancestor folders.  Does nothing if the folder already exists.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=createFolder&unscoped_q=createFolder">[search for examples]</a>

***
<a name="delete"></a>
# delete
delete(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Deletes the file.  Does nothing if the file doesn't exist or is a non-empty folder.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=delete&unscoped_q=delete">[search for examples]</a>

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



### Parameters:
monitor - a ProgressMonitor

### Returns:
java.nio.channels.ReadableByteChannel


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



### Parameters:
monitor - a ProgressMonitor

### Returns:
java.io.File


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
<a name="getOutputStream"></a>
# getOutputStream
getOutputStream( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> append ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/io/OutputStream.html">java.io.OutputStream</a>



### Parameters:
append - a boolean

### Returns:
java.io.OutputStream


<a href="https://github.com/autoplot/dev/search?q=getOutputStream&unscoped_q=getOutputStream">[search for examples]</a>

***
<a name="getParent"></a>
# getParent
getParent(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileObject.html">org.das2.util.filesystem.FileObject</a>



### Returns:
org.das2.util.filesystem.FileObject


<a href="https://github.com/autoplot/dev/search?q=getParent&unscoped_q=getParent">[search for examples]</a>

***
<a name="getSize"></a>
# getSize
getSize(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a>



### Returns:
long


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



### Returns:
boolean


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

