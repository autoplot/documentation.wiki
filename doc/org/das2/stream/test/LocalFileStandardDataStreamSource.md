# org.das2.stream.test.LocalFileStandardDataStreamSource
LocalFileStandardDataStreamSource( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> file )
Creates a new instance of LocalFileStandardDataStreamSource

***
<a name="getInputStream"></a>
# getInputStream
getInputStream( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/client/StreamDataSetDescriptor.html">org.das2.client.StreamDataSetDescriptor</a> dsd, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> start, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> end ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a>



### Parameters:
dsd - a StreamDataSetDescriptor
<br>start - a Datum
<br>end - a Datum

### Returns:
java.io.InputStream


<a href="https://github.com/autoplot/dev/search?q=getInputStream&unscoped_q=getInputStream">[search for examples]</a>

***
<a name="getReducedInputStream"></a>
# getReducedInputStream
getReducedInputStream( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/client/StreamDataSetDescriptor.html">org.das2.client.StreamDataSetDescriptor</a> dsd, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> start, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> end, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> timeResolution ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a>



### Parameters:
dsd - a StreamDataSetDescriptor
<br>start - a Datum
<br>end - a Datum
<br>timeResolution - a Datum

### Returns:
java.io.InputStream


<a href="https://github.com/autoplot/dev/search?q=getReducedInputStream&unscoped_q=getReducedInputStream">[search for examples]</a>

***
<a name="newDataSetDescriptor"></a>
# newDataSetDescriptor
newDataSetDescriptor( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> map ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSetDescriptor.html">org.das2.dataset.DataSetDescriptor</a>



### Parameters:
map - a java.util.Map

### Returns:
org.das2.dataset.DataSetDescriptor


<a href="https://github.com/autoplot/dev/search?q=newDataSetDescriptor&unscoped_q=newDataSetDescriptor">[search for examples]</a>

***
<a name="reset"></a>
# reset
reset(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=reset&unscoped_q=reset">[search for examples]</a>

