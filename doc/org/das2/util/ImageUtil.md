# org.das2.util.ImageUtilUtilities for image files and images.
ImageUtil( )


***
<a name="getJSONMetadata"></a>
# getJSONMetadata
getJSONMetadata( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> file ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the node containing JSON metadata showing where the plots are in images
 produced by the Autoplot Das2 library.

### Parameters:
file - the png file.

### Returns:
null or the JSON describing the image.  See http://autoplot.org/developer.richPng

<a href="https://github.com/autoplot/dev/search?q=getJSONMetadata&unscoped_q=getJSONMetadata">[search for examples]</a>

***
<a name="getScaledInstance"></a>
# getScaledInstance
getScaledInstance( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a> img, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> thumbSize ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a>

convenient typical use.

### Parameters:
img - image to resize.
<br>thumbSize - corner-to-corner size, preserving aspect ratio.

### Returns:
buffered image that is thumbSize across.

<a href="https://github.com/autoplot/dev/search?q=getScaledInstance&unscoped_q=getScaledInstance">[search for examples]</a>

getScaledInstance( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a> img, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> width, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> height, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> pad ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a><br>
getScaledInstance( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a> img, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> targetWidth, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> targetHeight, Object hint, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> higherQuality ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a><br>
