# org.das2.graph.Renderer
***
<a name="PROP_BOTTOMDECORATOR"></a>
# PROP_BOTTOMDECORATOR



***
<a name="PROP_TOPDECORATOR"></a>
# PROP_TOPDECORATOR



***
<a name="CONTROL_KEY_COLOR"></a>
# CONTROL_KEY_COLOR

allocate a bunch of canonical properties.  See http://autoplot.org/developer.guessRenderType#Proposed_extensions

***
<a name="CONTROL_KEY_FILL_COLOR"></a>
# CONTROL_KEY_FILL_COLOR



***
<a name="CONTROL_KEY_FILL_DIRECTION"></a>
# CONTROL_KEY_FILL_DIRECTION



***
<a name="CONTROL_KEY_COLOR_TABLE"></a>
# CONTROL_KEY_COLOR_TABLE



***
<a name="CONTROL_KEY_LINE_THICK"></a>
# CONTROL_KEY_LINE_THICK



***
<a name="CONTROL_KEY_LINE_STYLE"></a>
# CONTROL_KEY_LINE_STYLE



***
<a name="CONTROL_KEY_SYMBOL"></a>
# CONTROL_KEY_SYMBOL



***
<a name="CONTROL_KEY_SYMBOL_SIZE"></a>
# CONTROL_KEY_SYMBOL_SIZE



***
<a name="CONTROL_KEY_FONT_SIZE"></a>
# CONTROL_KEY_FONT_SIZE

font size relative to the parent, so "" or "1em" is the same size.

***
<a name="CONTROL_KEY_REFERENCE"></a>
# CONTROL_KEY_REFERENCE



***
<a name="CONTROL_KEY_DRAW_ERROR"></a>
# CONTROL_KEY_DRAW_ERROR



***
<a name="PROP_CONTROL"></a>
# PROP_CONTROL



***
<a name="PROP_ACTIVE"></a>
# PROP_ACTIVE

display the renderer.  This is allows a renderer to be disabled without removing it from the application.

***
<a name="PROP_LEGENDLABEL"></a>
# PROP_LEGENDLABEL

If non-null and non-zero-length, use this label to describe the renderer
 in the plot's legend.

***
<a name="PROP_DRAWLEGENDLABEL"></a>
# PROP_DRAWLEGENDLABEL

true if the legend label should be drawn.

***
<a name="PROP_ID"></a>
# PROP_ID



***
<a name="PROP_COLORBAR"></a>
# PROP_COLORBAR



***
<a name="PROP_RECORDFILE"></a>
# PROP_RECORDFILE



***
<a name="acceptContext"></a>
# acceptContext
acceptContext( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> x, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> y ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

Returns true if the render will accept the context for a point.  
 That is, the renderer affected that point, or nearby points.  This is 
 used currently to provide a way for the operator to click on a plot and 
 directly edit the renderer which drew the pixel.

### Parameters:
x - the x coordinate in the canvas coordinate system.
<br>y - the y coordinate in the canvas coordinate system.

### Returns:
true if the renderer will accept the context.

<a href="https://github.com/autoplot/dev/search?q=acceptContext&unscoped_q=acceptContext">[search for examples]</a>

***
<a name="acceptsDataSet"></a>
# acceptsDataSet
acceptsDataSet( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the dataset appears to be in a scheme accepted by this renderer.  This should assume that axis
 units can be reset, etc.

### Parameters:
ds - a QDataSet

### Returns:
true if the dataset appears to be acceptable.

<a href="https://github.com/autoplot/dev/search?q=acceptsDataSet&unscoped_q=acceptsDataSet">[search for examples]</a>

***
<a name="addPropertyChangeListener"></a>
# addPropertyChangeListener
addPropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> l ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Adds a PropertyChangeListener to the listener list.

### Parameters:
l - The listener to add.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addPropertyChangeListener&unscoped_q=addPropertyChangeListener">[search for examples]</a>

addPropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> propertyName, <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="decodePlotSymbolConnectorControl"></a>
# decodePlotSymbolConnectorControl
decodePlotSymbolConnectorControl( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/PsymConnector.html">org.das2.graph.PsymConnector</a> deflt ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/PsymConnector.html">org.das2.graph.PsymConnector</a>

decode the string into a plot symbol.

### Parameters:
s - the symbol name, such as none, dashes, dashFine
<br>deflt - the symbol to use when the value is not parsed.

### Returns:
the parsed value.

<a href="https://github.com/autoplot/dev/search?q=decodePlotSymbolConnectorControl&unscoped_q=decodePlotSymbolConnectorControl">[search for examples]</a>

***
<a name="decodePlotSymbolControl"></a>
# decodePlotSymbolControl
decodePlotSymbolControl( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/PlotSymbol.html">org.das2.graph.PlotSymbol</a> deflt ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/PlotSymbol.html">org.das2.graph.PlotSymbol</a>

decode the string into a plot symbol.

### Parameters:
s - the symbol name, such as none, circles, triangles, cross, ex, star, diamond, box
<br>deflt - the symbol to use when the value is not parsed.

### Returns:
the parsed value.

<a href="https://github.com/autoplot/dev/search?q=decodePlotSymbolControl&unscoped_q=decodePlotSymbolControl">[search for examples]</a>

***
<a name="drawListIcon"></a>
# drawListIcon
drawListIcon( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics2D.html">java.awt.Graphics2D</a> g, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> x, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> y ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
g - a Graphics2D
<br>x - a int
<br>y - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=drawListIcon&unscoped_q=drawListIcon">[search for examples]</a>

***
<a name="encodeBooleanControl"></a>
# encodeBooleanControl
encodeBooleanControl( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> v ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the encoding for the boolean value.

### Parameters:
v - the boolean value.

### Returns:
"T" or "F"

<a href="https://github.com/autoplot/dev/search?q=encodeBooleanControl&unscoped_q=encodeBooleanControl">[search for examples]</a>

***
<a name="encodeColorControl"></a>
# encodeColorControl
encodeColorControl( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a> color ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

encode the Color control.

### Parameters:
color - a Color

### Returns:
the color encoded as a string.
### See Also:
<a href='ColorUtil.md#encodeColor'>ColorUtil#encodeColor(java.awt.Color)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=encodeColorControl&unscoped_q=encodeColorControl">[search for examples]</a>

***
<a name="encodePlotSymbolConnectorControl"></a>
# encodePlotSymbolConnectorControl
encodePlotSymbolConnectorControl( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/PsymConnector.html">org.das2.graph.PsymConnector</a> psymConnector ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

encode the plot symbol connector as a string, such as:
 solid, dotted

### Parameters:
psymConnector - a PsymConnector

### Returns:
the string encoding.

<a href="https://github.com/autoplot/dev/search?q=encodePlotSymbolConnectorControl&unscoped_q=encodePlotSymbolConnectorControl">[search for examples]</a>

***
<a name="encodePlotSymbolControl"></a>
# encodePlotSymbolControl
encodePlotSymbolControl( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/PlotSymbol.html">org.das2.graph.PlotSymbol</a> psym ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

encode the plot symbol as a string, such as:
 none, circles, triangles, cross, ex, star, diamond, box

### Parameters:
psym - the plot symbol.

### Returns:
the string encoding.

<a href="https://github.com/autoplot/dev/search?q=encodePlotSymbolControl&unscoped_q=encodePlotSymbolControl">[search for examples]</a>

***
<a name="formatControl"></a>
# formatControl
formatControl( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> c ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

convenient and official location for method that formats control string.

### Parameters:
c - a java.util.Map

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>


<a href="https://github.com/autoplot/dev/search?q=formatControl&unscoped_q=formatControl">[search for examples]</a>

***
<a name="getBooleanControl"></a>
# getBooleanControl
getBooleanControl( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> key, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> deft ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

get the boolean control.

### Parameters:
key - the key name.
<br>deft - the default value.

### Returns:
the boolean value, where "T" is true, false otherwise; or the default when the value is not found.

<a href="https://github.com/autoplot/dev/search?q=getBooleanControl&unscoped_q=getBooleanControl">[search for examples]</a>

***
<a name="getBottomDecorator"></a>
# getBottomDecorator
getBottomDecorator(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/Painter.html">org.das2.graph.Painter</a>



### Returns:
org.das2.graph.Painter


<a href="https://github.com/autoplot/dev/search?q=getBottomDecorator&unscoped_q=getBottomDecorator">[search for examples]</a>

***
<a name="getColorBar"></a>
# getColorBar
getColorBar(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasColorBar.html">org.das2.graph.DasColorBar</a>

get the colorbar for the renderer.

### Returns:
the colorbar for the renderer.

<a href="https://github.com/autoplot/dev/search?q=getColorBar&unscoped_q=getColorBar">[search for examples]</a>

***
<a name="getColorControl"></a>
# getColorControl
getColorControl( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> key, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a> deft ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a>

get the Color control.

### Parameters:
key - the key name.
<br>deft - the default value

### Returns:
the Color or the default when the value is not found.
### See Also:
<a href='ColorUtil.md#decodeColor'>ColorUtil#decodeColor(java.lang.String)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=getColorControl&unscoped_q=getColorControl">[search for examples]</a>

***
<a name="getConsumedDataSet"></a>
# getConsumedDataSet
getConsumedDataSet(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

return the data for DataSetConsumer, which might be rebinned.

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=getConsumedDataSet&unscoped_q=getConsumedDataSet">[search for examples]</a>

***
<a name="getControl"></a>
# getControl
getControl(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

get the string which summarizes the state of the renderer.  These allow a compact string to contain the renderer settings.
 This should be an ampersand-delimited list of name=value pairs.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>


<a href="https://github.com/autoplot/dev/search?q=getControl&unscoped_q=getControl">[search for examples]</a>

getControl( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> key, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> deft ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
***
<a name="getDataLoader"></a>
# getDataLoader
getDataLoader(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DataLoader.html">org.das2.graph.DataLoader</a>



### Returns:
org.das2.graph.DataLoader


<a href="https://github.com/autoplot/dev/search?q=getDataLoader&unscoped_q=getDataLoader">[search for examples]</a>

***
<a name="getDataSet"></a>
# getDataSet
getDataSet(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

returns the current dataset being displayed.

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=getDataSet&unscoped_q=getDataSet">[search for examples]</a>

***
<a name="getDataSetDescriptor"></a>
# getDataSetDescriptor
getDataSetDescriptor(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSetDescriptor.html">org.das2.dataset.DataSetDescriptor</a>



### Returns:
org.das2.dataset.DataSetDescriptor


<a href="https://github.com/autoplot/dev/search?q=getDataSetDescriptor&unscoped_q=getDataSetDescriptor">[search for examples]</a>

***
<a name="getDataSetID"></a>
# getDataSetID
getDataSetID(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getDataSetID&unscoped_q=getDataSetID">[search for examples]</a>

***
<a name="getDatumControl"></a>
# getDatumControl
getDatumControl( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> key, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> deft ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>

get the Datum control.

### Parameters:
key - the key name.
<br>deft - the default value, which also provides the units.

### Returns:
the Datum or the default when the value is not found.

<a href="https://github.com/autoplot/dev/search?q=getDatumControl&unscoped_q=getDatumControl">[search for examples]</a>

***
<a name="getDoubleArrayControl"></a>
# getDoubleArrayControl
getDoubleArrayControl( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> key, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> deft ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

get the double array control.  These should be encoded on a string
 with commas delimiting values.

### Parameters:
key - the key name.
<br>deft - the default value.

### Returns:
the double array, each element parsed with Double.parseDouble or the default when the value is not found.

<a href="https://github.com/autoplot/dev/search?q=getDoubleArrayControl&unscoped_q=getDoubleArrayControl">[search for examples]</a>

***
<a name="getDoubleControl"></a>
# getDoubleControl
getDoubleControl( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> key, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> deft ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

get the double control.

### Parameters:
key - the key name.
<br>deft - the default value.

### Returns:
the double, parsed with Double.parseDouble; or the default when the value is not found.

<a href="https://github.com/autoplot/dev/search?q=getDoubleControl&unscoped_q=getDoubleControl">[search for examples]</a>

***
<a name="getId"></a>
# getId
getId(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getId&unscoped_q=getId">[search for examples]</a>

***
<a name="getIntegerControl"></a>
# getIntegerControl
getIntegerControl( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> key, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> deft ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

get the integer control.

### Parameters:
key - the key name.
<br>deft - the default value.

### Returns:
the int, parsed with Integer.parseInt; or the default when the value is not found.

<a href="https://github.com/autoplot/dev/search?q=getIntegerControl&unscoped_q=getIntegerControl">[search for examples]</a>

***
<a name="getLastException"></a>
# getLastException
getLastException(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Exception.html">java.lang.Exception</a>



### Returns:
java.lang.Exception


<a href="https://github.com/autoplot/dev/search?q=getLastException&unscoped_q=getLastException">[search for examples]</a>

***
<a name="getLegendLabel"></a>
# getLegendLabel
getLegendLabel(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

get the label to describe the renderer in the plot's legend.   
 If zero-length, then the legend label should be hidden.

### Returns:
the label to describe the renderer

<a href="https://github.com/autoplot/dev/search?q=getLegendLabel&unscoped_q=getLegendLabel">[search for examples]</a>

***
<a name="getListIcon"></a>
# getListIcon
getListIcon(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/Icon.html">javax.swing.Icon</a>



### Returns:
javax.swing.Icon


<a href="https://github.com/autoplot/dev/search?q=getListIcon&unscoped_q=getListIcon">[search for examples]</a>

***
<a name="getListLabel"></a>
# getListLabel
getListLabel(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getListLabel&unscoped_q=getListLabel">[search for examples]</a>

***
<a name="getParent"></a>
# getParent
getParent(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasPlot.html">org.das2.graph.DasPlot</a>



### Returns:
org.das2.graph.DasPlot


<a href="https://github.com/autoplot/dev/search?q=getParent&unscoped_q=getParent">[search for examples]</a>

***
<a name="getRenderCount"></a>
# getRenderCount
getRenderCount(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return the number of times render has been called since the last reset.

### Returns:
number of times render has been called since the last reset.

<a href="https://github.com/autoplot/dev/search?q=getRenderCount&unscoped_q=getRenderCount">[search for examples]</a>

***
<a name="getStatsFile"></a>
# getStatsFile
getStatsFile(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getStatsFile&unscoped_q=getStatsFile">[search for examples]</a>

***
<a name="getTopDecorator"></a>
# getTopDecorator
getTopDecorator(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/Painter.html">org.das2.graph.Painter</a>



### Returns:
org.das2.graph.Painter


<a href="https://github.com/autoplot/dev/search?q=getTopDecorator&unscoped_q=getTopDecorator">[search for examples]</a>

***
<a name="getUpdateCount"></a>
# getUpdateCount
getUpdateCount(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return the number of times updatePlotImage has been called since the last reset.

### Returns:
the number of times updatePlotImage has been called since the last reset.

<a href="https://github.com/autoplot/dev/search?q=getUpdateCount&unscoped_q=getUpdateCount">[search for examples]</a>

***
<a name="getXmemento"></a>
# getXmemento
getXmemento(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis/Memento.html">org.das2.graph.DasAxis.Memento</a>



### Returns:
org.das2.graph.DasAxis.Memento


<a href="https://github.com/autoplot/dev/search?q=getXmemento&unscoped_q=getXmemento">[search for examples]</a>

***
<a name="getYmemento"></a>
# getYmemento
getYmemento(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis/Memento.html">org.das2.graph.DasAxis.Memento</a>



### Returns:
org.das2.graph.DasAxis.Memento


<a href="https://github.com/autoplot/dev/search?q=getYmemento&unscoped_q=getYmemento">[search for examples]</a>

***
<a name="hasControl"></a>
# hasControl
hasControl( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> key ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the control is specified.

### Parameters:
key - the key name

### Returns:
true if the control is specified.

<a href="https://github.com/autoplot/dev/search?q=hasControl&unscoped_q=hasControl">[search for examples]</a>

***
<a name="isActive"></a>
# isActive
isActive(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

true when the renderer should be drawn.

### Returns:
true when the renderer should be drawn.

<a href="https://github.com/autoplot/dev/search?q=isActive&unscoped_q=isActive">[search for examples]</a>

***
<a name="isDrawLegendLabel"></a>
# isDrawLegendLabel
isDrawLegendLabel(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

get the switch used to turn off legend label.  This allows the label
 to be hidden without loosing the information it provides.

### Returns:
true if the legend label should be drawn

<a href="https://github.com/autoplot/dev/search?q=isDrawLegendLabel&unscoped_q=isDrawLegendLabel">[search for examples]</a>

***
<a name="isDumpDataSet"></a>
# isDumpDataSet
isDumpDataSet(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

Getter for property dumpDataSet.

### Returns:
Value of property dumpDataSet.

<a href="https://github.com/autoplot/dev/search?q=isDumpDataSet&unscoped_q=isDumpDataSet">[search for examples]</a>

***
<a name="isTableDataSet"></a>
# isTableDataSet
isTableDataSet( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
ds - a QDataSet

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isTableDataSet&unscoped_q=isTableDataSet">[search for examples]</a>

***
<a name="parseControl"></a>
# parseControl
parseControl( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> c ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>

convenient and official location for method that parses control string.
 This will split on ampersand, and when no ampersands are found then it will
 try semicolons.  This is to support embedding the control string in 
 other control strings (like Autoplot URIs) which use ampersands.

### Parameters:
c - the control string or null.

### Returns:
the control string, parsed.

<a href="https://github.com/autoplot/dev/search?q=parseControl&unscoped_q=parseControl">[search for examples]</a>

***
<a name="parseLayoutString"></a>
# parseLayoutString
parseLayoutString( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> sizeStr, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> nsize, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> emSize, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> fail ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

return the size encoded as normalized by the container size and em size.

### Parameters:
sizeStr - spec like "5em" or "50%"
<br>nsize - the dimension for percents, for example the size of the canvas or column.
<br>emSize - the size of the current font, for ems.
<br>fail - value to return if the spec cannot be parsed.

### Returns:
the size in pixels
### See Also:
<a href='DasDevicePosition.md#parseLayoutStr'>DasDevicePosition#parseLayoutStr(java.lang.String, double, int, double)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=parseLayoutString&unscoped_q=parseLayoutString">[search for examples]</a>

***
<a name="removePropertyChangeListener"></a>
# removePropertyChangeListener
removePropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> l ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Removes a PropertyChangeListener from the listener list.

### Parameters:
l - The listener to remove.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removePropertyChangeListener&unscoped_q=removePropertyChangeListener">[search for examples]</a>

removePropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> propertyName, <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="render"></a>
# render
render( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics2D.html">java.awt.Graphics2D</a> g, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> xAxis, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> yAxis ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Render is called whenever the image needs to be refreshed or the content
 has changed.  This operation should occur with an animation-interactive
 time scale, and an image should be cached when this is not possible.  The graphics
 object will have its origin at the upper-left corner of the screen.

### Parameters:
g - the graphics context in the canvas reference frame.
<br>xAxis - the axis relating x data coordinates to horizontal pixel coordinates
<br>yAxis - the axis relating y data coordinates to horizontal pixel coordinates

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=render&unscoped_q=render">[search for examples]</a>

***
<a name="resetCounters"></a>
# resetCounters
resetCounters(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

reset the counters.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=resetCounters&unscoped_q=resetCounters">[search for examples]</a>

***
<a name="setActive"></a>
# setActive
setActive( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> active ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the active property, when false the renderer will not be drawn.
 This is allows a renderer to be 
 disabled without removing it from the application.

### Parameters:
active - false if the renderer should not be drawn.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setActive&unscoped_q=setActive">[search for examples]</a>

***
<a name="setBottomDecorator"></a>
# setBottomDecorator
setBottomDecorator( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/Painter.html">org.das2.graph.Painter</a> bottomDecorator ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

add additional painting code to the renderer, which is called before
 the renderer is called.

### Parameters:
bottomDecorator - the Painter to call, or null to clear.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setBottomDecorator&unscoped_q=setBottomDecorator">[search for examples]</a>

***
<a name="setColorBar"></a>
# setColorBar
setColorBar( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasColorBar.html">org.das2.graph.DasColorBar</a> cb ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set a colorbar for the renderer.  By default, the renderer simply ignores 
 the colorbar, but instances may introduce special handling.
 WARNING: some subclasses override this, but do not call super.setColorBar.

### Parameters:
cb - a colorbar

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setColorBar&unscoped_q=setColorBar">[search for examples]</a>

***
<a name="setControl"></a>
# setControl
setControl( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the control string which contains a number of properties.  These are defined for
 each renderer, but they should try to be consistent.  See http://autoplot.org/developer.guessRenderType#Proposed_extensions
 When overriding this, be sure to call super.

### Parameters:
s - the control

### Returns:
void (returns nothing)

### See Also:
<a href='#CONTROL_KEY_COLOR etc'>CONTROL_KEY_COLOR etc</a> etc<br>

<a href="https://github.com/autoplot/dev/search?q=setControl&unscoped_q=setControl">[search for examples]</a>

***
<a name="setDataSet"></a>
# setDataSet
setDataSet( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Set the dataset to be plotted.  Different renderers accept QDataSets with
 different schemes.  For example SeriesRenderer takes:
   ds[t]   rank 1 dataset with rank 1 DEPEND_0  or
   ds[t,n] rank 2 bundle dataset with X in ds[t,0] and Y in ds[t,n-1]
 and SpectrogramRenderer takes:
   ds[t,y] rank 2 table dataset
   ds[n,t,y]  rank 3 dataset with the first dimension join
 See each renderer's documentation for the schemes it takes.
 Note the lastException property is cleared, even when the dataset is null.

### Parameters:
ds - a QDataSet

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDataSet&unscoped_q=setDataSet">[search for examples]</a>

***
<a name="setDataSetDescriptor"></a>
# setDataSetDescriptor
setDataSetDescriptor( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSetDescriptor.html">org.das2.dataset.DataSetDescriptor</a> dsd ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
dsd - a DataSetDescriptor

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDataSetDescriptor&unscoped_q=setDataSetDescriptor">[search for examples]</a>

***
<a name="setDataSetID"></a>
# setDataSetID
setDataSetID( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
id - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDataSetID&unscoped_q=setDataSetID">[search for examples]</a>

***
<a name="setDataSetLoader"></a>
# setDataSetLoader
setDataSetLoader( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DataLoader.html">org.das2.graph.DataLoader</a> loader ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
loader - a DataLoader

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDataSetLoader&unscoped_q=setDataSetLoader">[search for examples]</a>

***
<a name="setDrawLegendLabel"></a>
# setDrawLegendLabel
setDrawLegendLabel( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> drawLegendLabel ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the switch used to turn off legend label.  This allows the label
 to be hidden without loosing the information it provides.

### Parameters:
drawLegendLabel - true if the legend label should be drawn

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDrawLegendLabel&unscoped_q=setDrawLegendLabel">[search for examples]</a>

***
<a name="setDumpDataSet"></a>
# setDumpDataSet
setDumpDataSet( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> dumpDataSet ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property dumpDataSet setting this to
 true causes the dataSet to be dumped.

### Parameters:
dumpDataSet - New value of property dumpDataSet.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDumpDataSet&unscoped_q=setDumpDataSet">[search for examples]</a>

***
<a name="setException"></a>
# setException
setException( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Exception.html">java.lang.Exception</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the exception to be rendered instead of the dataset.

### Parameters:
e - a Exception

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setException&unscoped_q=setException">[search for examples]</a>

***
<a name="setId"></a>
# setId
setId( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
id - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setId&unscoped_q=setId">[search for examples]</a>

***
<a name="setLastException"></a>
# setLastException
setLastException( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Exception.html">java.lang.Exception</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

TODO: what is the difference between lastException and exception?

### Parameters:
e - a Exception

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setLastException&unscoped_q=setLastException">[search for examples]</a>

***
<a name="setLegendLabel"></a>
# setLegendLabel
setLegendLabel( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> legendLabel ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the label to describe the renderer in the plot's legend.  
 If zero-length, then the legend label should be hidden.

### Parameters:
legendLabel - the label to describe the renderer

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setLegendLabel&unscoped_q=setLegendLabel">[search for examples]</a>

***
<a name="setParent"></a>
# setParent
setParent( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasPlot.html">org.das2.graph.DasPlot</a> parent ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
parent - a DasPlot

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setParent&unscoped_q=setParent">[search for examples]</a>

***
<a name="setStatsFile"></a>
# setStatsFile
setStatsFile( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> recordFile ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

name of the file where rendering speed is recorded.

### Parameters:
recordFile - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setStatsFile&unscoped_q=setStatsFile">[search for examples]</a>

***
<a name="setTopDecorator"></a>
# setTopDecorator
setTopDecorator( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/Painter.html">org.das2.graph.Painter</a> topDecorator ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

add additional painting code to the renderer, which is called after 
 the renderer is called.

### Parameters:
topDecorator - the Painter to call, or null to clear.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setTopDecorator&unscoped_q=setTopDecorator">[search for examples]</a>

***
<a name="setUpFont"></a>
# setUpFont
setUpFont( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Font.html">java.awt.Font</a> f, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> fontSize ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Font.html">java.awt.Font</a>

handle the fontSize property, which has values like "1em" and "7px"

### Parameters:
f - the parent font.
<br>fontSize - fontSize property, for example "1em" and "7px"

### Returns:
the relative font.

<a href="https://github.com/autoplot/dev/search?q=setUpFont&unscoped_q=setUpFont">[search for examples]</a>

***
<a name="update"></a>
# update
update(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Something has changed with the Render, and the plot should come back
 to allow this render to repaint.  Its cacheImage is invalidated and a
 repaint is posted on the event thread.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=update&unscoped_q=update">[search for examples]</a>

***
<a name="updateCacheImage"></a>
# updateCacheImage
updateCacheImage(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

The cacheImage is invalidated and updateEvent posted on the event thread
 by calling update.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=updateCacheImage&unscoped_q=updateCacheImage">[search for examples]</a>

***
<a name="updatePlotImage"></a>
# updatePlotImage
updatePlotImage( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> xAxis, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> yAxis, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> monitor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

updatePlotImage is called once the expensive operation of loading
 the data is completed.  This operation should occur on an interactive
 time scale.  This is an opportunity to create a cache
 image of the data with the current axis state, when the render
 operation cannot operate on an animation interactive time scale.
 Also, several Renders can be updating at once on separate threads, while
 the render methods must be called sequentially.
 
 Only Renderer should call this method!  (This should be protected then, but
 this is not possible because of exiting use.  TODO: introduce "revalidate"
 to replace this operation.)

### Parameters:
xAxis - the axis relating x data coordinates to horizontal pixel coordinates
<br>yAxis - the axis relating y data coordinates to horizontal pixel coordinates
<br>monitor - a monitor for the operation.  Note the updatePlotImage operation should be fast (&lt;1000ms).

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=updatePlotImage&unscoped_q=updatePlotImage">[search for examples]</a>

