# org.das2.graph.DigitalRenderer
DigitalRenderer( )


***
<a name="PROP_COLOR"></a>
# PROP_COLOR



***
<a name="PROP_ALIGN"></a>
# PROP_ALIGN



***
<a name="PROP_PLOTSYMBOL"></a>
# PROP_PLOTSYMBOL



***
<a name="PROP_FORMAT"></a>
# PROP_FORMAT

format, empty string means use either dataset's format, or %.2f

***
<a name="PROP_SIZE"></a>
# PROP_SIZE

font size, 0 indicates the plot font should be used.
 TODO: this should be relativeSize.  Add a property for this as well.

***
<a name="PROP_FONTSIZE"></a>
# PROP_FONTSIZE

font size, expressed as relative string like "1em" or "6pt"

***
<a name="PROP_FILLLABEL"></a>
# PROP_FILLLABEL



***
<a name="PROP_DATASETSIZELIMIT"></a>
# PROP_DATASETSIZELIMIT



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

autorange on the data, returning a rank 2 bounds for the dataset.

### Parameters:
ds - the dataset

### Returns:
a bounding box
### See Also:
<a href='https://git.uiowa.edu/jbf/autoplot/-/blob/master/doc/org/das2/qds/examples/Schemes.md#boundingBox'>org.das2.qds.examples.Schemes#boundingBox()</a> <br>

<a href="https://github.com/autoplot/dev/search?q=doAutorange&unscoped_q=doAutorange">[search for examples]</a>

***
<a name="formatDatum"></a>
# formatDatum
formatDatum( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> form, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> d, <a href="https://docs.oracle.com/javase/9/docs/api/char.html">char</a> type ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

format the datum into a string, using the format and the 
 pre-calculated type.

### Parameters:
form - the format, such as %.2f or "x=%d cc"
<br>d - a Datum
<br>type - 'x' 'X' 'd' 'o' 'c' 'C' or 'f'

### Returns:
the string

<a href="https://github.com/autoplot/dev/search?q=formatDatum&unscoped_q=formatDatum">[search for examples]</a>

***
<a name="getAlign"></a>
# getAlign
getAlign(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DigitalRenderer/Align.html">org.das2.graph.DigitalRenderer.Align</a>



### Returns:
org.das2.graph.DigitalRenderer.Align


<a href="https://github.com/autoplot/dev/search?q=getAlign&unscoped_q=getAlign">[search for examples]</a>

***
<a name="getColor"></a>
# getColor
getColor(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a>



### Returns:
java.awt.Color


<a href="https://github.com/autoplot/dev/search?q=getColor&unscoped_q=getColor">[search for examples]</a>

***
<a name="getControl"></a>
# getControl
getControl(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getControl&unscoped_q=getControl">[search for examples]</a>

***
<a name="getDataSetSizeLimit"></a>
# getDataSetSizeLimit
getDataSetSizeLimit(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getDataSetSizeLimit&unscoped_q=getDataSetSizeLimit">[search for examples]</a>

***
<a name="getFillLabel"></a>
# getFillLabel
getFillLabel(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getFillLabel&unscoped_q=getFillLabel">[search for examples]</a>

***
<a name="getFontSize"></a>
# getFontSize
getFontSize(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getFontSize&unscoped_q=getFontSize">[search for examples]</a>

***
<a name="getFormat"></a>
# getFormat
getFormat(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getFormat&unscoped_q=getFormat">[search for examples]</a>

***
<a name="getPlotSymbol"></a>
# getPlotSymbol
getPlotSymbol(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/PlotSymbol.html">org.das2.graph.PlotSymbol</a>



### Returns:
org.das2.graph.PlotSymbol


<a href="https://github.com/autoplot/dev/search?q=getPlotSymbol&unscoped_q=getPlotSymbol">[search for examples]</a>

***
<a name="getSize"></a>
# getSize
getSize(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=getSize&unscoped_q=getSize">[search for examples]</a>

***
<a name="render"></a>
# render
render( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics2D.html">java.awt.Graphics2D</a> g, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> xAxis, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> yAxis ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
g - a Graphics2D
<br>xAxis - a DasAxis
<br>yAxis - a DasAxis

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=render&unscoped_q=render">[search for examples]</a>

***
<a name="selectionArea"></a>
# selectionArea
selectionArea(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Shape.html">java.awt.Shape</a>

like accept context, but provides a shape to indicate selection.  This
 should be roughly the same as the locus of points where acceptContext is
 true.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Shape.html">java.awt.Shape</a>


<a href="https://github.com/autoplot/dev/search?q=selectionArea&unscoped_q=selectionArea">[search for examples]</a>

***
<a name="setAlign"></a>
# setAlign
setAlign( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DigitalRenderer/Align.html">org.das2.graph.DigitalRenderer.Align</a> align ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

For the box containing the digital number, which corner is anchored 
 to the data.  Note this is consistent with the anchorPosition property of
 annotations.

### Parameters:
align - a DigitalRenderer.Align

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setAlign&unscoped_q=setAlign">[search for examples]</a>

***
<a name="setColor"></a>
# setColor
setColor( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a> color ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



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
<a name="setDataSetSizeLimit"></a>
# setDataSetSizeLimit
setDataSetSizeLimit( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> dataSetSizeLimit ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
dataSetSizeLimit - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDataSetSizeLimit&unscoped_q=setDataSetSizeLimit">[search for examples]</a>

***
<a name="setFillLabel"></a>
# setFillLabel
setFillLabel( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> fillLabel ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

the label printed where fill data (invalid data placeholder) is found.

### Parameters:
fillLabel - the label such as "fill" or "" for nothing.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setFillLabel&unscoped_q=setFillLabel">[search for examples]</a>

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
<a name="setFormat"></a>
# setFormat
setFormat( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

note the dataset's format will be used if this is "", and "%.2f" if no
 format is found there.

### Parameters:
value - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setFormat&unscoped_q=setFormat">[search for examples]</a>

***
<a name="setPlotSymbol"></a>
# setPlotSymbol
setPlotSymbol( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/PlotSymbol.html">org.das2.graph.PlotSymbol</a> plotSymbol ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
plotSymbol - a PlotSymbol

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setPlotSymbol&unscoped_q=setPlotSymbol">[search for examples]</a>

***
<a name="setSize"></a>
# setSize
setSize( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> size ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
size - a double

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setSize&unscoped_q=setSize">[search for examples]</a>

***
<a name="typeForFormat"></a>
# typeForFormat
typeForFormat( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> form ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/char.html">char</a>

return the data type needed for the format.  For example, %d needs integers, %f needs floats.

### Parameters:
form - a String

### Returns:
'x' 'X' 'd' 'o' 'c' 'C' or 'f'

<a href="https://github.com/autoplot/dev/search?q=typeForFormat&unscoped_q=typeForFormat">[search for examples]</a>

***
<a name="updatePlotImage"></a>
# updatePlotImage
updatePlotImage( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> xAxis, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> yAxis, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> monitor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
xAxis - a DasAxis
<br>yAxis - a DasAxis
<br>monitor - a ProgressMonitor

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=updatePlotImage&unscoped_q=updatePlotImage">[search for examples]</a>

