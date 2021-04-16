# org.autoplot.pngwalk.WalkUtil
WalkUtil( )


***
<a name="fileExists"></a>
# fileExists
fileExists( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> surl ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
surl - a String

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=fileExists&unscoped_q=fileExists">[search for examples]</a>

***
<a name="getFilesFor"></a>
# getFilesFor
getFilesFor( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> surl, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> timeRange, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> timeRanges, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> download, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

return an array of URIs that match the spec for the timerange 
 (if provided), limiting the search to this range.

### Parameters:
surl - an Autoplot URI with an aggregation specifier.
<br>timeRange - a string that is parsed to a time range, such as 2001, or null.
<br>timeRanges - list which is populated
<br>download - (is not used)
<br>mon - progress monitor

### Returns:
a list of URIs without the aggregation specifier.

<a href="https://github.com/autoplot/dev/search?q=getFilesFor&unscoped_q=getFilesFor">[search for examples]</a>

***
<a name="resizeImage"></a>
# resizeImage
resizeImage( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a> originalImage, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> width, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> height ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a>

fast resize based on Java2D.  This is lower quality than ScalePerspectiveImageOp, but much faster.

### Parameters:
originalImage - a BufferedImage
<br>width - a int
<br>height - a int

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a>


<a href="https://github.com/autoplot/dev/search?q=resizeImage&unscoped_q=resizeImage">[search for examples]</a>

