# org.das2.util.filesystem.FileSystemSettings.Persistence
***
<a name="NONE"></a>
# NONE

No persistence.  No files are cached locally.

***
<a name="SESSION"></a>
# SESSION

Within a session, files are cached locally.  This is the default.

***
<a name="EXPIRES"></a>
# EXPIRES

Files persist until a new version is available on the remote cache.

***
<a name="ALWAYS"></a>
# ALWAYS

Files persist indefinitely, and the server is only contacted when a file
 is not available locally.

***
<a name="valueOf"></a>
# valueOf
valueOf( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileSystemSettings/Persistence.html">org.das2.util.filesystem.FileSystemSettings.Persistence</a>



### Parameters:
name - a String

### Returns:
org.das2.util.filesystem.FileSystemSettings.Persistence


<a href="https://github.com/autoplot/dev/search?q=valueOf&unscoped_q=valueOf">[search for examples]</a>

***
<a name="values"></a>
# values
values(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileSystemSettings/Persistence.html">org.das2.util.filesystem.FileSystemSettings.Persistence</a>



### Returns:
org.das2.util.filesystem.FileSystemSettings.Persistence[]


<a href="https://github.com/autoplot/dev/search?q=values&unscoped_q=values">[search for examples]</a>

