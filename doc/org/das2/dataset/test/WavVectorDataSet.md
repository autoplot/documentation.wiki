# org.das2.dataset.test.WavVectorDataSetWraps .wav file as a VectorDataSet.  The dataset will have a set of data planes
 for each channel identified channel0, channel1, and so on.  The x values are
 elapsed time, and the y units are dimensionless and normalized to 0.0 to +1.0.
***
<a name="createFromFile"></a>
# createFromFile
createFromFile( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> wavFile ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/test/WavVectorDataSet.html">org.das2.dataset.test.WavVectorDataSet</a>



### Parameters:
wavFile - a File

### Returns:
org.das2.dataset.test.WavVectorDataSet


<a href="https://github.com/autoplot/dev/search?q=createFromFile&unscoped_q=createFromFile">[search for examples]</a>

***
<a name="createWavVectorDataSet"></a>
# createWavVectorDataSet
createWavVectorDataSet( <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/ByteBuffer.html">java.nio.ByteBuffer</a> buf, <a href="https://docs.oracle.com/javase/9/docs/api/javax/sound/sampled/AudioFormat.html">javax.sound.sampled.AudioFormat</a> audioFormat ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/test/WavVectorDataSet.html">org.das2.dataset.test.WavVectorDataSet</a>



### Parameters:
buf - a ByteBuffer
<br>audioFormat - a AudioFormat

### Returns:
org.das2.dataset.test.WavVectorDataSet


<a href="https://github.com/autoplot/dev/search?q=createWavVectorDataSet&unscoped_q=createWavVectorDataSet">[search for examples]</a>

***
<a name="getDatum"></a>
# getDatum
getDatum( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>



### Parameters:
i - a int

### Returns:
org.das2.datum.Datum


<a href="https://github.com/autoplot/dev/search?q=getDatum&unscoped_q=getDatum">[search for examples]</a>

***
<a name="getInt"></a>
# getInt
getInt( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Parameters:
i - a int
<br>units - a Units

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getInt&unscoped_q=getInt">[search for examples]</a>

***
<a name="getPlanarView"></a>
# getPlanarView
getPlanarView( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> planeID ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a>



### Parameters:
planeID - a String

### Returns:
org.das2.dataset.DataSet


<a href="https://github.com/autoplot/dev/search?q=getPlanarView&unscoped_q=getPlanarView">[search for examples]</a>

***
<a name="getPlaneIds"></a>
# getPlaneIds
getPlaneIds(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String[]


<a href="https://github.com/autoplot/dev/search?q=getPlaneIds&unscoped_q=getPlaneIds">[search for examples]</a>

***
<a name="getProperties"></a>
# getProperties
getProperties(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>



### Returns:
java.util.Map


<a href="https://github.com/autoplot/dev/search?q=getProperties&unscoped_q=getProperties">[search for examples]</a>

***
<a name="getProperty"></a>
# getProperty
getProperty( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; Object



### Parameters:
name - a String

### Returns:
java.lang.Object


<a href="https://github.com/autoplot/dev/search?q=getProperty&unscoped_q=getProperty">[search for examples]</a>

***
<a name="getXLength"></a>
# getXLength
getXLength(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getXLength&unscoped_q=getXLength">[search for examples]</a>

***
<a name="getXTagDatum"></a>
# getXTagDatum
getXTagDatum( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>



### Parameters:
i - a int

### Returns:
org.das2.datum.Datum


<a href="https://github.com/autoplot/dev/search?q=getXTagDatum&unscoped_q=getXTagDatum">[search for examples]</a>

***
<a name="getXTagDouble"></a>
# getXTagDouble
getXTagDouble( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
i - a int
<br>units - a Units

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=getXTagDouble&unscoped_q=getXTagDouble">[search for examples]</a>

***
<a name="getXTagInt"></a>
# getXTagInt
getXTagInt( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Parameters:
i - a int
<br>units - a Units

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getXTagInt&unscoped_q=getXTagInt">[search for examples]</a>

***
<a name="getXUnits"></a>
# getXUnits
getXUnits(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a>



### Returns:
org.das2.datum.Units


<a href="https://github.com/autoplot/dev/search?q=getXUnits&unscoped_q=getXUnits">[search for examples]</a>

***
<a name="getYUnits"></a>
# getYUnits
getYUnits(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a>



### Returns:
org.das2.datum.Units


<a href="https://github.com/autoplot/dev/search?q=getYUnits&unscoped_q=getYUnits">[search for examples]</a>

