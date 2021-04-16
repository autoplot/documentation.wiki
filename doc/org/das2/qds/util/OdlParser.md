# org.das2.qds.util.OdlParserTool for parsing ODL found at the top of .sts files.
OdlParser( )


***
<a name="readOdl"></a>
# readOdl
readOdl( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/BufferedReader.html">java.io.BufferedReader</a> r ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

read the ODL off the top of the file, returning the ODL
 in a string and leaving the InputStream pointed at the 
 line following the ODL.

### Parameters:
r - reader for the file which starts with ODL.  The reader will be left pointing at the first non-ODL line.

### Returns:
the ODL header.

<a href="https://github.com/autoplot/dev/search?q=readOdl&unscoped_q=readOdl">[search for examples]</a>

