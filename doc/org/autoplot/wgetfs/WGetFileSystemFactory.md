# org.autoplot.wgetfs.WGetFileSystemFactoryImplemented to relieve all the annoying http problems we see at LANL.  If
 the system is a Mac, then curl is used, otherwise wget is used.  Either
 way, if the system environment property AP_WGET, WGET, AP_CURL, CURL is set
 then the implied executable is used.
WGetFileSystemFactory( )


***
<a name="createFileSystem"></a>
# createFileSystem
createFileSystem( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> root ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileSystem.html">org.das2.util.filesystem.FileSystem</a>



### Parameters:
root - a URI

### Returns:
org.das2.util.filesystem.FileSystem


<a href="https://github.com/autoplot/dev/search?q=createFileSystem&unscoped_q=createFileSystem">[search for examples]</a>

