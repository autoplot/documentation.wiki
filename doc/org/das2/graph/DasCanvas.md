# org.das2.graph.DasCanvasCanvas for das2 graphics.  The DasCanvas contains any number of DasCanvasComponents such as axes, plots, colorbars, etc.
DasCanvas( )
Creates a new instance of DasCanvas.

DasCanvas( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> width, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> height )
Creates a new instance of DasCanvas with the specified width and height

***
<a name="DEFAULT_LAYER"></a>
# DEFAULT_LAYER

Default drawing layer of the JLayeredPane

***
<a name="PLOT_LAYER"></a>
# PLOT_LAYER

Z-Layer for drawing the plot.

***
<a name="VERTICAL_AXIS_LAYER"></a>
# VERTICAL_AXIS_LAYER

Z-Layer for vertical axis.  Presently lower than the horizontal axis, presumably to remove ambiguity

***
<a name="HORIZONTAL_AXIS_LAYER"></a>
# HORIZONTAL_AXIS_LAYER

Z-Layer

***
<a name="AXIS_LAYER"></a>
# AXIS_LAYER

Z-Layer

***
<a name="ANNOTATION_LAYER"></a>
# ANNOTATION_LAYER

Z-Layer

***
<a name="GLASS_PANE_LAYER"></a>
# GLASS_PANE_LAYER

Z-Layer

***
<a name="SAVE_AS_PNG_ACTION"></a>
# SAVE_AS_PNG_ACTION



***
<a name="SAVE_AS_SVG_ACTION"></a>
# SAVE_AS_SVG_ACTION



***
<a name="SAVE_AS_PDF_ACTION"></a>
# SAVE_AS_PDF_ACTION



***
<a name="EDIT_DAS_PROPERTIES_ACTION"></a>
# EDIT_DAS_PROPERTIES_ACTION



***
<a name="PRINT_ACTION"></a>
# PRINT_ACTION



***
<a name="REFRESH_ACTION"></a>
# REFRESH_ACTION



***
<a name="ABOUT_ACTION"></a>
# ABOUT_ACTION

Override Component.setBounds for debugging.

***
<a name="PROPERTIES_ACTION"></a>
# PROPERTIES_ACTION



***
<a name="broken"></a>
# broken



***
<a name="PROP_SCALEFONTS"></a>
# PROP_SCALEFONTS

The font used should be the base font scaled based on the canvas size.
 If this is false, then the canvas font is simply the base font.

***
<a name="PROP_BASEFONT"></a>
# PROP_BASEFONT

Property name for the base font.

***
<a name="PROP_PAINTCOUNT"></a>
# PROP_PAINTCOUNT



***
<a name="add"></a>
# add
add( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvasComponent.html">org.das2.graph.DasCanvasComponent</a> c, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasRow.html">org.das2.graph.DasRow</a> row, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasColumn.html">org.das2.graph.DasColumn</a> column ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

This methods adds the specified <code>DasCanvasComponent</code> to this canvas.

### Parameters:
c - the component to be added to this canvas
 Note that the canvas will need to be revalidated after the component
 is added.
<br>row - DasRow specifying the layout of the component.
<br>column - DasColumn specifying the layout of the component.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=add&unscoped_q=add">[search for examples]</a>

***
<a name="addBottomDecorator"></a>
# addBottomDecorator
addBottomDecorator( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/Painter.html">org.das2.graph.Painter</a> painter ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

add a decorator that will be painted on below all other objects.  
 Each decorator object should complete painting within 100 milliseconds, and the
 total for all decorators should not exceed 300 milliseconds.
 This should be done on the event thread.

### Parameters:
painter - a Painter

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addBottomDecorator&unscoped_q=addBottomDecorator">[search for examples]</a>

***
<a name="addTopDecorator"></a>
# addTopDecorator
addTopDecorator( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/Painter.html">org.das2.graph.Painter</a> painter ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

add a decorator that will be painted on top of all other objects.  
 Each decorator object should complete painting within 100 milliseconds, and the
 total for all decorators should not exceed 300 milliseconds.
 This should be done on the event thread.

### Parameters:
painter - a Painter

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addTopDecorator&unscoped_q=addTopDecorator">[search for examples]</a>

***
<a name="changePerformed"></a>
# changePerformed
changePerformed( Object client, Object lockObject ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

indicate to the canvas that a change is now complete.

### Parameters:
client - the client registering the change
<br>lockObject - an object identifying the change

### Returns:
void (returns nothing)

### See Also:
<a href='ChangesSupport.md'>ChangesSupport</a> <br>

<a href="https://github.com/autoplot/dev/search?q=changePerformed&unscoped_q=changePerformed">[search for examples]</a>

***
<a name="createFormCanvas"></a>
# createFormCanvas
createFormCanvas( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> width, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> height ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a>



### Parameters:
name - a String
<br>width - a int
<br>height - a int

### Returns:
DasCanvas with a name.

<a href="https://github.com/autoplot/dev/search?q=createFormCanvas&unscoped_q=createFormCanvas">[search for examples]</a>

***
<a name="devicePositionList"></a>
# devicePositionList
devicePositionList(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

returns a list of all the rows and columns on the canvas.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>


<a href="https://github.com/autoplot/dev/search?q=devicePositionList&unscoped_q=devicePositionList">[search for examples]</a>

***
<a name="getActions"></a>
# getActions
getActions(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/Action.html">javax.swing.Action</a>



### Returns:
javax.swing.Action[]


<a href="https://github.com/autoplot/dev/search?q=getActions&unscoped_q=getActions">[search for examples]</a>

***
<a name="getApplication"></a>
# getApplication
getApplication(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/DasApplication.html">org.das2.DasApplication</a>



### Returns:
org.das2.DasApplication


<a href="https://github.com/autoplot/dev/search?q=getApplication&unscoped_q=getApplication">[search for examples]</a>

***
<a name="getBaseFont"></a>
# getBaseFont
getBaseFont(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Font.html">java.awt.Font</a>

the base font, which is the font or the font which is scaled when scaleFont is true.

### Returns:
the base font, which is the font or the font which is scaled when scaleFont is true.

<a href="https://github.com/autoplot/dev/search?q=getBaseFont&unscoped_q=getBaseFont">[search for examples]</a>

***
<a name="getCanvasComponentAt"></a>
# getCanvasComponentAt
getCanvasComponentAt( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> x, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> y ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvasComponent.html">org.das2.graph.DasCanvasComponent</a>

Returns the DasCanvasComponent that contains the (x, y) location.
 If there is no component at that location, this method
 returns <CODE>null</CODE>

### Parameters:
x - the x coordinate
<br>y - the y coordinate

### Returns:
the component at the specified point, or null

<a href="https://github.com/autoplot/dev/search?q=getCanvasComponentAt&unscoped_q=getCanvasComponentAt">[search for examples]</a>

***
<a name="getCanvasComponents"></a>
# getCanvasComponents
getCanvasComponents( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvasComponent.html">org.das2.graph.DasCanvasComponent</a>

return the component at the index.

### Parameters:
index - the index

### Returns:
the component at the index.

<a href="https://github.com/autoplot/dev/search?q=getCanvasComponents&unscoped_q=getCanvasComponents">[search for examples]</a>

getCanvasComponents(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvasComponent.html">org.das2.graph.DasCanvasComponent</a><br>
***
<a name="getCellAt"></a>
# getCellAt
getCellAt( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> x, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> y ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas/Cell.html">org.das2.graph.DasCanvas.Cell</a>

TODO

### Parameters:
x - a int
<br>y - a int

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas/Cell.html">org.das2.graph.DasCanvas.Cell</a>


<a href="https://github.com/autoplot/dev/search?q=getCellAt&unscoped_q=getCellAt">[search for examples]</a>

***
<a name="getDasApplication"></a>
# getDasApplication
getDasApplication(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/DasApplication.html">org.das2.DasApplication</a>

return the application object for this canvas.

### Returns:
the application object for this canvas.

<a href="https://github.com/autoplot/dev/search?q=getDasApplication&unscoped_q=getDasApplication">[search for examples]</a>

***
<a name="getDasName"></a>
# getDasName
getDasName(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the name identifying the component.

### Returns:
the name identifying the component.

<a href="https://github.com/autoplot/dev/search?q=getDasName&unscoped_q=getDasName">[search for examples]</a>

***
<a name="getDevicePositionList"></a>
# getDevicePositionList
getDevicePositionList(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

return a list of all the rows and columns.

### Returns:
a list of all the rows and columns.

<a href="https://github.com/autoplot/dev/search?q=getDevicePositionList&unscoped_q=getDevicePositionList">[search for examples]</a>

***
<a name="getDnDSupport"></a>
# getDnDSupport
getDnDSupport(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/DnDSupport.html">org.das2.util.DnDSupport</a>

TODO

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/DnDSupport.html">org.das2.util.DnDSupport</a>


<a href="https://github.com/autoplot/dev/search?q=getDnDSupport&unscoped_q=getDnDSupport">[search for examples]</a>

***
<a name="getEditingMode"></a>
# getEditingMode
getEditingMode(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

TODO

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>


<a href="https://github.com/autoplot/dev/search?q=getEditingMode&unscoped_q=getEditingMode">[search for examples]</a>

***
<a name="getFocusCanvas"></a>
# getFocusCanvas
getFocusCanvas(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a>

return the canvas that has the focus.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a>


<a href="https://github.com/autoplot/dev/search?q=getFocusCanvas&unscoped_q=getFocusCanvas">[search for examples]</a>

***
<a name="getGlassPane"></a>
# getGlassPane
getGlassPane(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a>

returns the GlassPane above all other components. This is used for drawing dragRenderers, etc.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a>


<a href="https://github.com/autoplot/dev/search?q=getGlassPane&unscoped_q=getGlassPane">[search for examples]</a>

***
<a name="getImage"></a>
# getImage
getImage( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> width, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> height ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a>

Creates a BufferedImage by blocking until the image is ready.  This
 includes waiting for datasets to load, etc.  Works by submitting
 an invokeAfter request to the RequestProcessor that calls
 {@link #writeToImageImmediately(Image)}.

### Parameters:
width - a int
<br>height - a int

### Returns:
a BufferedImage

<a href="https://github.com/autoplot/dev/search?q=getImage&unscoped_q=getImage">[search for examples]</a>

***
<a name="getImageMetadata"></a>
# getImageMetadata
getImageMetadata(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

returns JSON code that can be used to get plot positions and axes.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>


<a href="https://github.com/autoplot/dev/search?q=getImageMetadata&unscoped_q=getImageMetadata">[search for examples]</a>

***
<a name="getImageNonPrint"></a>
# getImageNonPrint
getImageNonPrint( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> width, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> height ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Image.html">java.awt.Image</a>

Creates a BufferedImage by blocking until the image is ready.  This
 includes waiting for datasets to load, etc.  Works by submitting
 an invokeAfter request to the RequestProcessor that calls
 {@link #writeToImageImmediately(Image)}.

 Note, this calls writeToImageImmediatelyNonPrint, which avoids the usual overhead of
 revalidating the DasPlot elements we normally do when printing to a new device.

### Parameters:
width - a int
<br>height - a int

### Returns:
an Image

<a href="https://github.com/autoplot/dev/search?q=getImageNonPrint&unscoped_q=getImageNonPrint">[search for examples]</a>

***
<a name="getLineAt"></a>
# getLineAt
getLineAt( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> x, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> y ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas/HotLine.html">org.das2.graph.DasCanvas.HotLine</a>

TODO

### Parameters:
x - a int
<br>y - a int

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas/HotLine.html">org.das2.graph.DasCanvas.HotLine</a>


<a href="https://github.com/autoplot/dev/search?q=getLineAt&unscoped_q=getLineAt">[search for examples]</a>

***
<a name="getMaximumSize"></a>
# getMaximumSize
getMaximumSize(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Dimension.html">java.awt.Dimension</a>

simply returns getPreferredSize()

### Returns:
getPreferredSize()

<a href="https://github.com/autoplot/dev/search?q=getMaximumSize&unscoped_q=getMaximumSize">[search for examples]</a>

***
<a name="getPaintCount"></a>
# getPaintCount
getPaintCount(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

provide a property which can be used to monitor updates.

### Returns:
arbitrary int which will change as the canvas is painted.

<a href="https://github.com/autoplot/dev/search?q=getPaintCount&unscoped_q=getPaintCount">[search for examples]</a>

***
<a name="getPreferredScrollableViewportSize"></a>
# getPreferredScrollableViewportSize
getPreferredScrollableViewportSize(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Dimension.html">java.awt.Dimension</a>



### Returns:
java.awt.Dimension


<a href="https://github.com/autoplot/dev/search?q=getPreferredScrollableViewportSize&unscoped_q=getPreferredScrollableViewportSize">[search for examples]</a>

***
<a name="getPrintable"></a>
# getPrintable
getPrintable(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/print/Printable.html">java.awt.print.Printable</a>

Returns an instance of <code>java.awt.print.Printable</code> that can
 be used to render this canvas to a printer.  The current implementation
 returns a reference to this canvas.  This method is provided so that in
 the future, the canvas can delegate it's printing to another object.

### Returns:
a <code>Printable</code> instance for rendering this component.

<a href="https://github.com/autoplot/dev/search?q=getPrintable&unscoped_q=getPrintable">[search for examples]</a>

***
<a name="getPrintingTag"></a>
# getPrintingTag
getPrintingTag(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

printingTag is the DateFormat string to use to tag printed images.

### Returns:
Value of property printingTag.

<a href="https://github.com/autoplot/dev/search?q=getPrintingTag&unscoped_q=getPrintingTag">[search for examples]</a>

***
<a name="getScrollableBlockIncrement"></a>
# getScrollableBlockIncrement
getScrollableBlockIncrement( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Rectangle.html">java.awt.Rectangle</a> visibleRect, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> orientation, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> direction ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Parameters:
visibleRect - a Rectangle
<br>orientation - a int
<br>direction - a int

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getScrollableBlockIncrement&unscoped_q=getScrollableBlockIncrement">[search for examples]</a>

***
<a name="getScrollableTracksViewportHeight"></a>
# getScrollableTracksViewportHeight
getScrollableTracksViewportHeight(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=getScrollableTracksViewportHeight&unscoped_q=getScrollableTracksViewportHeight">[search for examples]</a>

***
<a name="getScrollableTracksViewportWidth"></a>
# getScrollableTracksViewportWidth
getScrollableTracksViewportWidth(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=getScrollableTracksViewportWidth&unscoped_q=getScrollableTracksViewportWidth">[search for examples]</a>

***
<a name="getScrollableUnitIncrement"></a>
# getScrollableUnitIncrement
getScrollableUnitIncrement( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Rectangle.html">java.awt.Rectangle</a> visibleRect, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> orientation, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> direction ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Parameters:
visibleRect - a Rectangle
<br>orientation - a int
<br>direction - a int

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getScrollableUnitIncrement&unscoped_q=getScrollableUnitIncrement">[search for examples]</a>

***
<a name="hasBottomDecorators"></a>
# hasBottomDecorators
hasBottomDecorators(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

returns true if there are any bottom decorators.

### Returns:
true if there are any decorators.

<a href="https://github.com/autoplot/dev/search?q=hasBottomDecorators&unscoped_q=hasBottomDecorators">[search for examples]</a>

***
<a name="hasTopDecorators"></a>
# hasTopDecorators
hasTopDecorators(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

returns true if there are any top decorators.

### Returns:
true if there are any decorators.

<a href="https://github.com/autoplot/dev/search?q=hasTopDecorators&unscoped_q=hasTopDecorators">[search for examples]</a>

***
<a name="isAntiAlias"></a>
# isAntiAlias
isAntiAlias(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

true if data will be fully rendered with anti-aliasing.

### Returns:
true if data will be fully rendered with anti-aliasing.

<a href="https://github.com/autoplot/dev/search?q=isAntiAlias&unscoped_q=isAntiAlias">[search for examples]</a>

***
<a name="isDirty"></a>
# isDirty
isDirty(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

returns true if work needs to be done to make the canvas clean.  
 This checks each component's isDirty.

### Returns:
true if work needs to be done to make the canvas clean

<a href="https://github.com/autoplot/dev/search?q=isDirty&unscoped_q=isDirty">[search for examples]</a>

***
<a name="isFitted"></a>
# isFitted
isFitted(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

If true, and the canvas was added to a scrollpane, the canvas
 will size itself to fit within the scrollpane.

### Returns:
value of fitted property

<a href="https://github.com/autoplot/dev/search?q=isFitted&unscoped_q=isFitted">[search for examples]</a>

***
<a name="isPendingChanges"></a>
# isPendingChanges
isPendingChanges( Object lockObject ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

ask the canvas if the particular change is already pending.

### Parameters:
lockObject - an object identifying the change

### Returns:
true if that particular change is pending.
### See Also:
<a href='ChangesSupport.md'>ChangesSupport</a> <br>

<a href="https://github.com/autoplot/dev/search?q=isPendingChanges&unscoped_q=isPendingChanges">[search for examples]</a>

isPendingChanges(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a><br>
***
<a name="isScaleFonts"></a>
# isScaleFonts
isScaleFonts(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

true if the fonts should be rescaled as the window size is changed.

### Returns:
true if the fonts should be rescaled as the window size is changed.

<a href="https://github.com/autoplot/dev/search?q=isScaleFonts&unscoped_q=isScaleFonts">[search for examples]</a>

***
<a name="isTextAntiAlias"></a>
# isTextAntiAlias
isTextAntiAlias(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if fonts will be fully rendered.

### Returns:
true if fonts will be fully rendered.

<a href="https://github.com/autoplot/dev/search?q=isTextAntiAlias&unscoped_q=isTextAntiAlias">[search for examples]</a>

***
<a name="isValueAdjusting"></a>
# isValueAdjusting
isValueAdjusting(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

returns true if an operation is being performed that should be treated as atomic.

### Returns:
true if an operation is being performed that should be treated as atomic.
### See Also:
<a href='ChangesSupport.md'>ChangesSupport</a> <br>

<a href="https://github.com/autoplot/dev/search?q=isValueAdjusting&unscoped_q=isValueAdjusting">[search for examples]</a>

***
<a name="lisPaintingForPrint"></a>
# lisPaintingForPrint
lisPaintingForPrint(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

Java1.6 has this function native

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>


<a href="https://github.com/autoplot/dev/search?q=lisPaintingForPrint&unscoped_q=lisPaintingForPrint">[search for examples]</a>

***
<a name="makeCurrent"></a>
# makeCurrent
makeCurrent(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

make this the current canvas

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=makeCurrent&unscoped_q=makeCurrent">[search for examples]</a>

***
<a name="mutatorLock"></a>
# mutatorLock
mutatorLock(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/concurrent/locks/Lock.html">java.util.concurrent.locks.Lock</a>

access the lock for an atomic operation.

### Returns:
the lock.
### See Also:
<a href='ChangesSupport.md'>ChangesSupport</a> <br>

<a href="https://github.com/autoplot/dev/search?q=mutatorLock&unscoped_q=mutatorLock">[search for examples]</a>

***
<a name="pendingChanges"></a>
# pendingChanges
pendingChanges( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> result ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

return a list of pending changes.

### Parameters:
result - a java.util.Map

### Returns:
void (returns nothing)

### See Also:
<a href='waitUntilIdle.md'>waitUntilIdle</a> <br>

<a href="https://github.com/autoplot/dev/search?q=pendingChanges&unscoped_q=pendingChanges">[search for examples]</a>

***
<a name="performingChange"></a>
# performingChange
performingChange( Object client, Object lockObject ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

indicate to the canvas that a change is being performed.

### Parameters:
client - the client registering the change
<br>lockObject - an object identifying the change

### Returns:
void (returns nothing)

### See Also:
<a href='ChangesSupport.md'>ChangesSupport</a> <br>

<a href="https://github.com/autoplot/dev/search?q=performingChange&unscoped_q=performingChange">[search for examples]</a>

***
<a name="prepareForOutput"></a>
# prepareForOutput
prepareForOutput( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> width, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> height ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

resets the width and height, then waits for all update
 messages to be processed.  In headless mode,
 the GUI components are validated.
 This must not be called from the event queue, because
 it uses eventQueueBlocker!

### Parameters:
width - the width of the output in pixels.
<br>height - the width of the output in pixels.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=prepareForOutput&unscoped_q=prepareForOutput">[search for examples]</a>

***
<a name="print"></a>
# print
print( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics.html">java.awt.Graphics</a> printGraphics, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/print/PageFormat.html">java.awt.print.PageFormat</a> format, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> pageIndex ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

Prints the canvas, scaling and possibly rotating it to improve fit.

### Parameters:
printGraphics - the Graphics object.
<br>format - the PageFormat object.
<br>pageIndex - should be 0, since the image will be on one page.

### Returns:
Printable.PAGE_EXISTS or Printable.NO_SUCH_PAGE

<a href="https://github.com/autoplot/dev/search?q=print&unscoped_q=print">[search for examples]</a>

print( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics.html">java.awt.Graphics</a> g1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="registerPendingChange"></a>
# registerPendingChange
registerPendingChange( Object client, Object lockObject ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

indicate to the canvas that a change will be made soon. 
 For example, the canvas should wait for the change to be performed before creating an image.

### Parameters:
client - the client registering the change
<br>lockObject - an object identifying the change

### Returns:
void (returns nothing)

### See Also:
<a href='ChangesSupport.md'>ChangesSupport</a> <br>

<a href="https://github.com/autoplot/dev/search?q=registerPendingChange&unscoped_q=registerPendingChange">[search for examples]</a>

***
<a name="remove"></a>
# remove
remove( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Removes the component, specified by <code>index</code>,
 from this container, calling its uninstallComponent 
 method if it's a DasCanvasComponent.

### Parameters:
index - the index of the component to be removed.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=remove&unscoped_q=remove">[search for examples]</a>

remove( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> comp ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="removeBottomDecorator"></a>
# removeBottomDecorator
removeBottomDecorator( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/Painter.html">org.das2.graph.Painter</a> painter ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

remove the decorator.  This should be done on the event thread.

### Parameters:
painter - a Painter

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removeBottomDecorator&unscoped_q=removeBottomDecorator">[search for examples]</a>

***
<a name="removeBottomDecorators"></a>
# removeBottomDecorators
removeBottomDecorators(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

remove all bottom decorators.  This should be done on the event thread.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removeBottomDecorators&unscoped_q=removeBottomDecorators">[search for examples]</a>

***
<a name="removeDasDevicePosition"></a>
# removeDasDevicePosition
removeDasDevicePosition( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasDevicePosition.html">org.das2.graph.DasDevicePosition</a> position ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

remove the device position from the list we keep track of.  Note those
 with parent rows and columns should not be registered (or at least existing
 code doesn't add it).

### Parameters:
position - a DasDevicePosition

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removeDasDevicePosition&unscoped_q=removeDasDevicePosition">[search for examples]</a>

***
<a name="removeTopDecorator"></a>
# removeTopDecorator
removeTopDecorator( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/Painter.html">org.das2.graph.Painter</a> painter ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

remove the decorator.  This should be done on the event thread.

### Parameters:
painter - a Painter

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removeTopDecorator&unscoped_q=removeTopDecorator">[search for examples]</a>

***
<a name="removeTopDecorators"></a>
# removeTopDecorators
removeTopDecorators(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

remove all top decorators.  This should be done on the event thread.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removeTopDecorators&unscoped_q=removeTopDecorators">[search for examples]</a>

***
<a name="removepwDevicePosition"></a>
# <del>removepwDevicePosition</del>
Deprecated: use removeDasDevicePosition instead.
***
<a name="resizeAllComponents"></a>
# resizeAllComponents
resizeAllComponents(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

introduced as a kludgy way for clients to force the canvas to resize all of its components.
 validate or revalidate should probably do this.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=resizeAllComponents&unscoped_q=resizeAllComponents">[search for examples]</a>

***
<a name="setAntiAlias"></a>
# setAntiAlias
setAntiAlias( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> antiAlias ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

true if data will be fully rendered with anti-aliasing.

### Parameters:
antiAlias - if data will be fully rendered with anti-aliasing.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setAntiAlias&unscoped_q=setAntiAlias">[search for examples]</a>

***
<a name="setApplication"></a>
# setApplication
setApplication( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/DasApplication.html">org.das2.DasApplication</a> application ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
application - a DasApplication

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setApplication&unscoped_q=setApplication">[search for examples]</a>

***
<a name="setBaseFont"></a>
# setBaseFont
setBaseFont( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Font.html">java.awt.Font</a> font ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

the base font, which is the font or the font which is scaled with canvas size when scaleFont is true.

### Parameters:
font - the font used to derive all other fonts.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setBaseFont&unscoped_q=setBaseFont">[search for examples]</a>

***
<a name="setDasName"></a>
# setDasName
setDasName( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the name identifying the component.

### Parameters:
name - the name identifying the component.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDasName&unscoped_q=setDasName">[search for examples]</a>

***
<a name="setDisableActions"></a>
# setDisableActions
setDisableActions( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> val ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
val - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDisableActions&unscoped_q=setDisableActions">[search for examples]</a>

***
<a name="setEditingMode"></a>
# setEditingMode
setEditingMode( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> b ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

TODO

### Parameters:
b - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setEditingMode&unscoped_q=setEditingMode">[search for examples]</a>

***
<a name="setFitted"></a>
# setFitted
setFitted( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> fitted ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

If true, and the canvas was added to a scrollpane, the canvas
 will size itself to fit within the scrollpane.

### Parameters:
fitted - value of fitted property

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setFitted&unscoped_q=setFitted">[search for examples]</a>

***
<a name="setFont"></a>
# setFont
setFont( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Font.html">java.awt.Font</a> font ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
font - a Font

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setFont&unscoped_q=setFont">[search for examples]</a>

***
<a name="setPreferredHeight"></a>
# setPreferredHeight
setPreferredHeight( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> height ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Sets the preferred height of the canvas to the specified height.

### Parameters:
height - the specified height

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setPreferredHeight&unscoped_q=setPreferredHeight">[search for examples]</a>

***
<a name="setPreferredWidth"></a>
# setPreferredWidth
setPreferredWidth( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> width ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Sets the preferred width of the canvas to the specified width.

### Parameters:
width - the specified width.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setPreferredWidth&unscoped_q=setPreferredWidth">[search for examples]</a>

***
<a name="setPrintingTag"></a>
# setPrintingTag
setPrintingTag( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> printingTag ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

printingTag is the string to use to tag printed images.
 This can be 'yyyymmdd (SimpleDateFormat) or $Y$m$d, or just a string.

### Parameters:
printingTag - New value of property printingTag.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setPrintingTag&unscoped_q=setPrintingTag">[search for examples]</a>

***
<a name="setScaleFonts"></a>
# setScaleFonts
setScaleFonts( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> scaleFonts ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

true if the fonts should be rescaled as the window size is changed.

### Parameters:
scaleFonts - true if the fonts should be rescaled as the window size is changed.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setScaleFonts&unscoped_q=setScaleFonts">[search for examples]</a>

***
<a name="setTextAntiAlias"></a>
# setTextAntiAlias
setTextAntiAlias( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> textAntiAlias ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

true if fonts will be fully rendered.

### Parameters:
textAntiAlias - true if fonts will be fully rendered.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setTextAntiAlias&unscoped_q=setTextAntiAlias">[search for examples]</a>

***
<a name="startDrag"></a>
# startDrag
startDrag( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> x, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> y, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> action, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/MouseEvent.html">java.awt.event.MouseEvent</a> evt ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

TODO

### Parameters:
x - a int
<br>y - a int
<br>action - a int
<br>evt - a MouseEvent

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>


<a href="https://github.com/autoplot/dev/search?q=startDrag&unscoped_q=startDrag">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

***
<a name="waitUntilIdle"></a>
# waitUntilIdle
waitUntilIdle( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> monitors ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

blocks until everything is idle, including no active monitors.
 PRESENTLY THIS DOES NOT CHECK MONITORS!

### Parameters:
monitors - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=waitUntilIdle&unscoped_q=waitUntilIdle">[search for examples]</a>

waitUntilIdle(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="waitUntilValid"></a>
# waitUntilValid
waitUntilValid(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

process all pending operations and make sure we're repainted.  See PlotCommand in Autoplot.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=waitUntilValid&unscoped_q=waitUntilValid">[search for examples]</a>

***
<a name="writeToGraphicsOutput"></a>
# writeToGraphicsOutput
writeToGraphicsOutput( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/OutputStream.html">java.io.OutputStream</a> out, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/awt/GraphicsOutput.html">org.das2.util.awt.GraphicsOutput</a> go ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

write to various graphics devices such as png, pdf and svg.  This handles the synchronization and
 parameter settings.

### Parameters:
out - OutputStream to receive the data
<br>go - GraphicsOutput object.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=writeToGraphicsOutput&unscoped_q=writeToGraphicsOutput">[search for examples]</a>

writeToGraphicsOutput( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> filename, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> graphicsOutput ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="writeToImageImmediately"></a>
# writeToImageImmediately
writeToImageImmediately( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Image.html">java.awt.Image</a> image ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Writes on to the image without waiting, using the print method.
 The graphics context is accessed with image.getGraphics.

### Parameters:
image - the image

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=writeToImageImmediately&unscoped_q=writeToImageImmediately">[search for examples]</a>

***
<a name="writeToImageImmediatelyNoCount"></a>
# writeToImageImmediatelyNoCount
writeToImageImmediatelyNoCount( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Image.html">java.awt.Image</a> image ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

silly code so that Autoplot can get an image without incrementing paintCount.

### Parameters:
image - a Image

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=writeToImageImmediatelyNoCount&unscoped_q=writeToImageImmediatelyNoCount">[search for examples]</a>

***
<a name="writeToImageImmediatelyNonPrint"></a>
# writeToImageImmediatelyNonPrint
writeToImageImmediatelyNonPrint( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Image.html">java.awt.Image</a> image ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

This by passes the normal print method used in writeToImageImmedately, which sets the printing flags which
 tell the components, like DasPlot, to fully reset.  This was introduced so that Autoplot could get thumbnails
 and an image of the canvas for its layout tab without having to reset.

### Parameters:
image - the image

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=writeToImageImmediatelyNonPrint&unscoped_q=writeToImageImmediatelyNonPrint">[search for examples]</a>

***
<a name="writeToPDF"></a>
# writeToPDF
writeToPDF( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> filename ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

write the canvas to a PDF file.

### Parameters:
filename - the PDF file name.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=writeToPDF&unscoped_q=writeToPDF">[search for examples]</a>

***
<a name="writeToPng"></a>
# writeToPng
writeToPng( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/OutputStream.html">java.io.OutputStream</a> out, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> w, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> h ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

uses getImage to get an image of the canvas and encodes it
 as a png.

 Note this now puts in a JSON representation of plot locations in the "plotInfo" tag.  The plotInfo
 tag will contain:
<blockquote><pre>
   "size:[640,480]"
   "numberOfPlots:0"   
   "plots: { ... "  where each plot contains:
   "title" "xaxis" "yaxis"
}</pre></blockquote>
 See http://autoplot.org/richPng.

### Parameters:
out - the outputStream. This is left open, so the opener code must close it!
<br>w - width in pixels
<br>h - height in pixels

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=writeToPng&unscoped_q=writeToPng">[search for examples]</a>

writeToPng( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> filename ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="writeToSVG"></a>
# writeToSVG
writeToSVG( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> filename ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
filename - the specified filename

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=writeToSVG&unscoped_q=writeToSVG">[search for examples]</a>

