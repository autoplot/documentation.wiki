# org.das2.graph.EventsRendererDraw colored horizontal bars for the dataset, marking events datasets or modes of the data.  This expects
 a QDataSet with the canonical scheme:
<blockquote><pre><small>{@code
    Events[:,BUNDLE_1=4] where the columns are:
      BUNDLE_1=startTime,stopTime,Color,Message
    startTime,stopTime are in some time location unit.  stopTime may also be an offset from startTime (e.g. seconds)
    Color is an int, that is either 0xRRGGBB or 0xAARRGGBB.
    Message is any datum, so typically an enumeration unit is used.
}</small></pre></blockquote>
 Note this also contains systems for coloring data in old schemes, such as the colorSpecifier interface and textSpecifier.
 These should not be used when a dataset will be sufficient.
EventsRenderer( )


***
<a name="PROP_COLOR"></a>
# PROP_COLOR



***
<a name="DEFAULT_TEXT_SPECIFIER"></a>
# DEFAULT_TEXT_SPECIFIER



***
<a name="PROP_LINESTYLE"></a>
# PROP_LINESTYLE



***
<a name="PROP_LINETHICK"></a>
# PROP_LINETHICK



***
<a name="PROP_OPAQUE"></a>
# PROP_OPAQUE



***
<a name="PROP_SHOWLABELS"></a>
# PROP_SHOWLABELS



***
<a name="PROP_ORBITMODE"></a>
# PROP_ORBITMODE



***
<a name="PROP_GANTTMODE"></a>
# PROP_GANTTMODE



***
<a name="PROP_FONTSIZE"></a>
# PROP_FONTSIZE



***
<a name="PROP_COLOR_SPECIFIER"></a>
# PROP_COLOR_SPECIFIER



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
<a name="doAutorange"></a>
# doAutorange
doAutorange( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

return bounding cube

### Parameters:
ds - a QDataSet

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=doAutorange&unscoped_q=doAutorange">[search for examples]</a>

***
<a name="getColor"></a>
# getColor
getColor(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a>



### Returns:
java.awt.Color


<a href="https://github.com/autoplot/dev/search?q=getColor&unscoped_q=getColor">[search for examples]</a>

***
<a name="getColorSpecifier"></a>
# getColorSpecifier
getColorSpecifier(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/EventsRenderer/ColorSpecifier.html">org.das2.graph.EventsRenderer.ColorSpecifier</a>



### Returns:
org.das2.graph.EventsRenderer.ColorSpecifier


<a href="https://github.com/autoplot/dev/search?q=getColorSpecifier&unscoped_q=getColorSpecifier">[search for examples]</a>

***
<a name="getControl"></a>
# getControl
getControl(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getControl&unscoped_q=getControl">[search for examples]</a>

***
<a name="getFontSize"></a>
# getFontSize
getFontSize(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getFontSize&unscoped_q=getFontSize">[search for examples]</a>

***
<a name="getLineStyle"></a>
# getLineStyle
getLineStyle(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/PsymConnector.html">org.das2.graph.PsymConnector</a>



### Returns:
org.das2.graph.PsymConnector


<a href="https://github.com/autoplot/dev/search?q=getLineStyle&unscoped_q=getLineStyle">[search for examples]</a>

***
<a name="getLineThick"></a>
# getLineThick
getLineThick(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

the line thickness, examples include "5pt" and "0.1em"

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>


<a href="https://github.com/autoplot/dev/search?q=getLineThick&unscoped_q=getLineThick">[search for examples]</a>

***
<a name="getListIcon"></a>
# getListIcon
getListIcon(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/Icon.html">javax.swing.Icon</a>



### Returns:
javax.swing.Icon


<a href="https://github.com/autoplot/dev/search?q=getListIcon&unscoped_q=getListIcon">[search for examples]</a>

***
<a name="getRenderTimeLimitMs"></a>
# getRenderTimeLimitMs
getRenderTimeLimitMs(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getRenderTimeLimitMs&unscoped_q=getRenderTimeLimitMs">[search for examples]</a>

***
<a name="getTextSpecifier"></a>
# getTextSpecifier
getTextSpecifier(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/EventsRenderer/TextSpecifier.html">org.das2.graph.EventsRenderer.TextSpecifier</a>

Getter for property textSpecifier.

### Returns:
Value of property textSpecifier.

<a href="https://github.com/autoplot/dev/search?q=getTextSpecifier&unscoped_q=getTextSpecifier">[search for examples]</a>

***
<a name="isGanttMode"></a>
# isGanttMode
isGanttMode(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isGanttMode&unscoped_q=isGanttMode">[search for examples]</a>

***
<a name="isOpaque"></a>
# isOpaque
isOpaque(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isOpaque&unscoped_q=isOpaque">[search for examples]</a>

***
<a name="isOrbitMode"></a>
# isOrbitMode
isOrbitMode(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isOrbitMode&unscoped_q=isOrbitMode">[search for examples]</a>

***
<a name="isShowLabels"></a>
# isShowLabels
isShowLabels(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isShowLabels&unscoped_q=isShowLabels">[search for examples]</a>

***
<a name="render"></a>
# render
render( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics2D.html">java.awt.Graphics2D</a> g1, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> xAxis, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> yAxis ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
g1 - a Graphics2D
<br>xAxis - a DasAxis
<br>yAxis - a DasAxis

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=render&unscoped_q=render">[search for examples]</a>

***
<a name="setColor"></a>
# setColor
setColor( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a> color ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the color to use when the data doesn't specify a color.  If an alpha channel is specified, then
 this alpha value is used, otherwise 80% is used.

### Parameters:
color - a Color

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setColor&unscoped_q=setColor">[search for examples]</a>

***
<a name="setColorSpecifier"></a>
# setColorSpecifier
setColorSpecifier( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/EventsRenderer/ColorSpecifier.html">org.das2.graph.EventsRenderer.ColorSpecifier</a> spec ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set this to be an object implementing ColorSpecifier interface, if more than
 one color is to be used when drawing the bars.  Setting this to null will
 restore the initial behavior of drawing all bars in one color (or with rank 2 bundle containing color).

### Parameters:
spec - the color specifier.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setColorSpecifier&unscoped_q=setColorSpecifier">[search for examples]</a>

***
<a name="setControl"></a>
# setControl
setControl( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
s - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setControl&unscoped_q=setControl">[search for examples]</a>

***
<a name="setDataSet"></a>
# setDataSet
setDataSet( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
ds - a QDataSet

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDataSet&unscoped_q=setDataSet">[search for examples]</a>

***
<a name="setFontSize"></a>
# setFontSize
setFontSize( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> fontSize ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
fontSize - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setFontSize&unscoped_q=setFontSize">[search for examples]</a>

***
<a name="setGanttMode"></a>
# setGanttMode
setGanttMode( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> ganttMode ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
ganttMode - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setGanttMode&unscoped_q=setGanttMode">[search for examples]</a>

***
<a name="setLineStyle"></a>
# setLineStyle
setLineStyle( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/PsymConnector.html">org.das2.graph.PsymConnector</a> lineStyle ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
lineStyle - a PsymConnector

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setLineStyle&unscoped_q=setLineStyle">[search for examples]</a>

***
<a name="setLineThick"></a>
# setLineThick
setLineThick( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> lineThick ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
lineThick - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setLineThick&unscoped_q=setLineThick">[search for examples]</a>

***
<a name="setOpaque"></a>
# setOpaque
setOpaque( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> opaque ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
opaque - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setOpaque&unscoped_q=setOpaque">[search for examples]</a>

***
<a name="setOrbitMode"></a>
# setOrbitMode
setOrbitMode( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> orbitMode ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
orbitMode - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setOrbitMode&unscoped_q=setOrbitMode">[search for examples]</a>

***
<a name="setRenderTimeLimitMs"></a>
# setRenderTimeLimitMs
setRenderTimeLimitMs( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> renderTimeLimitMs ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
renderTimeLimitMs - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setRenderTimeLimitMs&unscoped_q=setRenderTimeLimitMs">[search for examples]</a>

***
<a name="setShowLabels"></a>
# setShowLabels
setShowLabels( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> showLabels ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
showLabels - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setShowLabels&unscoped_q=setShowLabels">[search for examples]</a>

***
<a name="setTextSpecifier"></a>
# setTextSpecifier
setTextSpecifier( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/EventsRenderer/TextSpecifier.html">org.das2.graph.EventsRenderer.TextSpecifier</a> textSpecifier ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property textSpecifier.

### Parameters:
textSpecifier - New value of property textSpecifier.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setTextSpecifier&unscoped_q=setTextSpecifier">[search for examples]</a>

