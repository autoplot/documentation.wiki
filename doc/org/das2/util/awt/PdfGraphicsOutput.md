# org.das2.util.awt.PdfGraphicsOutputsupport writing to PDF.
PdfGraphicsOutput( )
Creates a new instance of PDFGraphicsOutput

***
<a name="READING_FONTS"></a>
# READING_FONTS



***
<a name="STATE_IDLE"></a>
# STATE_IDLE



***
<a name="STATE_READING"></a>
# STATE_READING



***
<a name="STATE_READY"></a>
# STATE_READY



***
<a name="dumpMapToFile"></a>
# dumpMapToFile
dumpMapToFile( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> f ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

dump the keys out to a file.

### Parameters:
f - a file target.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=dumpMapToFile&unscoped_q=dumpMapToFile">[search for examples]</a>

***
<a name="finish"></a>
# finish
finish(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=finish&unscoped_q=finish">[search for examples]</a>

***
<a name="getGraphics"></a>
# getGraphics
getGraphics(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics.html">java.awt.Graphics</a>



### Returns:
java.awt.Graphics


<a href="https://github.com/autoplot/dev/search?q=getGraphics&unscoped_q=getGraphics">[search for examples]</a>

***
<a name="getGraphics2D"></a>
# getGraphics2D
getGraphics2D(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics2D.html">java.awt.Graphics2D</a>



### Returns:
java.awt.Graphics2D


<a href="https://github.com/autoplot/dev/search?q=getGraphics2D&unscoped_q=getGraphics2D">[search for examples]</a>

***
<a name="main"></a>
# main
main( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> args ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
args - a java.lang.String[]

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=main&unscoped_q=main">[search for examples]</a>

***
<a name="resetFontToTtfMap"></a>
# resetFontToTtfMap
resetFontToTtfMap(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>



### Returns:
java.util.Map


<a href="https://github.com/autoplot/dev/search?q=resetFontToTtfMap&unscoped_q=resetFontToTtfMap">[search for examples]</a>

***
<a name="setGraphicsShapes"></a>
# setGraphicsShapes
setGraphicsShapes( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> graphicsShapes ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

If true, then fonts are written out as lines and will match the screen.
 If false, then labels are editable.

### Parameters:
graphicsShapes - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setGraphicsShapes&unscoped_q=setGraphicsShapes">[search for examples]</a>

***
<a name="setOutputStream"></a>
# setOutputStream
setOutputStream( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/OutputStream.html">java.io.OutputStream</a> out ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
out - a OutputStream

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setOutputStream&unscoped_q=setOutputStream">[search for examples]</a>

***
<a name="setPixelsPerInch"></a>
# setPixelsPerInch
setPixelsPerInch( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> ppi ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the scaling from graphics pixels to physical paper coordinates,
 where 72dpi is the default.

### Parameters:
ppi - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setPixelsPerInch&unscoped_q=setPixelsPerInch">[search for examples]</a>

***
<a name="setSize"></a>
# setSize
setSize( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> width, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> height ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the size in points.

### Parameters:
width - a int
<br>height - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setSize&unscoped_q=setSize">[search for examples]</a>

***
<a name="start"></a>
# start
start(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=start&unscoped_q=start">[search for examples]</a>

***
<a name="ttfFromName"></a>
# ttfFromName
ttfFromName( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Font.html">java.awt.Font</a> font ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the name of the .ttf file for the platform, or null.

### Parameters:
font - a Font

### Returns:
the name of the .ttf file, or null.

<a href="https://github.com/autoplot/dev/search?q=ttfFromName&unscoped_q=ttfFromName">[search for examples]</a>

***
<a name="ttfFromNameInteractive"></a>
# ttfFromNameInteractive
ttfFromNameInteractive( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Font.html">java.awt.Font</a> font ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

kludge to support call from AWT.  If the font map is not yet
 loaded, return READING_FONTS and start the lookup on a new thread.

### Parameters:
font - a Font

### Returns:
READING_FONTS or the name (or null).

<a href="https://github.com/autoplot/dev/search?q=ttfFromNameInteractive&unscoped_q=ttfFromNameInteractive">[search for examples]</a>

