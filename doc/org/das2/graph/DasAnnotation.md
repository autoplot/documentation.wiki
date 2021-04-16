# org.das2.graph.DasAnnotationThis makes a DasCanvasComponent for GrannyTextRenderer, and 
 optionally adds an arrow to point at things.
 
 TODO: See http://autoplot.org//developer.annotations
DasAnnotation( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> string )
Create the annotation

***
<a name="PROP_TEXT"></a>
# PROP_TEXT



***
<a name="PROP_URL"></a>
# PROP_URL



***
<a name="PROP_SCALE"></a>
# PROP_SCALE



***
<a name="PROP_FONT_SIZE"></a>
# PROP_FONT_SIZE

the font size in pixels.

***
<a name="PROP_BORDERTYPE"></a>
# PROP_BORDERTYPE



***
<a name="PROP_ANCHORPOSITION"></a>
# PROP_ANCHORPOSITION



***
<a name="PROP_XRANGE"></a>
# PROP_XRANGE



***
<a name="PROP_YRANGE"></a>
# PROP_YRANGE



***
<a name="PROP_POINTATX"></a>
# PROP_POINTATX



***
<a name="PROP_POINTATY"></a>
# PROP_POINTATY



***
<a name="PROP_REFERENCEX"></a>
# PROP_REFERENCEX



***
<a name="PROP_REFERENCEY"></a>
# PROP_REFERENCEY



***
<a name="PROP_SYMBOL"></a>
# PROP_SYMBOL



***
<a name="PROP_POINTATOFFSET"></a>
# PROP_POINTATOFFSET



***
<a name="PROP_SHOWARROW"></a>
# PROP_SHOWARROW



***
<a name="PROP_ANCHORBORDERTYPE"></a>
# PROP_ANCHORBORDERTYPE



***
<a name="PROP_ANCHORBACKGROUND"></a>
# PROP_ANCHORBACKGROUND



***
<a name="PROP_ANCHORTYPE"></a>
# PROP_ANCHORTYPE



***
<a name="PROP_SPLITANCHORTYPE"></a>
# PROP_SPLITANCHORTYPE



***
<a name="PROP_VERTICALANCHORTYPE"></a>
# PROP_VERTICALANCHORTYPE



***
<a name="PROP_ARROWSTYLE"></a>
# PROP_ARROWSTYLE



***
<a name="PROP_OVERRIDECOLORS"></a>
# PROP_OVERRIDECOLORS



***
<a name="PROP_TEXTCOLOR"></a>
# PROP_TEXTCOLOR



***
<a name="PROP_ANCHOROFFSET"></a>
# PROP_ANCHOROFFSET



***
<a name="acceptContext"></a>
# acceptContext
acceptContext( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> x, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> y ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
x - a int
<br>y - a int

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=acceptContext&unscoped_q=acceptContext">[search for examples]</a>

***
<a name="addPainter"></a>
# addPainter
addPainter( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/GrannyTextRenderer/Painter.html">org.das2.util.GrannyTextRenderer.Painter</a> p ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

add a painter for the grannyTextRenderer.  This is done by associating
 a Painter code with an id, and the id is used within the annotation string.

### Parameters:
id - id for the painter, where the id is found in the granny text string
<br>p - the painter code which draws on a graphics context.

### Returns:
void (returns nothing)

### See Also:
<a href='https://git.uiowa.edu/jbf/autoplot/-/blob/master/doc/org/das2/util/GrannyTextRenderer.md#addPainter'>org.das2.util.GrannyTextRenderer#addPainter(java.lang.String, org.das2.util.GrannyTextRenderer.Painter)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=addPainter&unscoped_q=addPainter">[search for examples]</a>

***
<a name="clearPainters"></a>
# clearPainters
clearPainters(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

remove all the painters

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=clearPainters&unscoped_q=clearPainters">[search for examples]</a>

***
<a name="contains"></a>
# contains
contains( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> x, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> y ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

This item should only accept mouse events on the bubble

### Parameters:
x - a int
<br>y - a int

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>


<a href="https://github.com/autoplot/dev/search?q=contains&unscoped_q=contains">[search for examples]</a>

***
<a name="getActiveRegion"></a>
# getActiveRegion
getActiveRegion(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Shape.html">java.awt.Shape</a>



### Returns:
java.awt.Shape


<a href="https://github.com/autoplot/dev/search?q=getActiveRegion&unscoped_q=getActiveRegion">[search for examples]</a>

***
<a name="getAnchorBackground"></a>
# getAnchorBackground
getAnchorBackground(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a>



### Returns:
java.awt.Color


<a href="https://github.com/autoplot/dev/search?q=getAnchorBackground&unscoped_q=getAnchorBackground">[search for examples]</a>

***
<a name="getAnchorBorderType"></a>
# getAnchorBorderType
getAnchorBorderType(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/BorderType.html">org.das2.graph.BorderType</a>



### Returns:
org.das2.graph.BorderType


<a href="https://github.com/autoplot/dev/search?q=getAnchorBorderType&unscoped_q=getAnchorBorderType">[search for examples]</a>

***
<a name="getAnchorOffset"></a>
# getAnchorOffset
getAnchorOffset(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getAnchorOffset&unscoped_q=getAnchorOffset">[search for examples]</a>

***
<a name="getAnchorPosition"></a>
# getAnchorPosition
getAnchorPosition(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/AnchorPosition.html">org.das2.graph.AnchorPosition</a>

get the location within the box where the annotation will be drawn.

### Returns:
anchorPosition

<a href="https://github.com/autoplot/dev/search?q=getAnchorPosition&unscoped_q=getAnchorPosition">[search for examples]</a>

***
<a name="getAnchorType"></a>
# getAnchorType
getAnchorType(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/AnchorType.html">org.das2.graph.AnchorType</a>



### Returns:
org.das2.graph.AnchorType


<a href="https://github.com/autoplot/dev/search?q=getAnchorType&unscoped_q=getAnchorType">[search for examples]</a>

***
<a name="getArrowStyle"></a>
# getArrowStyle
getArrowStyle(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/Arrow/HeadStyle.html">org.das2.graph.Arrow.HeadStyle</a>

get the arrow style

### Returns:
the arrow style

<a href="https://github.com/autoplot/dev/search?q=getArrowStyle&unscoped_q=getArrowStyle">[search for examples]</a>

***
<a name="getBorderType"></a>
# getBorderType
getBorderType(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/BorderType.html">org.das2.graph.BorderType</a>

the border type

### Returns:
the border type

<a href="https://github.com/autoplot/dev/search?q=getBorderType&unscoped_q=getBorderType">[search for examples]</a>

***
<a name="getFontSize"></a>
# getFontSize
getFontSize(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/float.html">float</a>

the font size in points.  If zero, then use the canvas size.

### Returns:
the font size in points.

<a href="https://github.com/autoplot/dev/search?q=getFontSize&unscoped_q=getFontSize">[search for examples]</a>

***
<a name="getPointAt"></a>
# getPointAt
getPointAt(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAnnotation/PointDescriptor.html">org.das2.graph.DasAnnotation.PointDescriptor</a>

return the thing we are pointing at.

### Returns:
the thing we are pointing at.

<a href="https://github.com/autoplot/dev/search?q=getPointAt&unscoped_q=getPointAt">[search for examples]</a>

***
<a name="getPointAtOffset"></a>
# getPointAtOffset
getPointAtOffset(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getPointAtOffset&unscoped_q=getPointAtOffset">[search for examples]</a>

***
<a name="getPointAtX"></a>
# getPointAtX
getPointAtX(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>



### Returns:
org.das2.datum.Datum


<a href="https://github.com/autoplot/dev/search?q=getPointAtX&unscoped_q=getPointAtX">[search for examples]</a>

***
<a name="getPointAtY"></a>
# getPointAtY
getPointAtY(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>



### Returns:
org.das2.datum.Datum


<a href="https://github.com/autoplot/dev/search?q=getPointAtY&unscoped_q=getPointAtY">[search for examples]</a>

***
<a name="getReferenceX"></a>
# getReferenceX
getReferenceX(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getReferenceX&unscoped_q=getReferenceX">[search for examples]</a>

***
<a name="getReferenceY"></a>
# getReferenceY
getReferenceY(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getReferenceY&unscoped_q=getReferenceY">[search for examples]</a>

***
<a name="getScale"></a>
# getScale
getScale(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=getScale&unscoped_q=getScale">[search for examples]</a>

***
<a name="getSymbol"></a>
# getSymbol
getSymbol(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/PlotSymbol.html">org.das2.graph.PlotSymbol</a>



### Returns:
org.das2.graph.PlotSymbol


<a href="https://github.com/autoplot/dev/search?q=getSymbol&unscoped_q=getSymbol">[search for examples]</a>

***
<a name="getText"></a>
# getText
getText(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

get the text, which can be Granny Text.

### Returns:
the text.
### See Also:
<a href='GrannyTextRenderer.md'>GrannyTextRenderer</a> <br>

<a href="https://github.com/autoplot/dev/search?q=getText&unscoped_q=getText">[search for examples]</a>

***
<a name="getTextColor"></a>
# getTextColor
getTextColor(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a>



### Returns:
java.awt.Color


<a href="https://github.com/autoplot/dev/search?q=getTextColor&unscoped_q=getTextColor">[search for examples]</a>

***
<a name="getUrl"></a>
# getUrl
getUrl(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getUrl&unscoped_q=getUrl">[search for examples]</a>

***
<a name="getVerticalAnchorType"></a>
# getVerticalAnchorType
getVerticalAnchorType(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/AnchorType.html">org.das2.graph.AnchorType</a>



### Returns:
org.das2.graph.AnchorType


<a href="https://github.com/autoplot/dev/search?q=getVerticalAnchorType&unscoped_q=getVerticalAnchorType">[search for examples]</a>

***
<a name="getXrange"></a>
# getXrange
getXrange(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>



### Returns:
org.das2.datum.DatumRange


<a href="https://github.com/autoplot/dev/search?q=getXrange&unscoped_q=getXrange">[search for examples]</a>

***
<a name="getYrange"></a>
# getYrange
getYrange(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>



### Returns:
org.das2.datum.DatumRange


<a href="https://github.com/autoplot/dev/search?q=getYrange&unscoped_q=getYrange">[search for examples]</a>

***
<a name="isOverrideColors"></a>
# isOverrideColors
isOverrideColors(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isOverrideColors&unscoped_q=isOverrideColors">[search for examples]</a>

***
<a name="isShowArrow"></a>
# isShowArrow
isShowArrow(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isShowArrow&unscoped_q=isShowArrow">[search for examples]</a>

***
<a name="isSplitAnchorType"></a>
# isSplitAnchorType
isSplitAnchorType(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isSplitAnchorType&unscoped_q=isSplitAnchorType">[search for examples]</a>

***
<a name="paintComponent"></a>
# paintComponent
paintComponent( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics.html">java.awt.Graphics</a> g1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
g1 - a Graphics

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=paintComponent&unscoped_q=paintComponent">[search for examples]</a>

***
<a name="removePainter"></a>
# removePainter
removePainter( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

remove the painter with the given id.

### Parameters:
id - id for the painter, where the id is found in the granny text string

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removePainter&unscoped_q=removePainter">[search for examples]</a>

***
<a name="resize"></a>
# resize
resize(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=resize&unscoped_q=resize">[search for examples]</a>

***
<a name="setAnchorBackground"></a>
# setAnchorBackground
setAnchorBackground( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a> anchorBackground ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
anchorBackground - a Color

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setAnchorBackground&unscoped_q=setAnchorBackground">[search for examples]</a>

***
<a name="setAnchorBorderType"></a>
# setAnchorBorderType
setAnchorBorderType( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/BorderType.html">org.das2.graph.BorderType</a> anchorBorderType ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
anchorBorderType - a BorderType

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setAnchorBorderType&unscoped_q=setAnchorBorderType">[search for examples]</a>

***
<a name="setAnchorOffset"></a>
# setAnchorOffset
setAnchorOffset( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> anchorOffset ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

the offset in x and y for the text bubble from the anchor.  For
 example, "4em,4em" will place a OutsideNE label 4ems up and 4ems over 
 from the default.

### Parameters:
anchorOffset - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setAnchorOffset&unscoped_q=setAnchorOffset">[search for examples]</a>

***
<a name="setAnchorPosition"></a>
# setAnchorPosition
setAnchorPosition( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/AnchorPosition.html">org.das2.graph.AnchorPosition</a> anchorPosition ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the location within the box where the annotation will be drawn.

### Parameters:
anchorPosition - a AnchorPosition

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setAnchorPosition&unscoped_q=setAnchorPosition">[search for examples]</a>

***
<a name="setAnchorType"></a>
# setAnchorType
setAnchorType( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/AnchorType.html">org.das2.graph.AnchorType</a> anchorType ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
anchorType - a AnchorType

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setAnchorType&unscoped_q=setAnchorType">[search for examples]</a>

***
<a name="setArrowStyle"></a>
# setArrowStyle
setArrowStyle( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/Arrow/HeadStyle.html">org.das2.graph.Arrow.HeadStyle</a> newarrowStyle ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the arrow style to BIG,SMALL,DRAFTING.

### Parameters:
newarrowStyle - the arrow style

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setArrowStyle&unscoped_q=setArrowStyle">[search for examples]</a>

***
<a name="setBorderType"></a>
# setBorderType
setBorderType( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/BorderType.html">org.das2.graph.BorderType</a> newborderType ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the border type to NONE, rounded rectangle, etc.

### Parameters:
newborderType - the border type

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setBorderType&unscoped_q=setBorderType">[search for examples]</a>

***
<a name="setFontSize"></a>
# setFontSize
setFontSize( <a href="https://docs.oracle.com/javase/9/docs/api/float.html">float</a> fontSize ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

override the canvas font size.  If zero, then use the canvas size, 
 otherwise, use this size.

### Parameters:
fontSize - New value of property fontSize.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setFontSize&unscoped_q=setFontSize">[search for examples]</a>

***
<a name="setOverrideColors"></a>
# setOverrideColors
setOverrideColors( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> overrideColors ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

true will use the colors specified, otherwise the canvas colors are used.

### Parameters:
overrideColors - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setOverrideColors&unscoped_q=setOverrideColors">[search for examples]</a>

***
<a name="setPlot"></a>
# setPlot
setPlot( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasPlot.html">org.das2.graph.DasPlot</a> p ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
p - a DasPlot

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setPlot&unscoped_q=setPlot">[search for examples]</a>

***
<a name="setPointAt"></a>
# setPointAt
setPointAt( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAnnotation/PointDescriptor.html">org.das2.graph.DasAnnotation.PointDescriptor</a> p ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the thing to point at.  If %p will be replaced by p.getLabel()

### Parameters:
p - the thing.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setPointAt&unscoped_q=setPointAt">[search for examples]</a>

***
<a name="setPointAtOffset"></a>
# setPointAtOffset
setPointAtOffset( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> pointAtOffset ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
pointAtOffset - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setPointAtOffset&unscoped_q=setPointAtOffset">[search for examples]</a>

***
<a name="setPointAtX"></a>
# setPointAtX
setPointAtX( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> pointAtX ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
pointAtX - a Datum

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setPointAtX&unscoped_q=setPointAtX">[search for examples]</a>

***
<a name="setPointAtY"></a>
# setPointAtY
setPointAtY( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> pointAtY ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
pointAtY - a Datum

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setPointAtY&unscoped_q=setPointAtY">[search for examples]</a>

***
<a name="setReferenceX"></a>
# setReferenceX
setReferenceX( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> referenceX ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

single or semicolon-separated list of values.

### Parameters:
referenceX - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setReferenceX&unscoped_q=setReferenceX">[search for examples]</a>

***
<a name="setReferenceY"></a>
# setReferenceY
setReferenceY( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> referenceY ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

single or semicolon-separated list of values.

### Parameters:
referenceY - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setReferenceY&unscoped_q=setReferenceY">[search for examples]</a>

***
<a name="setScale"></a>
# setScale
setScale( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> scale ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the amount to scale the image by, if using URL to point at an image, where 0.5 is half of the
 original image size.

### Parameters:
scale - a double

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setScale&unscoped_q=setScale">[search for examples]</a>

***
<a name="setShowArrow"></a>
# setShowArrow
setShowArrow( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> showArrow ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
showArrow - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setShowArrow&unscoped_q=setShowArrow">[search for examples]</a>

***
<a name="setSplitAnchorType"></a>
# setSplitAnchorType
setSplitAnchorType( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> splitAnchorType ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
splitAnchorType - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setSplitAnchorType&unscoped_q=setSplitAnchorType">[search for examples]</a>

***
<a name="setSymbol"></a>
# setSymbol
setSymbol( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/PlotSymbol.html">org.das2.graph.PlotSymbol</a> symbol ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the symbol used to mark the reference locations

### Parameters:
symbol - a PlotSymbol

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setSymbol&unscoped_q=setSymbol">[search for examples]</a>

***
<a name="setText"></a>
# setText
setText( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> string ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Set the text, which can be Granny Text, or image URL. (Image URL is 
 deprecated, use url property instead.)  If the url property has length>0,
 then this is ignored.
 URLs must start with http:, https:, or file:.

### Parameters:
string - the text

### Returns:
void (returns nothing)

### See Also:
<a href='GrannyTextRenderer.md'>GrannyTextRenderer</a> <br>

<a href="https://github.com/autoplot/dev/search?q=setText&unscoped_q=setText">[search for examples]</a>

***
<a name="setTextColor"></a>
# setTextColor
setTextColor( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a> textColor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

the color of the text, or if transparent then the border
 color should be used.

### Parameters:
textColor - a Color

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setTextColor&unscoped_q=setTextColor">[search for examples]</a>

***
<a name="setUrl"></a>
# setUrl
setUrl( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> url ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the URL to the location of a png or jpg file.  If this is set,
 then the text property is ignored.

### Parameters:
url - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setUrl&unscoped_q=setUrl">[search for examples]</a>

***
<a name="setVerticalAnchorType"></a>
# setVerticalAnchorType
setVerticalAnchorType( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/AnchorType.html">org.das2.graph.AnchorType</a> verticalAnchorType ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

when splitAnchorType==True, use this for the vertical position instead
 of the anchorType property.

### Parameters:
verticalAnchorType - a AnchorType

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setVerticalAnchorType&unscoped_q=setVerticalAnchorType">[search for examples]</a>

***
<a name="setXrange"></a>
# setXrange
setXrange( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> xrange ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
xrange - a DatumRange

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setXrange&unscoped_q=setXrange">[search for examples]</a>

***
<a name="setYrange"></a>
# setYrange
setYrange( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> yrange ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
yrange - a DatumRange

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setYrange&unscoped_q=setYrange">[search for examples]</a>

