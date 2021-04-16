# org.das2.graph.TickCurveRendererRenderer showing ticks along a curve, useful for orbits.  Note this renderer
 assumes that someone else is showing the context, so just HH:MM is shown, 
 assuming YYYY-MM-DD is shown elsewhere.
TickCurveRenderer( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> xplane, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> yplane, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/TickVDescriptor.html">org.das2.graph.TickVDescriptor</a> tickv )
Create a new renderer with the x and y planes of the bundle ds identified.  If the xplane or yplane is 
 not identified, then use unbundle(1) for the xplane and unbundle(y) for the yplane.

TickCurveRenderer( )


***
<a name="PROP_TICK_STYLE"></a>
# PROP_TICK_STYLE



***
<a name="CONTROL_TICK_LENGTH"></a>
# CONTROL_TICK_LENGTH



***
<a name="PROP_FONTSIZE"></a>
# PROP_FONTSIZE



***
<a name="PROP_TICKDIRECTION"></a>
# PROP_TICKDIRECTION



***
<a name="PROP_TICKSPACING"></a>
# PROP_TICKSPACING



***
<a name="PROP_TICKVALUES"></a>
# PROP_TICKVALUES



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
<a name="acceptsData"></a>
# acceptsData
acceptsData( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the data is ds[:,3] (T,X,Y) or ds[x[t]]  t&rarr;x&rarr;y

### Parameters:
ds - the dataset

### Returns:
true if the data is ds[:,3] or ds[x[t]]

<a href="https://github.com/autoplot/dev/search?q=acceptsData&unscoped_q=acceptsData">[search for examples]</a>

***
<a name="checkTickV"></a>
# checkTickV
checkTickV( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> tds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

returns the minimal distance between consecutive ticks, or Double.MAX_VALUE if fewer than two ticks are found.

### Parameters:
tds - a QDataSet

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>


<a href="https://github.com/autoplot/dev/search?q=checkTickV&unscoped_q=checkTickV">[search for examples]</a>

***
<a name="doAutorange"></a>
# doAutorange
doAutorange( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds1 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

autorange on the data, returning a rank 2 bounds for the dataset.

### Parameters:
ds1 - the dataset

### Returns:
rank 2 bounding box.  r[0,0] is x min, r[0,1] is x max.

<a href="https://github.com/autoplot/dev/search?q=doAutorange&unscoped_q=doAutorange">[search for examples]</a>

***
<a name="getColor"></a>
# getColor
getColor(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a>

get the color of the orbit

### Returns:
the color

<a href="https://github.com/autoplot/dev/search?q=getColor&unscoped_q=getColor">[search for examples]</a>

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
<a name="getLineWidth"></a>
# getLineWidth
getLineWidth(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

Getter for property lineWidth.

### Returns:
Value of property lineWidth.

<a href="https://github.com/autoplot/dev/search?q=getLineWidth&unscoped_q=getLineWidth">[search for examples]</a>

***
<a name="getListIcon"></a>
# getListIcon
getListIcon(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/Icon.html">javax.swing.Icon</a>



### Returns:
javax.swing.Icon


<a href="https://github.com/autoplot/dev/search?q=getListIcon&unscoped_q=getListIcon">[search for examples]</a>

***
<a name="getTickDirection"></a>
# getTickDirection
getTickDirection(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getTickDirection&unscoped_q=getTickDirection">[search for examples]</a>

***
<a name="getTickLabeller"></a>
# getTickLabeller
getTickLabeller(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/TickLabeller.html">org.das2.graph.TickLabeller</a>

provide access to the tick labelling code

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/TickLabeller.html">org.das2.graph.TickLabeller</a>


<a href="https://github.com/autoplot/dev/search?q=getTickLabeller&unscoped_q=getTickLabeller">[search for examples]</a>

***
<a name="getTickLength"></a>
# getTickLength
getTickLength(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

Getter for property tickLength.

### Returns:
Value of property tickLength.

<a href="https://github.com/autoplot/dev/search?q=getTickLength&unscoped_q=getTickLength">[search for examples]</a>

***
<a name="getTickSpacing"></a>
# getTickSpacing
getTickSpacing(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

get the spacing between ticks, which might be "" meaning automatic.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>


<a href="https://github.com/autoplot/dev/search?q=getTickSpacing&unscoped_q=getTickSpacing">[search for examples]</a>

***
<a name="getTickStyle"></a>
# getTickStyle
getTickStyle(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/TickCurveRenderer/TickStyle.html">org.das2.graph.TickCurveRenderer.TickStyle</a>

Getter for property tickStyle.

### Returns:
Value of property tickStyle.

<a href="https://github.com/autoplot/dev/search?q=getTickStyle&unscoped_q=getTickStyle">[search for examples]</a>

***
<a name="getTickValues"></a>
# getTickValues
getTickValues(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getTickValues&unscoped_q=getTickValues">[search for examples]</a>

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
<a name="selectionArea"></a>
# selectionArea
selectionArea(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Shape.html">java.awt.Shape</a>



### Returns:
java.awt.Shape


<a href="https://github.com/autoplot/dev/search?q=selectionArea&unscoped_q=selectionArea">[search for examples]</a>

***
<a name="setColor"></a>
# setColor
setColor( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a> color ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the color of the orbit

### Parameters:
color - a Color

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setColor&unscoped_q=setColor">[search for examples]</a>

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

relative font size.

### Parameters:
fontSize - a String

### Returns:
void (returns nothing)

### See Also:
<a href='Renderer.md#CONTROL_KEY_FONT_SIZE'>Renderer#CONTROL_KEY_FONT_SIZE</a> <br>

<a href="https://github.com/autoplot/dev/search?q=setFontSize&unscoped_q=setFontSize">[search for examples]</a>

***
<a name="setLineWidth"></a>
# setLineWidth
setLineWidth( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> lineWidth ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property lineWidth.

### Parameters:
lineWidth - New value of property lineWidth.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setLineWidth&unscoped_q=setLineWidth">[search for examples]</a>

***
<a name="setTickDirection"></a>
# setTickDirection
setTickDirection( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> tickDirection ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
tickDirection - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setTickDirection&unscoped_q=setTickDirection">[search for examples]</a>

***
<a name="setTickLabeller"></a>
# setTickLabeller
setTickLabeller( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/TickLabeller.html">org.das2.graph.TickLabeller</a> tickLabeller ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the tick labelling code.  If this is an instance of GrannyTickLabeller,
 then a property change listener will be added.

### Parameters:
tickLabeller - a TickLabeller

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setTickLabeller&unscoped_q=setTickLabeller">[search for examples]</a>

***
<a name="setTickLength"></a>
# setTickLength
setTickLength( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> tickLength ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property tickLength.

### Parameters:
tickLength - New value of property tickLength.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setTickLength&unscoped_q=setTickLength">[search for examples]</a>

***
<a name="setTickSpacing"></a>
# setTickSpacing
setTickSpacing( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> tickSpacing ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the spacing between ticks, for example "2hr" is every two hours, and an
 empty string is the default automatic behavior.

### Parameters:
tickSpacing - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setTickSpacing&unscoped_q=setTickSpacing">[search for examples]</a>

***
<a name="setTickStyle"></a>
# setTickStyle
setTickStyle( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/TickCurveRenderer/TickStyle.html">org.das2.graph.TickCurveRenderer.TickStyle</a> tickStyle ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property tickStyle.

### Parameters:
tickStyle - New value of property tickStyle.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setTickStyle&unscoped_q=setTickStyle">[search for examples]</a>

***
<a name="setTickVDescriptor"></a>
# setTickVDescriptor
setTickVDescriptor( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/TickVDescriptor.html">org.das2.graph.TickVDescriptor</a> ticks ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

manually set the ticks for the renderer, or null means use automatic.

### Parameters:
ticks - a TickVDescriptor

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setTickVDescriptor&unscoped_q=setTickVDescriptor">[search for examples]</a>

***
<a name="setTickValues"></a>
# setTickValues
setTickValues( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> tickValues ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set like the axis control, with values like:<ul>
 <li>+2hr for every two hours
 <li>2019-11-26T00:02,2019-11-26T00:07 for explicit positions
 </ul>

### Parameters:
tickValues - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setTickValues&unscoped_q=setTickValues">[search for examples]</a>

