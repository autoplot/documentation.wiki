# org.autoplot.netCDF.APIOServiceProviderAPIOServiceProvider adapts Autoplot's data model to NetCDF to allow Autoplot
 URIs to be read into NetCDF.  The property vapuri in the NCML file contains
 an Autoplot URI.  It's been a while since we've played with this (to prove
 the idea), and I'm not sure where example NCML files are found.
APIOServiceProvider( )


***
<a name="close"></a>
# close
close(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=close&unscoped_q=close">[search for examples]</a>

***
<a name="getDetailInfo"></a>
# getDetailInfo
getDetailInfo(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getDetailInfo&unscoped_q=getDetailInfo">[search for examples]</a>

***
<a name="getFileTypeDescription"></a>
# getFileTypeDescription
getFileTypeDescription(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getFileTypeDescription&unscoped_q=getFileTypeDescription">[search for examples]</a>

***
<a name="getFileTypeId"></a>
# getFileTypeId
getFileTypeId(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getFileTypeId&unscoped_q=getFileTypeId">[search for examples]</a>

***
<a name="getFileTypeVersion"></a>
# getFileTypeVersion
getFileTypeVersion(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getFileTypeVersion&unscoped_q=getFileTypeVersion">[search for examples]</a>

***
<a name="isValidFile"></a>
# isValidFile
isValidFile( <a href="https://docs.oracle.com/javase/9/docs/api/RandomAccessFile.html">RandomAccessFile</a> arg0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
arg0 - a RandomAccessFile

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isValidFile&unscoped_q=isValidFile">[search for examples]</a>

***
<a name="open"></a>
# open
open( <a href="https://docs.oracle.com/javase/9/docs/api/RandomAccessFile.html">RandomAccessFile</a> raf, <a href="https://docs.oracle.com/javase/9/docs/api/NetcdfFile.html">NetcdfFile</a> ncfile, <a href="https://docs.oracle.com/javase/9/docs/api/CancelTask.html">CancelTask</a> arg2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
raf - a RandomAccessFile
<br>ncfile - a NetcdfFile
<br>arg2 - a CancelTask

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=open&unscoped_q=open">[search for examples]</a>

***
<a name="readData"></a>
# readData
readData( <a href="https://docs.oracle.com/javase/9/docs/api/Variable.html">Variable</a> variable, <a href="https://docs.oracle.com/javase/9/docs/api/Section.html">Section</a> section ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/Array.html">Array</a>



### Parameters:
variable - a Variable
<br>section - a Section

### Returns:
Array


<a href="https://github.com/autoplot/dev/search?q=readData&unscoped_q=readData">[search for examples]</a>

***
<a name="readSection"></a>
# readSection
readSection( <a href="https://docs.oracle.com/javase/9/docs/api/ParsedSectionSpec.html">ParsedSectionSpec</a> arg0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/Array.html">Array</a>



### Parameters:
arg0 - a ParsedSectionSpec

### Returns:
Array


<a href="https://github.com/autoplot/dev/search?q=readSection&unscoped_q=readSection">[search for examples]</a>

***
<a name="readToByteChannel"></a>
# readToByteChannel
readToByteChannel( <a href="https://docs.oracle.com/javase/9/docs/api/Variable.html">Variable</a> arg0, <a href="https://docs.oracle.com/javase/9/docs/api/Section.html">Section</a> arg1, <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/channels/WritableByteChannel.html">java.nio.channels.WritableByteChannel</a> arg2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a>



### Parameters:
arg0 - a Variable
<br>arg1 - a Section
<br>arg2 - a WritableByteChannel

### Returns:
long


<a href="https://github.com/autoplot/dev/search?q=readToByteChannel&unscoped_q=readToByteChannel">[search for examples]</a>

***
<a name="sync"></a>
# sync
sync(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=sync&unscoped_q=sync">[search for examples]</a>

***
<a name="syncExtend"></a>
# syncExtend
syncExtend(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=syncExtend&unscoped_q=syncExtend">[search for examples]</a>

***
<a name="toStringDebug"></a>
# toStringDebug
toStringDebug( Object arg0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Parameters:
arg0 - a Object

### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toStringDebug&unscoped_q=toStringDebug">[search for examples]</a>

