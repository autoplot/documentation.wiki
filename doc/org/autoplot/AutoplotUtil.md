# org.autoplot.AutoplotUtilUtility functions for Autoplot and other related applications. Note this
 has no reference to the specific app AutoplotUI, because this is also used
 in the applet which doesn't use AutoplotUI.
AutoplotUtil( )


***
<a name="SERIES_SIZE_LIMIT"></a>
# SERIES_SIZE_LIMIT



***
<a name="DS_LENGTH_LIMIT"></a>
# DS_LENGTH_LIMIT

absolute length limit for plots.  This is used to limit the elements used in autoranging, etc.

***
<a name="is32bit"></a>
# is32bit



***
<a name="javaVersionWarning"></a>
# javaVersionWarning



***
<a name="autoRange"></a>
# autoRange
autoRange( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> hist, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> properties ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/AutoRangeUtil/AutoRangeDescriptor.html">org.autoplot.AutoRangeUtil.AutoRangeDescriptor</a>

this is a copy of the other autorange, lacking some of its hacks.  TODO: why?
 This is not used.

### Parameters:
hist - a QDataSet
<br>ds - a QDataSet
<br>properties - a java.util.Map

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/AutoRangeUtil/AutoRangeDescriptor.html">org.autoplot.AutoRangeUtil.AutoRangeDescriptor</a>

### See Also:
<a href='#autoRange'>autoRange(QDataSet, java.util.Map, boolean)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=autoRange&unscoped_q=autoRange">[search for examples]</a>

autoRange( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> properties ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/AutoRangeUtil/AutoRangeDescriptor.html">org.autoplot.AutoRangeUtil.AutoRangeDescriptor</a><br>
autoRange( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> properties, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> ignoreDsProps ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/AutoRangeUtil/AutoRangeDescriptor.html">org.autoplot.AutoRangeUtil.AutoRangeDescriptor</a><br>
***
<a name="bounds"></a>
# bounds
bounds( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> dataSet, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/RenderType.html">org.autoplot.RenderType</a> renderType ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

return the bounding qube for the given render type.  This was stolen from Test022.

### Parameters:
dataSet - a QDataSet
<br>renderType - a RenderType

### Returns:
bounding cube[3,2]

<a href="https://github.com/autoplot/dev/search?q=bounds&unscoped_q=bounds">[search for examples]</a>

***
<a name="cancelIcon"></a>
# cancelIcon
cancelIcon(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/Icon.html">javax.swing.Icon</a>



### Returns:
javax.swing.Icon


<a href="https://github.com/autoplot/dev/search?q=cancelIcon&unscoped_q=cancelIcon">[search for examples]</a>

***
<a name="createImage"></a>
# createImage
createImage( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> width, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> height ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a>

experiment to see if we can get an image of a dataset.  
 This must be called from off of the event thread.

### Parameters:
ds - a QDataSet
<br>width - a int
<br>height - a int

### Returns:
the image
 TODO: test me!

<a href="https://github.com/autoplot/dev/search?q=createImage&unscoped_q=createImage">[search for examples]</a>

***
<a name="createPlot"></a>
# createPlot
createPlot( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a> c, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasPlot.html">org.das2.graph.DasPlot</a> recyclable, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasColorBar.html">org.das2.graph.DasColorBar</a> cb ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasPlot.html">org.das2.graph.DasPlot</a>

Create a dasPlot that can be useful to scripts.

### Parameters:
c - the canvas for the plot, or null.
<br>ds - the dataset
<br>recyclable - the recyclable dasPlot, or null.
<br>cb - the colorbar, or null.

### Returns:
the DasPlot.

<a href="https://github.com/autoplot/dev/search?q=createPlot&unscoped_q=createPlot">[search for examples]</a>

***
<a name="disableCertificates"></a>
# disableCertificates
disableCertificates(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

disable certificate checking.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=disableCertificates&unscoped_q=disableCertificates">[search for examples]</a>

***
<a name="extractProperties"></a>
# extractProperties
extractProperties( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>

extract the properties from the dataset into the same format as metadata model returns.

### Parameters:
ds - a QDataSet

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>


<a href="https://github.com/autoplot/dev/search?q=extractProperties&unscoped_q=extractProperties">[search for examples]</a>

***
<a name="formatDevicePosition"></a>
# formatDevicePosition
formatDevicePosition( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasDevicePosition.html">org.das2.graph.DasDevicePosition</a> pos ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Parameters:
pos - a DasDevicePosition

### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=formatDevicePosition&unscoped_q=formatDevicePosition">[search for examples]</a>

***
<a name="getAboutAutoplotHtml"></a>
# getAboutAutoplotHtml
getAboutAutoplotHtml( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/ApplicationModel.html">org.autoplot.ApplicationModel</a> model ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return an HTML page showing the current system environment.

### Parameters:
model - a ApplicationModel

### Returns:
string containing HTML

<a href="https://github.com/autoplot/dev/search?q=getAboutAutoplotHtml&unscoped_q=getAboutAutoplotHtml">[search for examples]</a>

***
<a name="getAutoplotIcon"></a>
# getAutoplotIcon
getAutoplotIcon(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Image.html">java.awt.Image</a>

return 64x64 pixel Autoplot Icon.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Image.html">java.awt.Image</a>


<a href="https://github.com/autoplot/dev/search?q=getAutoplotIcon&unscoped_q=getAutoplotIcon">[search for examples]</a>

***
<a name="getNoIcon"></a>
# getNoIcon
getNoIcon(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Image.html">java.awt.Image</a>



### Returns:
java.awt.Image


<a href="https://github.com/autoplot/dev/search?q=getNoIcon&unscoped_q=getNoIcon">[search for examples]</a>

***
<a name="getProcessId"></a>
# getProcessId
getProcessId( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> fallback ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the processID (pid), or the fallback if the pid cannot be found.

### Parameters:
fallback - the string (null is okay) to return when the pid cannot be found.

### Returns:
the process id or the fallback provided by the caller.
 //TODO: Java9 has method for accessing process ID.

<a href="https://github.com/autoplot/dev/search?q=getProcessId&unscoped_q=getProcessId">[search for examples]</a>

***
<a name="getProperty"></a>
# getProperty
getProperty( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> deft ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

support restricted security environment by checking permissions before 
 checking property.

### Parameters:
name - a String
<br>deft - a String

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>


<a href="https://github.com/autoplot/dev/search?q=getProperty&unscoped_q=getProperty">[search for examples]</a>

***
<a name="getUrls"></a>
# getUrls
getUrls( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> recent ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>



### Parameters:
recent - a java.util.List

### Returns:
java.util.List


<a href="https://github.com/autoplot/dev/search?q=getUrls&unscoped_q=getUrls">[search for examples]</a>

***
<a name="guessRenderType"></a>
# guessRenderType
guessRenderType( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> fillds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/RenderType.html">org.autoplot.RenderType</a>



### Parameters:
fillds - a QDataSet

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/RenderType.html">org.autoplot.RenderType</a>

### See Also:
<a href='https://git.uiowa.edu/jbf/autoplot/-/blob/master/doc/org/autoplot/datasource/DataSourceUtil.md#guessRenderType'>org.autoplot.datasource.DataSourceUtil#guessRenderType(QDataSet)</a> <br>
<a href='http://autoplot.org/developer.guessRenderType'>http://autoplot.org/developer.guessRenderType</a> <br>

<a href="https://github.com/autoplot/dev/search?q=guessRenderType&unscoped_q=guessRenderType">[search for examples]</a>

***
<a name="isParsableDouble"></a>
# isParsableDouble
isParsableDouble( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> myString ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

The Double.parseDouble contains this javadoc describing how to test for a valid double.

### Parameters:
myString - a String

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>


<a href="https://github.com/autoplot/dev/search?q=isParsableDouble&unscoped_q=isParsableDouble">[search for examples]</a>

***
<a name="maybeCreateRenderer"></a>
# maybeCreateRenderer
maybeCreateRenderer( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/RenderType.html">org.autoplot.RenderType</a> renderType, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/Renderer.html">org.das2.graph.Renderer</a> recyclable, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasColorBar.html">org.das2.graph.DasColorBar</a> colorbar, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> justRenderType ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/Renderer.html">org.das2.graph.Renderer</a>

return a renderer that is configured for this renderType.

### Parameters:
renderType - a RenderType
<br>recyclable - a Renderer
<br>colorbar - a DasColorBar
<br>justRenderType - if true, then just set the render type, other code will configure it.
    If true, presumably bindings will set the state.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/Renderer.html">org.das2.graph.Renderer</a>


<a href="https://github.com/autoplot/dev/search?q=maybeCreateRenderer&unscoped_q=maybeCreateRenderer">[search for examples]</a>

***
<a name="maybeInitializeEditorColors"></a>
# maybeInitializeEditorColors
maybeInitializeEditorColors(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=maybeInitializeEditorColors&unscoped_q=maybeInitializeEditorColors">[search for examples]</a>

***
<a name="maybeLoadSystemProperties"></a>
# maybeLoadSystemProperties
maybeLoadSystemProperties(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

check to see if the user has the file HOME/autoplot_data/system.properties, which
 if found will cause System.setProperty for each one.  This was introduced
 to facilitate Craig with his testing of enableReferenceCache=true, and should
 make it easier to provide generic extensions.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=maybeLoadSystemProperties&unscoped_q=maybeLoadSystemProperties">[search for examples]</a>

***
<a name="mergeProperties"></a>
# mergeProperties
mergeProperties( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> properties, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> deflt ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>

combine the two properties trees, using values from the first when both contain the same property.

### Parameters:
properties - a java.util.Map
<br>deflt - a java.util.Map

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>


<a href="https://github.com/autoplot/dev/search?q=mergeProperties&unscoped_q=mergeProperties">[search for examples]</a>

***
<a name="openBrowser"></a>
# openBrowser
openBrowser( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> url ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

open the URL in a browser.   Borrowed from http://www.centerkey.com/java/browser/.

### Parameters:
url - the URL.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=openBrowser&unscoped_q=openBrowser">[search for examples]</a>

***
<a name="readDoc"></a>
# readDoc
readDoc( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a> is ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Document.html">org.w3c.dom.Document</a>



### Parameters:
is - a InputStream

### Returns:
org.w3c.dom.Document


<a href="https://github.com/autoplot/dev/search?q=readDoc&unscoped_q=readDoc">[search for examples]</a>

***
<a name="reloadAll"></a>
# reloadAll
reloadAll( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a> dom ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

reload all the data.  This should not be called on the event thread.

### Parameters:
dom - a Application

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=reloadAll&unscoped_q=reloadAll">[search for examples]</a>

***
<a name="replaceFile"></a>
# replaceFile
replaceFile( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a> dom ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Replace filename references within the DOM, and reset xrange.  This was 
 the often-used ReplaceFile script.  This now follows focus.

### Parameters:
parent - focus for response dialogs.
<br>dom - the application

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=replaceFile&unscoped_q=replaceFile">[search for examples]</a>

***
<a name="resetZoomX"></a>
# resetZoomX
resetZoomX( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a> dom ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
dom - a Application

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=resetZoomX&unscoped_q=resetZoomX">[search for examples]</a>

resetZoomX( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a> dom, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a> plot ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a><br>
***
<a name="resetZoomY"></a>
# resetZoomY
resetZoomY( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a> dom ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
dom - a Application

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=resetZoomY&unscoped_q=resetZoomY">[search for examples]</a>

resetZoomY( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a> dom, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a> plot ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a><br>
***
<a name="resetZoomZ"></a>
# resetZoomZ
resetZoomZ( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a> dom ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
dom - a Application

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=resetZoomZ&unscoped_q=resetZoomZ">[search for examples]</a>

resetZoomZ( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a> dom, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a> plot ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a><br>
***
<a name="scaleIcon"></a>
# scaleIcon
scaleIcon( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/ImageIcon.html">javax.swing.ImageIcon</a> icon, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> w, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> h ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/ImageIcon.html">javax.swing.ImageIcon</a>

create a new Icon that is a scaled instance of the first.  The image
 should be a BufferedImage.

### Parameters:
icon - a ImageIcon
<br>w - a int
<br>h - a int

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/ImageIcon.html">javax.swing.ImageIcon</a>


<a href="https://github.com/autoplot/dev/search?q=scaleIcon&unscoped_q=scaleIcon">[search for examples]</a>

***
<a name="scaleImage"></a>
# scaleImage
scaleImage( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a> image, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> w, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> h ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a>



### Parameters:
image - a BufferedImage
<br>w - a int
<br>h - a int

### Returns:
java.awt.image.BufferedImage


<a href="https://github.com/autoplot/dev/search?q=scaleImage&unscoped_q=scaleImage">[search for examples]</a>

***
<a name="setDevicePosition"></a>
# setDevicePosition
setDevicePosition( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasDevicePosition.html">org.das2.graph.DasDevicePosition</a> row, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> spec ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the device position, using spec string like "+5em,80%-5em"

### Parameters:
row - the row/column to modify
<br>spec - the spec

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDevicePosition&unscoped_q=setDevicePosition">[search for examples]</a>

***
<a name="showConfirmDialog"></a>
# showConfirmDialog
showConfirmDialog( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> parentComponent, Object message, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> title, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> optionType ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

Wrapper for displaying ok,cancel dialogs.  
 If the message is a component, then the dialog will be resizeable.

### Parameters:
parentComponent - determines the Frame in which the dialog is displayed; if null, or if the parentComponent has no Frame, a default Frame is used
<br>message - the String or GUI component to display
<br>title - the title string for the dialog
<br>optionType - an int designating the options available on the dialog: YES_NO_OPTION, YES_NO_CANCEL_OPTION, or OK_CANCEL_OPTION

### Returns:
JOptionPane.OK_OPTION, JOptionPane.CANCEL_OPTION, etc.

<a href="https://github.com/autoplot/dev/search?q=showConfirmDialog&unscoped_q=showConfirmDialog">[search for examples]</a>

***
<a name="showConfirmDialog2"></a>
# showConfirmDialog2
showConfirmDialog2( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> parent, Object omessage, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> title, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> optionType ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

new okay/cancel dialog that is resizable and is made with a simple dialog.

### Parameters:
parent - a Component
<br>omessage - String or Component.
<br>title - a String
<br>optionType - a int

### Returns:
JOptionPane.OK_OPTION, JOptionPane.CANCEL_OPTION.

<a href="https://github.com/autoplot/dev/search?q=showConfirmDialog2&unscoped_q=showConfirmDialog2">[search for examples]</a>

***
<a name="showMessageDialog"></a>
# showMessageDialog
showMessageDialog( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> parentComponent, Object message, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> title, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> messageType ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

wrapper for displaying messages.  This will eventually use the Autoplot icon, etc.
 This should be called, not JOptionPane.showMessageDialog(...)

### Parameters:
parentComponent - a Component
<br>message - a Object
<br>title - a String
<br>messageType - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=showMessageDialog&unscoped_q=showMessageDialog">[search for examples]</a>

***
<a name="showUserExceptionDialog"></a>
# showUserExceptionDialog
showUserExceptionDialog( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> string, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Exception.html">java.lang.Exception</a> ex, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/ExceptionHandler.html">org.das2.util.ExceptionHandler</a> exh ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

put in a place to call where the message is shown assuming the 
 problem is on the user's end, but provide a button to inspect
 the exception.

### Parameters:
parent - parent component to center the dialog.
<br>string - the message, a string or html code.
<br>ex - the wrapped exception
<br>exh - an exception handler to show the exception.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=showUserExceptionDialog&unscoped_q=showUserExceptionDialog">[search for examples]</a>

***
<a name="toDataSet"></a>
# toDataSet
toDataSet( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/AutoRangeUtil/AutoRangeDescriptor.html">org.autoplot.AutoRangeUtil.AutoRangeDescriptor</a> ard ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

convert the legacy AutoRangeDescriptor to a QDataSet bounding cube.
 The bounding cube is a rank 1, 2-element dataset with min and max as the
 elements, and SCALE_TYPE="log" if the AutoRangeDescriptor log property was
 true.

### Parameters:
ard - AutoRangeDescriptor.

### Returns:
a rank 1 bounding cube.

<a href="https://github.com/autoplot/dev/search?q=toDataSet&unscoped_q=toDataSet">[search for examples]</a>

