# org.autoplot.pngwalk.WalkImageA class to manage an image for the PNGWalk tool. Handles downloading and
 thumbnail generation.
WalkImage( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> uri, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> haveThumbs400 )


***
<a name="PROP_STATUS_CHANGE"></a>
# PROP_STATUS_CHANGE



***
<a name="PROP_BADGE_CHANGE"></a>
# PROP_BADGE_CHANGE



***
<a name="THUMB_SIZE"></a>
# THUMB_SIZE



***
<a name="addPropertyChangeListener"></a>
# addPropertyChangeListener
addPropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
listener - a PropertyChangeListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addPropertyChangeListener&unscoped_q=addPropertyChangeListener">[search for examples]</a>

***
<a name="getCaption"></a>
# getCaption
getCaption(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getCaption&unscoped_q=getCaption">[search for examples]</a>

***
<a name="getDatumRange"></a>
# getDatumRange
getDatumRange(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>



### Returns:
org.das2.datum.DatumRange


<a href="https://github.com/autoplot/dev/search?q=getDatumRange&unscoped_q=getDatumRange">[search for examples]</a>

***
<a name="getImage"></a>
# getImage
getImage(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a>

return the image, or the missing image should the image be missing.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a>


<a href="https://github.com/autoplot/dev/search?q=getImage&unscoped_q=getImage">[search for examples]</a>

***
<a name="getInitLoadBirthTime"></a>
# getInitLoadBirthTime
getInitLoadBirthTime(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a>

get the time that the image load was triggered.

### Returns:
the time in millis, to be compared to System.currentTimeMillis.

<a href="https://github.com/autoplot/dev/search?q=getInitLoadBirthTime&unscoped_q=getInitLoadBirthTime">[search for examples]</a>

***
<a name="getSquishedThumbnail"></a>
# getSquishedThumbnail
getSquishedThumbnail(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a>



### Returns:
java.awt.image.BufferedImage


<a href="https://github.com/autoplot/dev/search?q=getSquishedThumbnail&unscoped_q=getSquishedThumbnail">[search for examples]</a>

getSquishedThumbnail( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> loadIfNeeded ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a><br>
***
<a name="getStatus"></a>
# getStatus
getStatus(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/pngwalk/WalkImage/Status.html">org.autoplot.pngwalk.WalkImage.Status</a>



### Returns:
org.autoplot.pngwalk.WalkImage.Status


<a href="https://github.com/autoplot/dev/search?q=getStatus&unscoped_q=getStatus">[search for examples]</a>

***
<a name="getThumbnail"></a>
# getThumbnail
getThumbnail(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a>



### Returns:
java.awt.image.BufferedImage


<a href="https://github.com/autoplot/dev/search?q=getThumbnail&unscoped_q=getThumbnail">[search for examples]</a>

getThumbnail( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> w, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> h, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> waitOk ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a><br>
getThumbnail( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> loadIfNeeded ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a><br>
***
<a name="getThumbnailDimension"></a>
# getThumbnailDimension
getThumbnailDimension( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> loadIfNeeded ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Dimension.html">java.awt.Dimension</a>



### Parameters:
loadIfNeeded - a boolean

### Returns:
java.awt.Dimension


<a href="https://github.com/autoplot/dev/search?q=getThumbnailDimension&unscoped_q=getThumbnailDimension">[search for examples]</a>

***
<a name="getThumbnailImmediately"></a>
# getThumbnailImmediately
getThumbnailImmediately(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

attempt to create the thumbnail on the current thread.  If there is no
 "thumbs400" directory and the image is not yet loaded, then no
 action takes place.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=getThumbnailImmediately&unscoped_q=getThumbnailImmediately">[search for examples]</a>

***
<a name="getUri"></a>
# getUri
getUri(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a>



### Returns:
java.net.URI


<a href="https://github.com/autoplot/dev/search?q=getUri&unscoped_q=getUri">[search for examples]</a>

***
<a name="readImage"></a>
# readImage
readImage( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> f ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a>

return a file, that is never type=0.  This was a bug on Windows.

### Parameters:
f - a File

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a>


<a href="https://github.com/autoplot/dev/search?q=readImage&unscoped_q=readImage">[search for examples]</a>

***
<a name="removePropertyChangeListener"></a>
# removePropertyChangeListener
removePropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
listener - a PropertyChangeListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removePropertyChangeListener&unscoped_q=removePropertyChangeListener">[search for examples]</a>

***
<a name="rotateImage"></a>
# rotateImage
rotateImage( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a> img, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> angle ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a>

rotate an image, unlike the rotate found in ImageDataSource, this will
 resize the image when the rotation is 90 degrees.

### Parameters:
img - the image
<br>angle - the angle to rotate clockwise, in degrees.

### Returns:
the rotated image.

<a href="https://github.com/autoplot/dev/search?q=rotateImage&unscoped_q=rotateImage">[search for examples]</a>

***
<a name="setCaption"></a>
# setCaption
setCaption( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> caption ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
caption - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setCaption&unscoped_q=setCaption">[search for examples]</a>

***
<a name="setDatumRange"></a>
# setDatumRange
setDatumRange( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> dr ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
dr - a DatumRange

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDatumRange&unscoped_q=setDatumRange">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

***
<a name="waitForImage"></a>
# waitForImage
waitForImage(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a>

contain logic which will wait for the image to load.

### Returns:
the image, or missingImage.

<a href="https://github.com/autoplot/dev/search?q=waitForImage&unscoped_q=waitForImage">[search for examples]</a>

