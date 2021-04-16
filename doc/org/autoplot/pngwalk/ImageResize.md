# org.autoplot.pngwalk.ImageResizefirst from http://today.java.net/pub/a/today/2007/04/03/perils-of-image-getscaledinstance.html
 resize taken from http://www.componenthouse.com/article-20
ImageResize( )


***
<a name="logger"></a>
# logger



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

getScaledInstance( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a> img, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> targetWidth, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> targetHeight, Object hint, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> higherQuality ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a><br>
