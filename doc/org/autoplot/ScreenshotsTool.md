# org.autoplot.ScreenshotsToolJeremy's experiment that will create automatic documentation.
 This is intended to provide a means for users to more easily communicate and 
 to make it easier to create documentation.
 
 This is being modified a bit, namely to delay work such as screening
 private regions, to improve responsiveness and to allow the user the option
 of screening or not.
ScreenshotsTool( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Window.html">java.awt.Window</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> outLocationFolder )
create a new ScreenshotsTool, which will write screenshots to the location.

ScreenshotsTool( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Window.html">java.awt.Window</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> outLocationFolder, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> clearFolder )
create a new ScreenshotsTool, which will write screenshots to the location.  The
 output folder must not exist or be empty, or clearFolder must be set to true.
 This is created and then pushed to the event stack, so that screenshots will
 be taken when activity occurs (see start which manages this), or will takePicture
 is called to manually take screenshots (e.g. from scripts).  When the
 session is done, requestFinish is called to clean up.

***
<a name="dispatchEvent"></a>
# dispatchEvent
dispatchEvent( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/AWTEvent.html">java.awt.AWTEvent</a> theEvent ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
theEvent - a AWTEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=dispatchEvent&unscoped_q=dispatchEvent">[search for examples]</a>

***
<a name="getScreenShot"></a>
# getScreenShot
getScreenShot(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a>

get a screenshot of the display Autoplot's main UI is running within.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a>


<a href="https://github.com/autoplot/dev/search?q=getScreenShot&unscoped_q=getScreenShot">[search for examples]</a>

getScreenShot( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> active ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a><br>
***
<a name="getScreenShotNoPointer"></a>
# getScreenShotNoPointer
getScreenShotNoPointer(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a>

get a screenshot of the display Autoplot's main UI is running within, but without the pointer.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a>


<a href="https://github.com/autoplot/dev/search?q=getScreenShotNoPointer&unscoped_q=getScreenShotNoPointer">[search for examples]</a>

***
<a name="getTrim"></a>
# getTrim
getTrim( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> root, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> monitor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Rectangle.html">java.awt.Rectangle</a>

return the common bounding rectangle to all png images in the directory.

### Parameters:
root - folder containing png images.
<br>monitor - progress monitor for the task

### Returns:
the rectangle common to all images.
### See Also:
<a href='#getTrim'>getTrim(java.awt.image.BufferedImage)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=getTrim&unscoped_q=getTrim">[search for examples]</a>

getTrim( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a> source ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Rectangle.html">java.awt.Rectangle</a><br>
***
<a name="requestFinish"></a>
# requestFinish
requestFinish( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> trimAll ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

This was introduced to provide a method for Jemmy tests to record videos 
 (so that videos are tested), but it looks like this won't work.  However
 this would probably be useful from scripts, so I will leave it.

### Parameters:
trimAll - trim off the portions of all screenshots which are not used.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=requestFinish&unscoped_q=requestFinish">[search for examples]</a>

***
<a name="start"></a>
# start
start( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Window.html">java.awt.Window</a> parent ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

start should be called from the event thread.

### Parameters:
parent - the device

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=start&unscoped_q=start">[search for examples]</a>

***
<a name="takePicture"></a>
# takePicture
takePicture( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> id ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

manually trigger a screenshot, which is put in the output directory.

### Parameters:
id - user-provided id (&le; 99999) for the image, which is the last part of the filename.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=takePicture&unscoped_q=takePicture">[search for examples]</a>

takePicture( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> id, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> caption ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
takePicture( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> id, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> caption, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> c, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Point.html">java.awt.Point</a> p, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> buttons ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="trim"></a>
# trim
trim( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a> image ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a>

trim off the excess white to make a smaller image

### Parameters:
image - a BufferedImage

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a>


<a href="https://github.com/autoplot/dev/search?q=trim&unscoped_q=trim">[search for examples]</a>

trim( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a> image, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Rectangle.html">java.awt.Rectangle</a> r ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a><br>
***
<a name="trimAll"></a>
# trimAll
trimAll( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> dir ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

find the common trim bounding box and trim all the images in the directory.

### Parameters:
dir - a File

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=trimAll&unscoped_q=trimAll">[search for examples]</a>

trimAll( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> dir, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Rectangle.html">java.awt.Rectangle</a> r, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> monitor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
