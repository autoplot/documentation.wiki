# org.autoplot.imagedatasource.ImageDataSource
ImageDataSource( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> uri )


***
<a name="CHANNEL_HUE"></a>
# CHANNEL_HUE



***
<a name="CHANNEL_SATURATION"></a>
# CHANNEL_SATURATION



***
<a name="CHANNEL_VALUE"></a>
# CHANNEL_VALUE



***
<a name="getDataSet"></a>
# getDataSet
getDataSet( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>



### Parameters:
mon - a ProgressMonitor

### Returns:
org.das2.qds.QDataSet


<a href="https://github.com/autoplot/dev/search?q=getDataSet&unscoped_q=getDataSet">[search for examples]</a>

***
<a name="getJpegExifMetaData"></a>
# getJpegExifMetaData
getJpegExifMetaData( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>

read useful JPG metadata, such as the Orientation.  This also looks to see if GPS
 metadata is available.

### Parameters:
mon - a ProgressMonitor

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>


<a href="https://github.com/autoplot/dev/search?q=getJpegExifMetaData&unscoped_q=getJpegExifMetaData">[search for examples]</a>

getJpegExifMetaData( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a> in ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a><br>
***
<a name="getMetadata"></a>
# getMetadata
getMetadata( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>



### Parameters:
mon - a ProgressMonitor

### Returns:
java.util.Map


<a href="https://github.com/autoplot/dev/search?q=getMetadata&unscoped_q=getMetadata">[search for examples]</a>

***
<a name="getRange"></a>
# getRange
getRange( <a href="https://docs.oracle.com/javase/9/docs/api/JSONObject.html">JSONObject</a> axis ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>



### Parameters:
axis - a JSONObject

### Returns:
org.das2.qds.QDataSet


<a href="https://github.com/autoplot/dev/search?q=getRange&unscoped_q=getRange">[search for examples]</a>

***
<a name="rotateImage"></a>
# rotateImage
rotateImage( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a> image, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> drot, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a> dest ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a>

rotate the image.

### Parameters:
image - a BufferedImage
<br>drot - rotate this many degrees clockwise
<br>dest - the target BufferedImage or null if one should be created, the same size as the original, regardless of rotation.

### Returns:
the created bufferedImage

<a href="https://github.com/autoplot/dev/search?q=rotateImage&unscoped_q=rotateImage">[search for examples]</a>

