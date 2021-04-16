# org.das2.graph.DasColorBarAxis that converts to RGB color instead of horizontal or vertical
 position.
DasColorBar( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> min, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> max, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> log )
Create an color bar object, relating data and color.

DasColorBar( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> min, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> max, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> orientation, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> log )
Create an color bar object, relating data and color.

***
<a name="PROPERTY_TYPE"></a>
# PROPERTY_TYPE

handle for the property "type".

***
<a name="PROPERTY_FILL_COLOR"></a>
# PROPERTY_FILL_COLOR

handle for the property fillColor.

***
<a name="PROP_SHOWCOLORBAR"></a>
# PROP_SHOWCOLORBAR



***
<a name="getActiveRegion"></a>
# getActiveRegion
getActiveRegion(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Shape.html">java.awt.Shape</a>



### Returns:
java.awt.Shape


<a href="https://github.com/autoplot/dev/search?q=getActiveRegion&unscoped_q=getActiveRegion">[search for examples]</a>

***
<a name="getColorBarColumn"></a>
# getColorBarColumn
getColorBarColumn( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasColumn.html">org.das2.graph.DasColumn</a> column ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasColumn.html">org.das2.graph.DasColumn</a>

return a column suitable for the colorbar, based on the spectrogram
 column.

### Parameters:
column - the column for the spectrogram described.

### Returns:
the new column.

<a href="https://github.com/autoplot/dev/search?q=getColorBarColumn&unscoped_q=getColorBarColumn">[search for examples]</a>

***
<a name="getFillColor"></a>
# getFillColor
getFillColor(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a>

get the color used to indicate fill, often gray or a transparent 
 white.  Note all instances use the same fillColor.

### Returns:
the fill color.

<a href="https://github.com/autoplot/dev/search?q=getFillColor&unscoped_q=getFillColor">[search for examples]</a>

***
<a name="getFillColorIndex"></a>
# getFillColorIndex
getFillColorIndex(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return the index of the fill color in the indexed color model.

### Returns:
the index of the fill color

<a href="https://github.com/autoplot/dev/search?q=getFillColorIndex&unscoped_q=getFillColorIndex">[search for examples]</a>

***
<a name="getIndexColorModel"></a>
# getIndexColorModel
getIndexColorModel(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/IndexColorModel.html">java.awt.image.IndexColorModel</a>

return the color model so that indexed color model can be used.

### Returns:
the color model

<a href="https://github.com/autoplot/dev/search?q=getIndexColorModel&unscoped_q=getIndexColorModel">[search for examples]</a>

***
<a name="getType"></a>
# getType
getType(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasColorBar/Type.html">org.das2.graph.DasColorBar.Type</a>

return the type of colorbar (e.g. DasColorBar.Type.GRAYSCALE or DasColorBar.Type.APL_RAINBOW_BLACK0)

### Returns:
the type of colorbar

<a href="https://github.com/autoplot/dev/search?q=getType&unscoped_q=getType">[search for examples]</a>

***
<a name="indexColorTransform"></a>
# indexColorTransform
indexColorTransform( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> data, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

convert the double to an indexed color.

### Parameters:
data - a data value
<br>units - the units of the given data value.

### Returns:
the index into the color table.
### See Also:
<a href='#getIndexColorModel'>getIndexColorModel()</a> <br>

<a href="https://github.com/autoplot/dev/search?q=indexColorTransform&unscoped_q=indexColorTransform">[search for examples]</a>

***
<a name="isShowColorBar"></a>
# isShowColorBar
isShowColorBar(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isShowColorBar&unscoped_q=isShowColorBar">[search for examples]</a>

***
<a name="rgbTransform"></a>
# rgbTransform
rgbTransform( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> data, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

convert the double to an RGB color.

### Parameters:
data - a data value
<br>units - the units of the given data value.

### Returns:
the combined RGB components
### See Also:
<a href='Color.md#Color'>Color#Color(int)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=rgbTransform&unscoped_q=rgbTransform">[search for examples]</a>

***
<a name="setFillColor"></a>
# setFillColor
setFillColor( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a> fillColor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the color used to indicate fill, often gray or a transparent 
 white.  Note all instances use the same fillColor.

### Parameters:
fillColor - the new fill color.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setFillColor&unscoped_q=setFillColor">[search for examples]</a>

***
<a name="setShowColorBar"></a>
# setShowColorBar
setShowColorBar( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> showColorBar ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

when set to false, this is basically an ordinary axis.  Autoplot uses
 this to support StackedHistogram mode.

### Parameters:
showColorBar - true if the colorbar should be drawn.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setShowColorBar&unscoped_q=setShowColorBar">[search for examples]</a>

***
<a name="setType"></a>
# setType
setType( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasColorBar/Type.html">org.das2.graph.DasColorBar.Type</a> type ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the type of colorbar

### Parameters:
type - type of colorbar (e.g. DasColorBar.Type.GRAYSCALE or DasColorBar.Type.APL_RAINBOW_BLACK0)

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setType&unscoped_q=setType">[search for examples]</a>

