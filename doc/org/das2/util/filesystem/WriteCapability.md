# org.das2.util.filesystem.WriteCapabilityThe FileObject can be written.
***
<a name="canWrite"></a>
# canWrite
canWrite(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

Test to see if we can write to this file.  This should not
 create a file, only getOutputStream should do this.  
 TODO: someday we'll want a locking mechanism.

### Returns:
true if the file can be created.

<a href="https://github.com/autoplot/dev/search?q=canWrite&unscoped_q=canWrite">[search for examples]</a>

***
<a name="delete"></a>
# delete
delete(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

delete the file

### Returns:
true if the file was deleted.

<a href="https://github.com/autoplot/dev/search?q=delete&unscoped_q=delete">[search for examples]</a>

***
<a name="getOutputStream"></a>
# getOutputStream
getOutputStream(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/io/OutputStream.html">java.io.OutputStream</a>

Get the output stream.  The client who has requested the stream must close the stream.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/io/OutputStream.html">java.io.OutputStream</a>


<a href="https://github.com/autoplot/dev/search?q=getOutputStream&unscoped_q=getOutputStream">[search for examples]</a>

